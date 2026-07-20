<p align="center">
  <img src="assets/logo.png" alt="SimpleWA logo" width="96" height="96">
</p>

<h1 align="center">SimpleWA</h1>

<p align="center"><strong>A managed, multi-tenant WhatsApp API for developers, teams, and n8n automations.</strong></p>

Connect one or more WhatsApp numbers, send text and media, receive messages through signed webhooks, and manage everything from one dashboard.

- **Website:** [simplewa.com](https://simplewa.com)
- **Dashboard:** [simplewa.com/dashboard](https://simplewa.com/dashboard)
- **Pricing:** [simplewa.com/#pricing](https://simplewa.com/#pricing)
- **Guides:** [simplewa.com/blogs](https://simplewa.com/blogs)
- **n8n integration:** [simplewa.com/integrations/n8n](https://simplewa.com/integrations/n8n)

## What you can build

- WhatsApp chatbots and AI agents
- Order, booking, shipping, and payment notifications
- Lead capture and CRM workflows
- Customer-support routing and auto-replies
- Google Sheets, forms, calendar, and database automations
- Custom n8n workflows, with optional managed n8n hosting and 24/7 professional support

## Platform capabilities

- **Isolated sessions** — every linked number runs in its own container.
- **REST API** — send text, images, video, audio, voice notes, documents, and locations.
- **Real-time webhooks** — receive `message.received`, `message.sent`, and `worker.offline` events.
- **Tenant security** — API keys and ownership checks keep each account's data and sessions isolated.
- **Dashboard** — manage sessions, QR connection, chats, campaigns, usage, API keys, and billing.
- **n8n-native** — use the official [`n8n-nodes-simplewa`](https://www.npmjs.com/package/n8n-nodes-simplewa) community package without writing a backend.

## Quick start

Create and connect a session in the [dashboard](https://simplewa.com/dashboard), generate an API key from **Settings → API Key**, then send a message:

```bash
curl -X POST https://simplewa.com/api/saas/gateway/sessions/{sessionId}/message \
  -H "X-API-Key: swa_live_..." \
  -H "Content-Type: application/json" \
  -d '{"to":"15551234567","body":"Hello from SimpleWA!"}'
```

See the [complete quickstart](docs/quickstart.md) for session setup and QR linking.

## Documentation

| Guide | What it covers |
|---|---|
| [Quickstart](docs/quickstart.md) | Create a session, scan the QR code, and send your first message |
| [API reference](docs/api-reference.md) | Current SaaS REST endpoints and request bodies |
| [Authentication](docs/authentication.md) | API keys, dashboard login, rotation, and common errors |
| [Sending messages](docs/sending-messages.md) | Text, images, video, audio, documents, and locations |
| [Webhooks](docs/webhooks.md) | Registration, events, retries, payloads, and HMAC verification |
| [n8n integration](docs/n8n-integration.md) | Install the node, send every supported message type, and use triggers |
| [SDKs and language clients](docs/sdks.md) | JavaScript/TypeScript, Python, and PHP client guides |

## SDKs, language guides, and n8n

- [JavaScript / TypeScript SDK guide](docs/sdk-javascript.md)
- [Python SDK guide](docs/sdk-python.md)
- [PHP / Laravel SDK guide](docs/sdk-php.md)
- [n8n community node](https://www.npmjs.com/package/n8n-nodes-simplewa) — `npm install n8n-nodes-simplewa`

## Plans and custom automation

Every account starts with a limited free trial so you can connect a session and verify the API before paying. Paid limits and prices are shown on the live [pricing page](https://simplewa.com/#pricing).

Need an end-to-end workflow instead of only API access? SimpleWA also offers custom n8n automation, optional managed n8n hosting, and 24/7 professional support. The price is quoted from the workflow's scope and complexity; use **Contact us** on the pricing page to describe the project.

## Support

Questions, implementation help, or custom workflow requests: [hello@simplewa.com](mailto:hello@simplewa.com).

## License

MIT — see [LICENSE](LICENSE).
