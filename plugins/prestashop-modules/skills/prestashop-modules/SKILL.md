---
name: prestashop-modules
description: Search the PrestaShop module catalog on mypresta.eu, read module documentation, buy modules, and point to the download page. Use when the user asks about a PrestaShop module, looks for a module that solves a problem, wants module documentation, or wants to buy or download a module.
---

# MyPresta Modules

The `prestashop-modules` MCP tools provide the mypresta.eu module catalog. Use them, but follow a few strict rules.

## Core rules

1. **Never download a ZIP file or try to fetch one.** MCP does not deliver files. A person downloads paid modules in the browser after logging in and accepting the EULA.
2. **Never accept the EULA on the user's behalf.** If `eula_accepted` is `false`, give the user the `download_page_url` and ask them to open it in a browser, log in, and accept the license terms.
3. **Purchase only after explicit confirmation.** Before `create_checkout`, state the module names and the gross amount, and ask for consent. Do not call the tool without consent.
4. **Passwords and keys never go into the chat.** Account pairing goes through `start_device_login` and a browser page. Never ask the user for a password.
5. **Free modules** have a direct ZIP link that opens in the browser. No EULA and no order.

## Typical flow

1. Search: call `search_modules` with a phrase describing the user's problem. Filter by `ps_version` and `php_version` if the user gave them.
2. For a chosen module: call `get_module_details` (features, requirements, changelog) and `get_module_docs` (instructions).
3. Buying a paid module: after confirmation, call `create_checkout`, then `check_order_status` until the status is `paid`.
4. Downloading: call `get_download_page` (paid modules require `order_id`) and give the link to the user.
5. Listing owned modules: call `list_purchased_modules`, only when the user is paired.

## When a tool returns an error

`isError` responses tell you the next step. Explain them to the user in plain language and suggest the right action, for example buying the module or accepting the EULA in the browser.
