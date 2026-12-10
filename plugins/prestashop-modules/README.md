# MyPresta Modules: plugin for Claude Code and Codex

One MCP server at `https://mypresta.eu/mcp` and one skill, wrapped in manifests for each client.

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
claude plugin install prestashop-modules@mypresta
```

**Codex:** `codex plugin marketplace add .`, then install from the plugin directory in the desktop app.

## API key (optional)

Public tools (search, details, documentation) work without a key. Account tools require an API key. Claude Code asks for it when you enable the plugin (`api_key` in `userConfig`, stored as sensitive). You get the key by pairing in the browser (`start_device_login`). You never type a password into the chat.

- Codex: auth setup is not verified yet, so it is not documented here.
