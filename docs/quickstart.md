# Quickstart

This guide connects your first WhatsApp number and sends a message through the hosted [SimpleWA](https://simplewa.com) API.

## 1. Create an account

Sign up at [simplewa.com](https://simplewa.com). New accounts start with a limited free trial, with no card required, so you can verify the connection and API before choosing a plan.

## 2. Create and connect a session

Open **Sessions** in the [dashboard](https://simplewa.com/dashboard), select **Create Session**, and give the session a name. When its QR code appears:

1. Open WhatsApp on your phone.
2. Go to **Linked Devices → Link a Device**.
3. Scan the QR code shown by SimpleWA.

Wait until the dashboard shows the session as `connected`.

## 3. Generate an API key

Open **Settings → API Key** and select **Generate**. Copy the `swa_live_...` key immediately; the plaintext value is displayed only once. See [Authentication](authentication.md) for rotation and security guidance.

## 4. Send your first text

```bash
curl -X POST https://simplewa.com/api/saas/gateway/sessions/{sessionId}/message \
  -H "X-API-Key: swa_live_..." \
  -H "Content-Type: application/json" \
  -d '{"to":"15551234567","body":"Hello from SimpleWA!"}'
```

Replace `{sessionId}` with the UUID shown on the session and `to` with the recipient's full international number, without `+`, spaces, or punctuation.

## 5. Try media or location

The same connected session can send images, video, audio, voice notes, documents, and locations. For example:

```bash
curl -X POST https://simplewa.com/api/saas/gateway/sessions/{sessionId}/send-location \
  -H "X-API-Key: swa_live_..." \
  -H "Content-Type: application/json" \
  -d '{
    "to":"15551234567",
    "latitude":40.7128,
    "longitude":-74.0060,
    "description":"Meeting point"
  }'
```

See [Sending messages](sending-messages.md) for every message type and request body.

## 6. Receive replies

Register a webhook to receive incoming messages in real time. See [Webhooks](webhooks.md), or use the [n8n integration](n8n-integration.md), whose Trigger node manages webhook registration automatically.

## Next steps

- [API reference](api-reference.md)
- [Sending messages](sending-messages.md)
- [Webhooks](webhooks.md)
- [SDKs and language clients](sdks.md)
- [n8n integration](n8n-integration.md)
- [Current plans and limits](https://simplewa.com/#pricing)
