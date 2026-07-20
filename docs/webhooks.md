# Webhooks

Webhooks deliver inbound messages, outbound-message events, and worker-health events to your server or automation platform in real time.

## Register a webhook

```bash
curl -X POST https://simplewa.com/api/saas/webhooks \
  -H "X-API-Key: swa_live_..." \
  -H "Content-Type: application/json" \
  -d '{
    "url":"https://your-server.example.com/simplewa-webhook",
    "events":["message.received","message.sent"],
    "secret":"replace-with-a-long-random-secret",
    "sessionId":null
  }'
```

- `url` must be a publicly reachable HTTPS URL. Private, internal, loopback, LAN, and Docker-only targets are rejected.
- `events` selects the event types to deliver.
- `secret` is optional but strongly recommended; SimpleWA uses it to sign the exact request body.
- `sessionId` is optional. Omit it or use `null` for all account sessions, or provide one session UUID.
- `headers`, `filters`, `active`, and `retryCount` are optional advanced settings.

You can list, read, update, and delete configurations with `GET`, `PATCH`, and `DELETE` under `/api/saas/webhooks`.

## Current events

| Event | Sent when |
|---|---|
| `message.received` | An inbound WhatsApp message arrives |
| `message.sent` | An outbound WhatsApp message is reported by the connected session |
| `worker.offline` | A session's assigned worker becomes unavailable |

`session.status_changed` is not currently emitted.

## Message payload

```json
{
  "type": "message.received",
  "sessionId": "8bb6d95a-80e2-466e-b09a-b7762128ccf4",
  "tenantId": "tenant-id",
  "timestamp": "2026-07-20T12:00:00.000Z",
  "data": {
    "waMessageId": "provider-message-id",
    "chatId": "15551234567@s.whatsapp.net",
    "fromMe": false,
    "body": "Hi, is this in stock?",
    "messageType": "conversation",
    "timestamp": 1784548800
  }
}
```

The payload tells you the message type but does not embed downloaded media bytes. Do not assume every event has text in `data.body`; branch on `data.messageType` when processing media or other WhatsApp message types.

## Delivery headers

```text
X-Webhook-Event: message.received
X-Webhook-Session-Id: 8bb6d95a-80e2-466e-b09a-b7762128ccf4
X-Webhook-Tenant-Id: tenant-id
X-Webhook-Attempt: 1
X-Webhook-Delivery-Id: attempt-uuid
X-Webhook-Signature: hexadecimal-hmac-sha256
```

`X-Webhook-Signature` is included only when the configuration has a secret. The delivery ID identifies a delivery attempt, so for message-event idempotency use stable event fields such as `type`, `sessionId`, and `data.waMessageId`.

## Verify the signature

Compute an HMAC-SHA256 over the exact raw request body using the secret you supplied, then compare the hexadecimal digest with `X-Webhook-Signature` using a timing-safe comparison.

Node.js example:

```js
import crypto from 'node:crypto';

export function isValidSimpleWASignature(rawBody, receivedSignature, secret) {
  if (!receivedSignature) return false;
  const expected = crypto
    .createHmac('sha256', secret)
    .update(rawBody)
    .digest('hex');

  const expectedBuffer = Buffer.from(expected, 'hex');
  const receivedBuffer = Buffer.from(receivedSignature, 'hex');
  return expectedBuffer.length === receivedBuffer.length &&
    crypto.timingSafeEqual(expectedBuffer, receivedBuffer);
}
```

Keep access to the raw body in your web framework; parsing and serializing JSON again can produce different bytes and invalidate a correct signature.

## Retries

SimpleWA retries failed delivery attempts with exponential backoff. Your endpoint should return any `2xx` status only after it has accepted the event. Make the receiver idempotent so a retry cannot create duplicate replies, orders, or records.

## n8n

The [SimpleWA Trigger](n8n-integration.md) registers and removes its webhook automatically with the n8n workflow lifecycle, so n8n users normally do not need to call the webhook API manually.
