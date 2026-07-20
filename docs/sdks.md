# SDKs and language clients

SimpleWA exposes one HTTPS API, so JavaScript/TypeScript, Python, and PHP applications all use the same tenant-scoped API key and session endpoints.

## Choose a guide

| Language | Requirements | Guide |
|---|---|---|
| JavaScript / TypeScript | Node.js 18+ | [JavaScript and TypeScript](sdk-javascript.md) |
| Python | Python 3.9+ | [Python](sdk-python.md) |
| PHP / Laravel | PHP 8.1+ | [PHP and Laravel](sdk-php.md) |

Each guide includes a small reusable client, text, media, and location examples, error handling, and production recommendations. The examples call the hosted SaaS endpoints directly and do not require a framework.

## Shared configuration

Every client needs:

```text
Base URL:  https://simplewa.com
API key:   swa_live_...
Session:   the UUID shown in Dashboard → Sessions
```

Generate the key under **Dashboard → Settings → API Key**. Send it as `X-API-Key` on every protected request and never expose it in browser-side JavaScript, mobile application bundles, screenshots, logs, or source control.

## Shared send endpoints

| Message type | Method and path |
|---|---|
| Text | `POST /api/saas/gateway/sessions/{sessionId}/message` |
| Image, video, audio, or document | `POST /api/saas/gateway/sessions/{sessionId}/send-media` |
| Location | `POST /api/saas/gateway/sessions/{sessionId}/send-location` |

For all endpoints and request fields, see the [API reference](api-reference.md) and [sending messages](sending-messages.md).

## n8n

For no-code and low-code projects, use the [`n8n-nodes-simplewa`](https://www.npmjs.com/package/n8n-nodes-simplewa) community node and follow the [n8n integration guide](n8n-integration.md).

## Next steps

- [Quickstart](quickstart.md)
- [Authentication](authentication.md)
- [Webhooks](webhooks.md)
- [API reference](api-reference.md)

