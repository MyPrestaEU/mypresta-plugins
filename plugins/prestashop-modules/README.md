# PrestaShop Modules by MyPresta: plugin for Claude Code and Codex

This plugin is made by MyPresta and is not an official PrestaShop product. It connects Claude to the module catalog on mypresta.eu: you can search modules, read their documentation, place orders, and get download links.

One MCP server at `https://mypresta.eu/mcp` and one skill, wrapped in manifests for each client.

## What the tools can do

Read this list before you connect the plugin. Each tool is described in plain words.

| Tool | What it does | Changes something? |
|------|--------------|--------------------|
| `search_modules` | Searches the catalog by a phrase or problem | No |
| `get_module_details` | Shows features, requirements and changelog of a module | No |
| `get_module_docs` | Shows the documentation of a module | No |
| `create_checkout` | Creates an order for paid modules, only after you confirm the module names and the amount | Creates an order (can lead to payment) |
| `check_order_status` | Shows the status of your order | No |
| `get_download_page` | Returns a link to the download page for your order or a free module | No |
| `list_purchased_modules` | Lists modules you have bought (needs a paired account) | No |
| `start_device_login` | Starts pairing your account in the browser | Starts a login request |
| `poll_device_login` | Checks whether pairing was approved | No |
| `renew_access` | Renews the access token used for account tools | Changes the stored access |

### Summary by action type

- **Send:** none. No tool sends messages or emails.
- **Publish:** none. No tool publishes content on your behalf.
- **Delete:** none. No tool deletes data, orders or modules.
- **Pay:** `create_checkout` creates an order that can lead to payment. It runs only after you confirm the module names and the amount.
- **Change access:** `start_device_login`, `poll_device_login` and `renew_access` handle the browser pairing of your account and the access token stored by the plugin. Nothing else changes account access.

Paid module files are never downloaded by the tools. You download them yourself in the browser after accepting the license. Claude does not accept licenses for you.

## Structure

| File | For | Status |
|------|-----|--------|
| `.claude-plugin/plugin.json` | Claude Code | matches the documentation |
| `.mcp.json` | Claude Code | matches the documentation (`${user_config.api_key}` in the header) |
| `plugin.json` + `mcp.json` (root) | Codex (recommended format) | matches the documentation |
| `skills/prestashop-modules/SKILL.md` | all clients | shared skill |

Marketplace files at the repository root:
- `.claude-plugin/marketplace.json` (Claude Code)
- `.agents/plugins/marketplace.json` (Codex)

## Local install for testing

**Claude Code** (in a terminal, from the repository root):

```powershell
claude plugin validate .
claude plugin marketplace add .
claude plugin install prestashop-modules-from-mypresta@mypresta
```

**Codex:** `codex plugin marketplace add .`, then install from the plugin directory in the desktop app.

## API key (optional)

Public tools (search, details, documentation) work without a key. Account tools require an API key. Claude Code asks for it when you enable the plugin (`api_key` in `userConfig`, stored as sensitive). You get the key by pairing in the browser (`start_device_login`). You never type a password into the chat.

- Codex: auth setup is not verified yet, so it is not documented here.
