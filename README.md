# prestashop-modules-from-mypresta

A MyPresta plugin catalog for AI clients. Currently one plugin: **prestashop-modules-from-mypresta**, the PrestaShop module catalog from mypresta.eu.

## Plugins

| Plugin | Description | Clients |
|---|---|---|
| [prestashop-modules-from-mypresta](plugins/prestashop-modules/README.md) | Module search, documentation, orders with browser payment, downloads after EULA acceptance | Claude Code, Codex |

## Install in Claude Code

```powershell
claude plugin marketplace add MyPrestaEU/mypresta-plugins
claude plugin install prestashop-modules-from-mypresta@mypresta
```

Account tools require an API key. See the [plugin README](plugins/prestashop-modules/README.md).

## Rules

- The ZIP file of a paid module never passes through MCP. The download happens in the browser after logging in and accepting the EULA.
- An order requires the user's explicit consent to the purchase and the amount.
- API keys are private. Do not paste them into the repository.
