# JavaScript and TypeScript client guide

This guide uses the native `fetch` available in Node.js 18 and newer. The reusable client keeps authentication, timeout handling, and endpoint construction in one place and works from JavaScript or TypeScript.

## Prerequisites

- Node.js 18+
- A connected SimpleWA session
- An API key generated under **Dashboard → Settings → API Key**

Store configuration in environment variables:

```bash
export SIMPLEWA_API_KEY="swa_live_..."
export SIMPLEWA_SESSION_ID="your-session-uuid"
```

## Reusable client

```typescript
type JsonObject = Record<string, unknown>;

class SimpleWAClient {
  constructor(
    private readonly apiKey: string,
    private readonly baseUrl = "https://simplewa.com",
  ) {}

  private async request<T>(path: string, body: JsonObject): Promise<T> {
    const response = await fetch(`${this.baseUrl}${path}`, {
      method: "POST",
      headers: {
        "X-API-Key": this.apiKey,
        "Content-Type": "application/json",
      },
      body: JSON.stringify(body),
      signal: AbortSignal.timeout(15_000),
    });

    const payload = await response.json().catch(() => ({}));
    if (!response.ok) {
      const message = (payload as { message?: string }).message ?? `HTTP ${response.status}`;
      throw new Error(`SimpleWA request failed: ${message}`);
    }
    return payload as T;
  }

  sendText(sessionId: string, to: string, body: string) {
    return this.request(`/api/saas/gateway/sessions/${encodeURIComponent(sessionId)}/message`, { to, body });
  }

  sendMedia(sessionId: string, input: JsonObject) {
    return this.request(`/api/saas/gateway/sessions/${encodeURIComponent(sessionId)}/send-media`, input);
  }

  sendLocation(sessionId: string, input: JsonObject) {
    return this.request(`/api/saas/gateway/sessions/${encodeURIComponent(sessionId)}/send-location`, input);
  }
}
```

## Send text

```typescript
const client = new SimpleWAClient(process.env.SIMPLEWA_API_KEY!);

const result = await client.sendText(
  process.env.SIMPLEWA_SESSION_ID!,
  "15551234567",
  "Hello from SimpleWA and Node.js!",
);

console.log(result);
```

Use the full international recipient number without `+`, spaces, or punctuation.

## Send an image or document

```typescript
import { readFile } from "node:fs/promises";

const base64 = (await readFile("invoice.pdf")).toString("base64");

await client.sendMedia(process.env.SIMPLEWA_SESSION_ID!, {
  to: "15551234567",
  base64,
  mimetype: "application/pdf",
  filename: "invoice.pdf",
  caption: "Your invoice",
});
```

## Send a location

```typescript
await client.sendLocation(process.env.SIMPLEWA_SESSION_ID!, {
  to: "15551234567",
  latitude: 40.7128,
  longitude: -74.0060,
  description: "Meeting point",
});
```

## Production checklist

- Keep the API key in a server-side secret manager.
- Set a request timeout and retry only transient failures with exponential backoff.
- Do not blindly retry `400`, `401`, `403`, or `404` responses.
- Log the session ID and HTTP status, never the API key or message contents.
- Verify webhook signatures before processing incoming messages.

See [Webhooks](webhooks.md), [Sending messages](sending-messages.md), and the full [API reference](api-reference.md).

