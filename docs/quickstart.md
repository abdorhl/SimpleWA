# Quickstart

This walks through connecting your first WhatsApp number and sending a message through the [SimpleWA](https://simplewa.com) API.

## 1. Create an account

Sign up at [simplewa.com](https://simplewa.com). Every new account starts on a free trial — no plan or card required up front. The trial lets you connect one session and send one message / receive one message so you can confirm everything works before paying.

## 2. Create a session and connect a number

From the [dashboard](https://simplewa.com/dashboard)'s Sessions page, click **Create Session** and give it a name. SimpleWA spins up an isolated environment for that number and shows you a QR code — open WhatsApp on your phone, go to **Linked Devices → Link a Device**, and scan it.

Once scanned, the session's status flips to `connected` within a few seconds, visible live on the Sessions page.

## 3. Generate an API key

Go to **Settings → API Key** in the dashboard and click **Generate**. The plaintext key (`swa_live_...`) is shown exactly once — copy it somewhere safe. See [authentication.md](authentication.md) for how it's used.

## 4. Send your first message

```bash
curl -X POST https://simplewa.com/api/saas/gateway/sessions/{sessionId}/message \
  -H "X-API-Key: swa_live_..." \
  -H "Content-Type: application/json" \
  -d '{"to": "15551234567", "body": "Hello from SimpleWA!"}'
```

Replace `{sessionId}` with the session's ID (shown in the dashboard's session card) and `to` with the recipient's number in international format, no `+` or leading zeros.

## 5. Receive messages back

Register a webhook so incoming replies reach your own server or automation tool in real time — see [webhooks.md](webhooks.md). If you'd rather build this visually without writing a webhook receiver yourself, the official [n8n community node](n8n-integration.md) handles registration automatically.

## Next steps

- [Sending Messages](sending-messages.md) — full request/response shape, rate limits, delivery status
- [Webhooks](webhooks.md) — payload shape and signature verification
- [n8n Integration](n8n-integration.md) — build chatbots and automations without a backend
- Full pricing and plan limits: [simplewa.com/#pricing](https://simplewa.com/#pricing)
