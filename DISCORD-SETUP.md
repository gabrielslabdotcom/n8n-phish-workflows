# Discord /phish Setup (Step‑by‑Step)

Follow these steps to get the Discord workflow running quickly. You’ll only do this once.

## What you’ll need
- A Discord account with permission to create/manage an application
- Your n8n base URL (e.g., https://n8n.company.com)
- Mimecast API token in n8n env as `MIMECAST_TOKEN`

---

## 1) Create the Discord Application (3 minutes)
1. Open: https://discord.com/developers/applications
2. Click "New Application" → name it (e.g., "Security Phish").
3. In the left menu, note these values:
   - Application ID
   - Public Key (you’ll need this later for signature verification)

You don’t need to add a Bot for this minimal flow.

---

## 2) Set the Interactions Endpoint URL (2 minutes)
1. In your application, go to "General Information".
2. Set Interactions Endpoint URL to:
   - https://YOUR_N8N_HOST/webhook/discord/interactions
   - Example: https://n8n.company.com/webhook/discord/interactions
3. Click Save.

This lets Discord send your slash command and modal submissions to n8n.

---

## 3) Register the `/phish` Slash Command (5 minutes)
You have two options: quick (guild-only) or global. Guild (server) commands appear almost immediately.

Option A — Guild command (recommended for testing):
- Use a one-time REST call (you can run from a terminal with curl):

  ```bash
  # Replace PLACEHOLDERS: APPLICATION_ID, GUILD_ID, BOT_TOKEN
  curl -X PUT \
    -H "Authorization: Bot BOT_TOKEN" \
    -H "Content-Type: application/json" \
    -d '[{"name":"phish","type":1,"description":"Report suspected phishing"}]' \
    https://discord.com/api/v10/applications/APPLICATION_ID/guilds/GUILD_ID/commands
  ```

Option B — Global command (takes up to 1 hour to propagate):

  ```bash
  # Replace PLACEHOLDERS: APPLICATION_ID, BOT_TOKEN
  curl -X PUT \
    -H "Authorization: Bot BOT_TOKEN" \
    -H "Content-Type: application/json" \
    -d '[{"name":"phish","type":1,"description":"Report suspected phishing"}]' \
    https://discord.com/api/v10/applications/APPLICATION_ID/commands
  ```

Notes:
- If you don’t have a Bot token, you can alternatively register commands using a short script or your preferred tool. A bot is not required for the interactions flow itself, only for this registration convenience.

---

## 4) Import and Activate the Workflow in n8n (2 minutes)
1. Import `discord-phish-workflow.json` into n8n.
2. Set environment variable `MIMECAST_TOKEN` for the Mimecast HTTP request node.
3. Activate the workflow.

---

## 5) Test the Flow (2 minutes)
1. In your Discord server (guild), type `/phish` and run it.
2. A modal opens asking for:
   - Email (required)
   - Partial Subject (optional)
3. Submit the modal.
4. You should see an ephemeral confirmation and the Mimecast sender block should run.

If the modal doesn’t appear:
- Confirm the command exists (try `/` and search for `phish`).
- For guild commands, make sure you targeted the correct GUILD_ID during registration.
- Check n8n executions for any errors.

---

## Using n8n locally (dev-friendly)
If n8n runs on your laptop or a private network, expose it securely so Discord can reach your Interactions endpoint.

Options:
- ngrok
  - Run: `ngrok http 5678`
  - Set Interactions Endpoint URL to: `https://YOUR-NGROK-SUBDOMAIN/webhook/discord/interactions`
- Cloudflare Tunnel
  - Run: `cloudflared tunnel --url http://localhost:5678`
  - Use the generated https URL as your Interactions Endpoint
- Public reverse proxy
  - Put n8n behind Nginx/Traefik with TLS (Let’s Encrypt) and a DNS record

Requirements:
- HTTPS endpoint
- Respond within ~3 seconds
- Use guild commands for faster testing

---

## Optional: Signature Verification (Recommended)
Discord signs requests using Ed25519. For production hardening, verify signatures using:
- Headers: `X-Signature-Ed25519` and `X-Signature-Timestamp`
- Your app’s Public Key (from the developer portal)

This workflow includes a note where to add verification logic inside the Function node. You can deploy behind a trusted reverse proxy that performs the verification, or implement it in the node if you prefer.

---

## Quick Troubleshooting
- 401/403 when registering commands: ensure the Bot token is correct and the bot is added to the server (for guild commands).
- Command not visible: global commands can take up to an hour; use a guild command for instant testing.
- n8n receives requests but fails: check environment variables and ensure the workflow is active.
- Mimecast action fails: verify `MIMECAST_TOKEN` and that it has permission to add blocked senders.

---

## What’s created
- Slash command `/phish` → Discord calls your n8n endpoint
- n8n replies with a modal → User enters Email and optional Partial Subject
- On submit → n8n validates and blocks the sender in Mimecast → sends a private confirmation back in Discord
