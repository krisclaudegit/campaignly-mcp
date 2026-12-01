# Campaignly MCP Server

[Campaignly](https://campaignly.net) is a Google Ads, SEO and website platform for local businesses.

This repository is a public placeholder for Campaignly's **hosted remote MCP server**, listed in the official MCP Registry as [`net.campaignly/mcp`](https://registry.modelcontextprotocol.io). The server source code is not public. This repo exists so reviewers and directories have a stable public URL and a short description of the service.

Campaignly is a product of Tremio Inc.

## Hosted server

There is nothing to install. The server lives at one address:

- **URL:** https://campaignly.net/api/mcp
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1. The server returns a 401 with resource metadata so the client can discover how to sign in. You do not paste a client secret for the usual public-client flow.
- **App:** https://campaignly.net
- **Setup guide:** https://campaignly.net/mcp

Connect an agent at https://campaignly.net/mcp. That page has the exact URLs and steps for ChatGPT, Claude, Cursor and Grok. Everyday campaign work uses `?profile=core` on the connect URL (and, for some clients, a `platform` parameter). Sign in to Campaignly when asked and approve the access you want to give.

Reading the workspace is always on. Each other permission is opt-in on the consent screen. Edits are capped, and nothing is published to Google or Meta from the MCP tools unless that action is turned on for the workspace.

## What the tools cover

- Campaigns, creatives, SEO and audits
- Connected Google Ads, Search Console and Analytics (read-only overviews)
- Reports, reviews and account settings

See the [setup guide](https://campaignly.net/mcp) for the current tool list and OAuth details.

## Support

Questions or access issues: [support@campaignly.net](mailto:support@campaignly.net)
