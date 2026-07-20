# n8n integration

The official [`n8n-nodes-simplewa`](https://www.npmjs.com/package/n8n-nodes-simplewa) community package connects SimpleWA to n8n for chatbots, AI agents, notifications, and business workflows. Version `0.2.0` added media and location sending.

## Install

In n8n, open **Settings → Community Nodes → Install**, enter `n8n-nodes-simplewa`, accept the community-node warning, and install it.

For a custom self-hosted setup, you can install the package in the n8n environment:

```bash
npm install n8n-nodes-simplewa
```

Restart n8n if the SimpleWA nodes do not appear immediately.

## Configure credentials

Create a **SimpleWA API** credential with:

- **Server URL:** `https://simplewa.com`
- **API Key:** the `swa_live_...` value generated in **Dashboard → Settings → API Key**

Select **Test** to validate the credential against your tenant. See [Authentication](authentication.md) before rotating a key used by an active workflow.

## SimpleWA action node

The action node currently supports:

| Resource | Operations |
|---|---|
| Session | List, Get, Create, Delete, Reassign |
| Message | Send Text, Send Image, Send Video, Send Audio, Send Document, Send Location, Get Status, Get QR, Get Health |
| Webhook | Create, List, Get, Update, Delete |

### Media input

For image, video, audio, and document operations, choose one of these sources:

- **Input Binary Field** — uses binary output from nodes such as HTTP Request, Google Drive, Read/Write Files from Disk, form upload, or email. The default field is `data`.
- **Base64** — accepts raw Base64 or a complete `data:...;base64,...` URL.

Binary input automatically keeps the source MIME type and filename. You can override either value in the SimpleWA node. Images, videos, and documents can include captions; audio can be sent as a regular audio file or a push-to-talk voice note.

### Location input

Use **Message → Send Location**, enter latitude and longitude, and optionally add a description and address. Latitude accepts `-90` to `90`; longitude accepts `-180` to `180`.

## SimpleWA Trigger node

The Trigger node starts a workflow from these live events:

- `message.received`
- `message.sent`
- `worker.offline`

It registers its webhook when the workflow is activated and removes it when deactivated. You may optionally limit the trigger to one session ID.

`session.status_changed` may appear in some older node choices but is not currently emitted by the SaaS backend; do not build a workflow around it yet.

## Workflow patterns

- **Auto-reply:** SimpleWA Trigger → Switch/If → SimpleWA Send Text.
- **AI support agent:** SimpleWA Trigger → AI Agent with model and memory → SimpleWA Send Text.
- **Document delivery:** invoice/storage node → SimpleWA Send Document using the incoming binary field.
- **Voice-note assistant:** SimpleWA Trigger → speech/AI steps → SimpleWA Send Audio with **Send as Voice Note** enabled.
- **Order tracking:** commerce trigger → lookup order → SimpleWA Send Text or Send Location.

The [n8n integration page](https://simplewa.com/integrations/n8n) includes visual examples and workflow ideas.

## Self-hosted n8n troubleshooting

The Trigger requires a publicly reachable HTTPS callback. Set n8n's `WEBHOOK_URL` to the instance's real public URL, not a Docker hostname, LAN address, `localhost`, or loopback address. SimpleWA rejects private/internal webhook targets for security.

If a media operation fails:

1. Confirm the SimpleWA package is `0.2.0` or newer.
2. Confirm the selected binary field exists on the incoming item.
3. Check that the decoded file is no larger than 15 MiB.
4. Set a MIME type override if the upstream node did not provide one.
5. Confirm the SimpleWA session is connected.
