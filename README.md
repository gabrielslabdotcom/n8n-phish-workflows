# Slack /phish Workflow

This repository contains an n8n workflow that allows security users to report suspected phishing directly from Slack via a slash command. The workflow opens a modal to collect a required email address and an optional partial subject, validates inputs, provides an ephemeral confirmation, and can block the sender in Mimecast.

## What it does
- Adds a Slack slash command `/phish` that opens a modal with:
  - Email (required, validated)
  - Partial subject (optional)
- On submit, validates input and sends an ephemeral confirmation to the requester
- Performs a Mimecast sender block using the provided email

## Files
- `slack-phish-workflow.json`: The n8n workflow for the `/phish` command
- `SLACK-SETUP.md`: Minimal Slack app setup instructions

## Prerequisites
- n8n instance (self-hosted or cloud)
- Slack app with scopes: `commands`, `chat:write`
- Mimecast API credentials (admin access to block lists)
- Environment variable `SLACK_SIGNING_SECRET` set in n8n

## Installation
1. Import the workflow file into n8n:
   ```bash
   cp slack-phish-workflow.json /path/to/n8n/workflows/
   ```
2. Configure Slack credentials (Bot Token) in n8n and select them in the Slack nodes
3. Set `SLACK_SIGNING_SECRET` in your n8n environment
4. Follow `SLACK-SETUP.md` to configure the slash command and interactivity URLs
5. Activate the workflow in n8n

## Usage
- In Slack, type `/phish`
- Enter the required email and optional partial subject
- Submit; you will receive an ephemeral confirmation
- The workflow will attempt to block the sender in Mimecast

## Security
- Slack request signature verification is enforced
- Basic email validation is applied in the modal submission handler
- Consider restricting command access to approved users or channels in Slack

## Troubleshooting
- Check n8n execution logs for node errors
- Ensure `SLACK_SIGNING_SECRET` is correctly set
- Verify Slack app scopes and that the app is installed in the workspace
- Confirm Mimecast credentials and permissions

## Version History
- v1.0: Initial Slack `/phish` modal workflow
