# Sending Messages

## Send a text message

```
POST https://simplewa.com/api/saas/gateway/sessions/{sessionId}/message
X-API-Key: swa_live_...
Content-Type: application/json

{
  "to": "15551234567",
  "body": "Hello from SimpleWA!"
}
```

- `sessionId` — the ID of a `connected` session (see the [dashboard](https://simplewa.com/dashboard) or `GET /api/saas/orchestrator/sessions`).
- `to` — recipient's number in international format, digits only (no `+`, spaces, or leading zeros).
- `body` — the text to send.

A successful send returns `200` with the message's WhatsApp ID and status. The sent message is automatically saved to your dashboard's Chats view, and — if configured — dispatched to your [webhook](webhooks.md) as a `message.sent` event.

## Rate limits and quotas

- Each session has its own send-rate throttle so one number's burst never delays another number's, even on the same account.
- Monthly message limits are enforced per plan and reset each billing cycle — see current limits at [simplewa.com/#pricing](https://simplewa.com/#pricing).
- Trial (unpaid) accounts get exactly one send + one receive on their one allowed session, to evaluate the API before paying.

## Checking session status

```
GET https://simplewa.com/api/saas/orchestrator/sessions
X-API-Key: swa_live_...
```

Returns every session on your account with its current status: `creating`, `qr_pending`, `connected`, `needs_reconnect`, or `crashed`. A session must be `connected` before it can send.

## What's not yet on the multi-tenant API

Media messages (image/document/location) and contact lookups exist on SimpleWA's self-hosted engine but aren't yet exposed on this multi-tenant SaaS surface — text send/receive and webhooks are fully supported today. Check the [blog](https://simplewa.com/blogs) for updates as coverage expands.

## Automating without writing a backend

If you'd rather not write and host your own script, the official [n8n community node](n8n-integration.md) wraps this same endpoint with a visual node — see that guide for setup.
