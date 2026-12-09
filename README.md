# Taly Plugin for Grok Bot, Grok Build & Cursor

Connect your [Taly](https://talyup.io) trade business to Grok Bot, Grok Build, and Cursor web/cloud agents through Taly's remote MCP server (`https://mcp.talyup.io/mcp`).

## What this connector can do

Everything runs with the signed-in manager's Taly permissions:

- **Read:** look up projects, job cards, sites, contacts, notes, tasks, pins, schedules, quotes, invoices, expenses, and timesheets.
- **Create & update:** create and edit job cards, schedule bookings, quotes, invoices, contacts, tasks, notes, and time entries; upload receipts and job files via signed-in Taly app links (`get_upload_link`).
- **Delete, archive & external actions:** delete or bin records (job cards, expenses, notes, tasks, bookings, files) and archive contacts; send quote and invoice emails to customers; approve invoices into Xero; approve timesheets; post team chat messages and notices; create automations; and link Xero Payroll employees.

## Requirements

- A Taly **manager** account on a **full seat** (Licence Owner, Administrator, Project Manager, or Supervisor). Team members and lite seats cannot connect AI assistants.
- Runs in **Grok Bot**, **Grok Build**, and **Cursor web/cloud agents** (Grok Bot / Cursor cloud agents use `mcp.json` with `https://talyup.io/oauth/grok-bot.json`; Grok Build uses `.mcp.json` with xAI's `https://grok.com/oauth/mcp-client.json`; Cursor Desktop local callbacks are not enabled).

## Authentication & security

- Sign-in uses OAuth 2.0 Authorization Code with PKCE via Taly's Auth0 Universal Login and Client ID Metadata Documents (`https://talyup.io/oauth/grok-bot.json` for Grok Bot / Cursor cloud agents, and `https://grok.com/oauth/mcp-client.json` for Grok Build).
- **Do not connect a personal manager account to a shared or Team Bot connector.** Anyone who can prompt a shared bot acts with the authorizing manager's full Taly permissions (including emailing clients, approving invoices to Xero, and deleting records), and every action is recorded under that manager's name.
- Every change made through this plugin is logged in Taly under **Settings > Activity** as `<Your Name> via Grok`.
- Tool responses never expose presigned file download URLs or storage keys; files are referenced by metadata or signed-in app links.

## Support

Questions or issues? Visit [talyup.io/contact](https://talyup.io/contact) or email `support@talyup.io`.
