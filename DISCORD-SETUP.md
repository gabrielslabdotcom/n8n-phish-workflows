# Discord /phish Setup (Minimal)

## 1) Create a Discord Application
- Go to https://discord.com/developers/applications
- New Application → name it (e.g., Security Phish)
- Record the Application ID and Public Key

## 2) Bot (optional for follow-ups via webhook token)
- Add a Bot only if you plan to post via bot HTTP APIs requiring a token
- For interaction response followups using the interaction token you do not need a bot token

## 3) Interactions Endpoint
- In Application → General Information → Interactions Endpoint URL
  - Set to: https://YOUR_N8N_HOST/webhook/discord/interactions
- n8n route must respond to PING with `{ "type": 1 }`
- Implement Ed25519 signature verification in production using headers:
  - `X-Signature-Ed25519`
  - `X-Signature-Timestamp`
  - Public Key from your application

## 4) Register Slash Command `/phish`
- Use Discord application commands (global or guild) registration (via REST or a one-time script):
  - name: phish
  - type: 1 (CHAT_INPUT)
  - description: Report suspected phishing
- On invocation, your endpoint will receive type 2 (APPLICATION_COMMAND) and should respond with a modal (type 9)

## 5) Permissions
- If using a bot, ensure it is invited to your guild with appropriate permissions to send messages where needed

## 6) Environment
- Set `MIMECAST_TOKEN` in the n8n environment for Mimecast API

## 7) Test
- In the target guild, run `/phish`
- Modal prompts for Email (required) and Partial subject (optional)
- Submit; you should see an ephemeral follow-up and Mimecast block execution
