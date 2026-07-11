# n8n Integration

The official **`n8n-nodes-simplewa`** community node lets you build WhatsApp chatbots, AI agents, and automations in n8n visually — no backend code required. Full guide with screenshots: [simplewa.com/integrations/n8n](https://simplewa.com/integrations/n8n).

## Install

In n8n: **Settings → Community Nodes → Install**, then search for **SimpleWA** (or install directly: `npm install n8n-nodes-simplewa` if you're running a custom n8n setup).

## Set up the credential

Add a new **SimpleWA API** credential with:

- **Server URL**: `https://simplewa.com`
- **API Key**: your key from the dashboard's **Settings → API Key** page (see [authentication.md](authentication.md))

Click **Test** — it calls a real, tenant-scoped endpoint, so a genuine pass/fail here always matches whether real node actions will actually work (rotating your key immediately fails this same test, not just real sends).

## The two nodes

**SimpleWA** (action node) — Session (List/Get/Create/Delete/Reassign) and Message (Send Text/Get Status/Get QR/Get Health) resources, plus Webhook management.

**SimpleWA Trigger** — starts a workflow on incoming events. Registers its webhook automatically on activation and deregisters it on deactivation — see [webhooks.md](webhooks.md) for the underlying event/payload contract. Default event: `message.received`.

## Common workflow patterns

- **Auto-reply bot**: SimpleWA Trigger (`message.received`) → a Switch/If node matching keywords → SimpleWA node (Send Text) with the reply.
- **AI agent**: SimpleWA Trigger → n8n's AI Agent node (with a Chat Model + Memory) → SimpleWA node (Send Text) with the model's response.
- **Order/shipping updates**: your e-commerce platform's trigger → SimpleWA node (Send Text) to notify the customer on WhatsApp.

Full walkthroughs for each of these are on the [blog](https://simplewa.com/blogs).

## Testing on your own server

If your n8n instance runs on your own VPS or behind Docker, make sure n8n's `WEBHOOK_URL` environment variable is set to your instance's **real public URL** — not an internal Docker/LAN IP. SimpleWA's webhook registration rejects private/internal addresses as a security measure (see [webhooks.md](webhooks.md)), so a misconfigured `WEBHOOK_URL` is the most common reason a Trigger node fails to activate.
