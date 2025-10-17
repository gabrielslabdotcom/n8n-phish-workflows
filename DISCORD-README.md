# Discord Setup Guide (Beginner Friendly)

This guide shows you, step by step, how to connect Discord to your n8n workflow and use the `/phish` command. It assumes you have little to no prior experience.

What you’ll build:
- A Discord slash command `/phish` that opens a small form (modal) asking for:
  - Email (required)
  - Partial Subject (optional)
- When you submit, n8n validates your input, blocks the sender in Mimecast, and sends a private confirmation.

Files used:
- `discord-phish-workflow.json` (the n8n workflow)

---

## Part 1 — Prepare n8n (10 minutes)

1) Make sure n8n is running
- If you’re using Docker: ensure the n8n container is running and reachable on port 5678.

2) Set required environment variables (very important)
- You must set a public base URL so Discord can reach your workflow.
- You must provide your Mimecast token to the workflow.

Pick ONE method based on your setup:

- Docker Compose (recommended)
  - Edit your docker-compose.yml and add under `environment` for the n8n service:
    - `WEBHOOK_URL=https://YOUR_PUBLIC_URL` (for example, your Cloudflare tunnel URL)
    - `MIMECAST_TOKEN=your-mimecast-token`
  - Save and run: `docker compose up -d`

- Docker Desktop
  - Stop the n8n container
  - Actions → Duplicate/Edit → Environment
  - Add:
    - `WEBHOOK_URL=https://YOUR_PUBLIC_URL`
    - `MIMECAST_TOKEN=your-mimecast-token`
  - Save and start the container

- Local/systemd
  - In your terminal before starting n8n:
    - `export WEBHOOK_URL=https://YOUR_PUBLIC_URL`
    - `export MIMECAST_TOKEN=your-mimecast-token`
  - Start n8n

Notes:
- If `WEBHOOK_URL` is not available, set the trio instead:
  - `N8N_HOST=your.public.host`
  - `N8N_PROTOCOL=https`
  - `N8N_PORT=5678`
- Restart n8n after changing env vars.

3) Import and activate the workflow
- In n8n: import `discord-phish-workflow.json`
- Activate the workflow (toggle ON in the top right)
- Click the node named `Discord Interactions Webhook`
- Copy the `Production URL` shown there (you’ll use this in Discord). It should be your public URL, not `localhost`.

Tip: If it still shows `localhost`, your `WEBHOOK_URL` (or host/protocol variables) is not set correctly. Fix env vars and restart n8n.

---

## Part 2 — Make your n8n accessible from the internet (5 minutes)
Discord must be able to reach your n8n webhook URL over HTTPS.

Options:
- Cloudflare Tunnel (easy)
  - Install cloudflared
  - Run: `cloudflared tunnel --url http://localhost:5678`
  - Copy the https URL it prints (for example: `https://something.trycloudflare.com`)
  - Use this as `WEBHOOK_URL` and in Discord.

- ngrok (alternative)
  - Install ngrok
  - Run: `ngrok http 5678`
  - Use the generated https URL as `WEBHOOK_URL` and in Discord.

- Public reverse proxy (advanced)
  - Put n8n behind Nginx/Traefik with a real TLS certificate and a DNS name.

Important:
- Do NOT put authentication or redirects in front of the webhook path.
- The endpoint must respond in ~3 seconds.

---

## Part 3 — Create and configure your Discord Application (10 minutes)

1) Create the application
- Go to https://discord.com/developers/applications
- Click `New Application` → name it (e.g., `Security Phish`)
- Note these values on the application page:
  - `Application ID`
  - `Public Key`

2) Set the Interactions Endpoint URL
- On the application page, set `Interactions Endpoint URL` to the `Production URL` you copied from the n8n Webhook node.
  - Example: `https://your-public-url/webhook/discord/interactions`
- Click Save

If Discord says “The specified interactions endpoint url could not be verified.”
- Make sure your workflow is activated.
- Make sure the Production URL matches exactly (no trailing slash).
- Test with:
  - `curl -i -X POST https://YOUR_PUBLIC_URL/webhook/discord/interactions -H "Content-Type: application/json" -d '{ "type": 1 }'`
  - Expect: HTTP 200 and body `{"type":1}`
- If you see 404 or localhost, fix `WEBHOOK_URL` and restart n8n.

3) Invite a bot (optional but recommended for quick command registration)
- In the Developer Portal → OAuth2 → URL Generator
  - Scopes: `bot`, `applications.commands`
  - Permissions: none required for this flow (0)
- Copy the URL and open it to invite the bot to your server (guild)
- On the Bot tab: click `Reset Token` and copy your `Bot Token` (keep it secret!)

---

## Part 4 — Register the `/phish` command (5 minutes)
You can register the command either globally (takes up to 1 hour) or for a specific guild (instant).

A) Guild command (instant; recommended for testing)
- Replace the placeholders and run:

```bash
curl -X PUT \
  -H "Authorization: Bot YOUR_BOT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '[{"name":"phish","type":1,"description":"Report suspected phishing"}]' \
  https://discord.com/api/v10/applications/YOUR_APP_ID/guilds/YOUR_GUILD_ID/commands
```

B) Global command (can take up to 1 hour to appear)

```bash
curl -X PUT \
  -H "Authorization: Bot YOUR_BOT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '[{"name":"phish","type":1,"description":"Report suspected phishing"}]' \
  https://discord.com/api/v10/applications/YOUR_APP_ID/commands
```

Check your command
- In your server, type `/` and search for `phish`
- If you used global, wait up to 60 minutes; use guild for instant results

---

## Part 5 — Test the flow (2 minutes)
1) In Discord, run `/phish`
2) A form opens asking for Email (required) and Partial Subject (optional)
3) Submit the form
4) You should see a private confirmation and the Mimecast sender block should run

---

## Common roadblocks and fixes

- 401 Unauthorized when registering the command
  - The `Authorization` header must start with `Bot ` (with a space)
  - Use the Bot Token from your application’s Bot tab
  - Test your token: `curl -H "Authorization: Bot YOUR_BOT_TOKEN" https://discord.com/api/v10/users/@me`
  - If you posted your token publicly, reset it immediately

- Unknown Application (code 10002)
  - Use the correct `YOUR_APP_ID` from the application’s General Information page
  - Make sure the token belongs to the SAME application
  - Remove quotes/spaces from IDs

- Interactions endpoint URL could not be verified
  - Workflow must be active
  - Production URL must be public, no redirects/auth, responds with `{ "type": 1 }` to a PING
  - If you see 404 or localhost in the URL, set `WEBHOOK_URL` to your public URL and restart n8n

- Production URL shows localhost
  - Set `WEBHOOK_URL=https://your-public-url` (or set `N8N_HOST/N8N_PROTOCOL/N8N_PORT`)
  - Restart n8n; copy the Production URL again from the Webhook node

- Where to set `MIMECAST_TOKEN`?
  - As an environment variable on the n8n container/service (Docker Compose, Docker Desktop, Portainer, or local environment). Do not set in the Exec console.

- Tunnel specific tips
  - Cloudflare Tunnel: run `cloudflared tunnel --url http://localhost:5678` and use the printed https URL
  - ngrok: run `ngrok http 5678` and use the https URL
  - Do not protect the webhook path with Cloudflare Access or Basic Auth

---

## Next steps (optional hardening)
- Implement Ed25519 signature verification using your Public Key (recommended for production)
- Restrict who can run `/phish` inside your server
- Add logging/alerting in n8n for failures

You’re done! If you get stuck, recheck the roadblocks section above and confirm each step exactly as shown.
