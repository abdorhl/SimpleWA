# Python client guide

This guide uses [`httpx`](https://www.python-httpx.org/) to create a small reusable synchronous client for the hosted SimpleWA API.

## Prerequisites

- Python 3.9+
- A connected SimpleWA session
- An API key generated under **Dashboard → Settings → API Key**

```bash
python -m venv .venv
source .venv/bin/activate
pip install httpx

export SIMPLEWA_API_KEY="swa_live_..."
export SIMPLEWA_SESSION_ID="your-session-uuid"
```

## Reusable client

```python
from typing import Any
from urllib.parse import quote

import httpx


class SimpleWAClient:
    def __init__(self, api_key: str, base_url: str = "https://simplewa.com") -> None:
        self.http = httpx.Client(
            base_url=base_url,
            headers={"X-API-Key": api_key},
            timeout=15.0,
        )

    def _post(self, path: str, body: dict[str, Any]) -> dict[str, Any]:
        response = self.http.post(path, json=body)
        response.raise_for_status()
        return response.json()

    def send_text(self, session_id: str, to: str, body: str) -> dict[str, Any]:
        session = quote(session_id, safe="")
        return self._post(
            f"/api/saas/gateway/sessions/{session}/message",
            {"to": to, "body": body},
        )

    def send_media(self, session_id: str, body: dict[str, Any]) -> dict[str, Any]:
        session = quote(session_id, safe="")
        return self._post(f"/api/saas/gateway/sessions/{session}/send-media", body)

    def send_location(self, session_id: str, body: dict[str, Any]) -> dict[str, Any]:
        session = quote(session_id, safe="")
        return self._post(f"/api/saas/gateway/sessions/{session}/send-location", body)

    def close(self) -> None:
        self.http.close()
```

## Send text

```python
import os

client = SimpleWAClient(os.environ["SIMPLEWA_API_KEY"])

try:
    result = client.send_text(
        os.environ["SIMPLEWA_SESSION_ID"],
        "15551234567",
        "Hello from SimpleWA and Python!",
    )
    print(result)
finally:
    client.close()
```

## Send an image or document

```python
import base64

with open("invoice.pdf", "rb") as file:
    encoded = base64.b64encode(file.read()).decode("ascii")

client.send_media(os.environ["SIMPLEWA_SESSION_ID"], {
    "to": "15551234567",
    "base64": encoded,
    "mimetype": "application/pdf",
    "filename": "invoice.pdf",
    "caption": "Your invoice",
})
```

## Send a location

```python
client.send_location(os.environ["SIMPLEWA_SESSION_ID"], {
    "to": "15551234567",
    "latitude": 40.7128,
    "longitude": -74.0060,
    "description": "Meeting point",
})
```

## Handle errors

```python
try:
    client.send_text(session_id, "15551234567", "Hello")
except httpx.HTTPStatusError as error:
    print(error.response.status_code, error.response.text)
except httpx.TimeoutException:
    print("SimpleWA request timed out")
```

Keep the API key server-side, retry only transient failures with backoff, and verify webhook signatures before processing inbound messages.

See [Webhooks](webhooks.md), [Sending messages](sending-messages.md), and the full [API reference](api-reference.md).

