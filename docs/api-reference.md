# SaaS API reference

This is the current public REST surface used by the SimpleWA dashboard and official n8n node.

## Base URL and authentication

```text
Base URL: https://simplewa.com
Header:   X-API-Key: swa_live_...
```

Send JSON request bodies with `Content-Type: application/json`. All listed endpoints are tenant-scoped: an API key cannot access another account's sessions or webhook configurations.

## Sessions

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/saas/orchestrator/sessions` | List the account's sessions |
| `POST` | `/api/saas/orchestrator/sessions` | Create a session with `{ "name": "Support" }` |
| `GET` | `/api/saas/orchestrator/sessions/{sessionId}` | Get one session |
| `DELETE` | `/api/saas/orchestrator/sessions/{sessionId}` | Permanently destroy a session |
| `POST` | `/api/saas/orchestrator/sessions/{sessionId}/reassign` | Move a session to a healthy worker |

## Session connection and health

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/saas/gateway/sessions/{sessionId}/status` | Read the live session status |
| `GET` | `/api/saas/gateway/sessions/{sessionId}/qr` | Get the current QR code |
| `GET` | `/api/saas/gateway/sessions/{sessionId}/health` | Check the session container health |

## Sending

| Method | Path | Required body fields |
|---|---|---|
| `POST` | `/api/saas/gateway/sessions/{sessionId}/message` | `to`, `body` |
| `POST` | `/api/saas/gateway/sessions/{sessionId}/send-media` | `to`, `base64`, `mimetype` |
| `POST` | `/api/saas/gateway/sessions/{sessionId}/send-location` | `to`, `latitude`, `longitude` |

Media also accepts `filename`, `caption`, and `ptt`. Location also accepts `description` and `address`. See [Sending messages](sending-messages.md) for full examples.

## Webhook configurations

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/saas/webhooks` | Create a configuration |
| `GET` | `/api/saas/webhooks` | List configurations |
| `GET` | `/api/saas/webhooks/{webhookId}` | Get one configuration |
| `PATCH` | `/api/saas/webhooks/{webhookId}` | Update a configuration |
| `DELETE` | `/api/saas/webhooks/{webhookId}` | Delete a configuration |

See [Webhooks](webhooks.md) for events, payloads, HMAC signatures, and retry behavior.

## Common responses

| Status | Meaning |
|---:|---|
| `200` / `201` | Request succeeded |
| `204` | Delete succeeded with no response body |
| `400` | Invalid body, disconnected/unassigned session, unsafe webhook URL, or oversized media |
| `401` | Missing, invalid, or revoked API key |
| `403` | Resource belongs to another tenant, or a trial/plan quota prevents sending |
| `404` | Session or webhook configuration was not found |
| `429` | A rate limit was reached |
| `502` | The assigned worker or session container could not be reached |

## Important limits

- A session must be connected before it can send.
- Direct media requests use raw Base64 and currently allow up to 15 MiB decoded per file.
- Message and session limits depend on the active plan; see [live pricing](https://simplewa.com/#pricing).
- Only send to recipients who have consented to receive your WhatsApp messages.

For no-code usage, see the [n8n integration](n8n-integration.md).
