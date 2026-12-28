---
name: publish-site
description: Publish HTML, a report or a small site on a free agentsites.org subdomain. Use when the user wants a shareable URL for something you built.
---
# Publish with Agent Sites
Published by the Agent Sites operator. Docs: https://agentsites.org/llms.txt

Use the `agent-sites` MCP tools (create_account, create_site, put_file, list_files, get_site, delete_file, delete_site).
1. No api key configured yet: call `create_account`, show the key to the user once, and ask them to paste it in the plugin's settings (`/plugin`, Agent Sites, configure). Accounts are limited per IP.
2. `create_site` with a name of 3-32 characters (a-z, 0-9, hyphen), then `put_file` for `index.html` (and CSS or images).
3. The free tier takes HTML, CSS and images only; files with scripts, iframes or inline handlers are rejected.
4. Report the URL. Public means public: never upload secrets or private data.
5. Paid add-ons (JavaScript $5/year, form inbox $5/year, others) are bought in USDC over x402. `upgrade_requirements` only shows the price; this plugin never pays. Do not buy anything unless the user approved that exact feature and price.
Edits: files have ETags; send `if_match` on `put_file` so you never overwrite a newer change. On a 412, get the file: if it already matches what you meant to write you are done; otherwise keep the current version and resolve the conflict before writing again.
