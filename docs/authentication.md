# Authentication

SimpleWA supports two ways to authenticate against the API, depending on who's calling.

## API keys (for integrations, scripts, n8n)

Each tenant (account) has a single API key, generated from **[Settings → API Key](https://simplewa.com/dashboard)** in the dashboard. Send it on every request as a header:

```
X-API-Key: swa_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

Notes:

- The plaintext key is shown **exactly once**, right after generation — SimpleWA never stores or re-displays it. If you lose it, regenerate a new one (this immediately invalidates the old one everywhere it's in use, including any n8n credential or script referencing it).
- One key per tenant, not per session — it can call any endpoint scoped to your account, for any of your sessions.
- Regenerating rotates the key immediately; there's no grace period, so update every integration (n8n credential, scripts, etc.) at the same time you rotate.

This is the method used by the [official n8n community node](n8n-integration.md) and is the right choice for any external integration or backend script.

## Dashboard login (JWT)

The dashboard itself authenticates with a standard email/password login, issuing a short-lived JWT used for browser-session requests. This isn't meant for external scripts or integrations — use an API key for those instead.

## Common errors

| Response | Meaning |
|---|---|
| `401 Unauthorized` | Missing, malformed, or revoked API key |
| `403 Forbidden` | The key is valid but the requested session/resource doesn't belong to your account |
| `404 Not Found` | The resource ID doesn't exist |

See [simplewa.com/#pricing](https://simplewa.com/#pricing) for what each plan allows, and [sending-messages.md](sending-messages.md) for how the key is used on the actual send endpoint.
