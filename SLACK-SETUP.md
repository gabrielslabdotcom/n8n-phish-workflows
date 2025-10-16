# Slack /phish Setup (Minimal)

## 1) Create Slack App
- From https://api.slack.com/apps → Create New App (from scratch)
- Basic Information → App-Level tokens not required

## 2) Scopes
- OAuth & Permissions → Bot Token Scopes:
  - commands
  - chat:write

Install the app to your workspace; copy the Bot Token (xoxb-...).

## 3) Slash Command
- Slash Commands → Create New Command
  - Command: /phish
  - Request URL: https://YOUR_N8N_HOST/webhook/slack/phish/command
  - Short description: Report suspected phishing
  - Usage hint: leave empty (we use a modal)

## 4) Interactivity
- Interactivity & Shortcuts → Turn On
- Request URL: https://YOUR_N8N_HOST/webhook/slack/phish/submit

## 5) Environment
- Set `SLACK_SIGNING_SECRET` in n8n environment

## 6) n8n Credentials
- In n8n, create Slack credential (Bot Token).
- In the workflow nodes using Slack API, select this credential.

## 7) Test
- In Slack, type `/phish` and submit.
- Modal prompts for Email (required) and Partial subject (optional).
- Submission gives ephemeral confirmation and triggers Mimecast block.
