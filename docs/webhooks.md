# Webhooks

Register a URL to receive real-time events as they happen — new messages, sent-message confirmations, and worker/session-health signals.

## Registering a webhook

```
POST https://simplewa.com/api/saas/webhooks
X-API-Key: swa_live_...
Content-Type: application/json

{
  "url": "https://your-server.example.com/simplewa-webhook",
  "events": ["message.received", "message.sent"],
  "sessionId": null
}
```

- `url` — where events get delivered. **Must be a real, publicly reachable HTTPS URL** — SimpleWA blocks private/internal/loopback addresses (RFC1918 ranges, `localhost`, Docker-internal IPs, etc.) as a security measure, since a webhook target that only resolves internally can never actually be reached from our servers. If you're testing with a self-hosted receiver (e.g. n8n) behind a firewall, front it with a reverse proxy on a real domain, or a tunnel like ngrok or Cloudflare Tunnel.
- `events` — which event types to receive (see below).
- `sessionId` — optional; omit or set `null` to receive events from every session on your account, or scope to a single session's ID.

## Events that fire today

| Event | Fires when |
|---|---|
| `message.received` | An inbound WhatsApp message arrives on a connected session |
| `message.sent` | An outbound message is confirmed sent through the API |
| `worker.offline` | The underlying infrastructure node for a session goes offline (session flips to `needs_reconnect`) |

## Payload shape

```json
{
  "type": "message.received",
  "sessionId": "8bb6d95a-80e2-466e-b09a-b7762128ccf4",
  "tenantId": "...",
  "timestamp": "2026-07-11T12:00:00.000Z",
  "data": {
    "waMessageId": "...",
    "chatId": "15551234567@s.whatsapp.net",
    "fromMe": false,
    "body": "Hi, is this in stock?",
    "messageType": "conversation"
  }
}
```

## Verifying delivery authenticity

Every delivery includes these headers:

```
X-Webhook-Event: message.received
X-Webhook-Session-Id: 8bb6d95a-80e2-466e-b09a-b7762128ccf4
X-Webhook-Tenant-Id: ...
X-Webhook-Attempt: 1
X-Webhook-Delivery-Id: ...
X-Webhook-Signature: <HMAC-SHA256 of the raw body, using your webhook secret>
```

Compute an HMAC-SHA256 of the exact raw request body using the secret shown when you registered the webhook, and compare it to `X-Webhook-Signature` before trusting the payload. Retried deliveries reuse the same `X-Webhook-Delivery-Id` — dedupe on that value if your receiver isn't idempotent.

## Skip writing a receiver entirely

The official [n8n community node](n8n-integration.md)'s **SimpleWA Trigger** registers and deregisters the webhook for you automatically when you activate/deactivate a workflow — no manual `POST` above required if you're using n8n.
