# Sending messages

All send requests use the hosted base URL, a connected session ID, and your tenant API key:

```text
https://simplewa.com/api/saas/gateway/sessions/{sessionId}
X-API-Key: swa_live_...
Content-Type: application/json
```

Use a recipient number in full international format without `+`, spaces, or punctuation. A successful request returns a `2xx` response with the provider result. Every outbound message counts as one message against the account's trial or monthly quota.

## Text

```http
POST /message
```

```json
{
  "to": "15551234567",
  "body": "Hello from SimpleWA!"
}
```

## Images, video, audio, and documents

```http
POST /send-media
```

```json
{
  "to": "15551234567",
  "base64": "iVBORw0KGgoAAA...",
  "mimetype": "image/png",
  "filename": "product.png",
  "caption": "New product photo",
  "ptt": false
}
```

| Field | Required | Description |
|---|---:|---|
| `to` | Yes | Recipient number in international format |
| `base64` | Yes | Raw Base64 file content; do not include a data-URL prefix in direct API calls |
| `mimetype` | Yes | MIME type such as `image/png`, `video/mp4`, `audio/ogg`, or `application/pdf` |
| `filename` | No | Recommended for documents, for example `invoice.pdf` |
| `caption` | No | Caption for images, video, and documents |
| `ptt` | No | Set `true` for audio that should appear as a WhatsApp voice note |

The hosted service currently accepts decoded media up to 15 MiB per request. The file's MIME type determines whether it is sent as an image, video, audio, or document.

### Convert a file to Base64

Linux:

```bash
base64 -w 0 invoice.pdf
```

Node.js:

```js
import { readFile } from 'node:fs/promises';

const base64 = (await readFile('invoice.pdf')).toString('base64');
```

When using n8n, you do not need to convert files manually: the SimpleWA node accepts native n8n binary data and reads its MIME type and filename automatically.

## Location

```http
POST /send-location
```

```json
{
  "to": "15551234567",
  "latitude": 40.7128,
  "longitude": -74.006,
  "description": "SimpleWA office",
  "address": "New York, NY"
}
```

`latitude` must be from `-90` to `90`, and `longitude` from `-180` to `180`. `description` and `address` are optional.

## Check the session first

```bash
curl https://simplewa.com/api/saas/gateway/sessions/{sessionId}/status \
  -H "X-API-Key: swa_live_..."
```

The session must be connected. You can also list all sessions with:

```http
GET /api/saas/orchestrator/sessions
```

## Webhook events

Sent messages are saved to the Chats view and can produce a `message.sent` event. Incoming replies produce `message.received`. See [Webhooks](webhooks.md) for registration and signature verification.

## Limits and safe sending

- Account quotas are enforced by the active plan and reset on the plan's billing cycle.
- Trial accounts have a deliberately small test allowance.
- WhatsApp may restrict numbers that send unsolicited or abusive traffic. Only contact opted-in recipients and pace campaigns responsibly.
- Current plan limits are always shown at [simplewa.com/#pricing](https://simplewa.com/#pricing).
