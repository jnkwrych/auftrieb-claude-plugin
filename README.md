# Auftrieb for Claude Code

Auftrieb Cloud hosts the internal apps that employees build with Claude Code, on the company's
own server in Germany. Apps are internal by default and open only after sign-in with the company
account (Microsoft Entra ID or Google Workspace). This plugin connects Claude Code to your company's
installation and publishes the app in your current folder, first as a Test version and as Live when
you confirm. You need an account on an Auftrieb Cloud installation; learn more at
[auftrieb.cloud](https://auftrieb.cloud).

## Install

```sh
claude plugin marketplace add jnkwrych/auftrieb-claude-plugin
claude plugin install auftrieb@auftrieb
```

Then start Claude Code, type `/plugin configure auftrieb@auftrieb` and paste your connector address,
as shown in the Auftrieb panel under Connect AI tools, for example `https://panel.example.com/mcp/your-company`.
(Or pass it at install: `claude plugin install auftrieb@auftrieb --config connector_address=<address>`.)
Then type `/reload-plugins`, `/mcp`, pick `plugin:auftrieb:auftrieb` and sign in with your company account in the browser.

## Use

Ask Claude Code to publish the App in your folder, or ask "Which Apps do I have on Auftrieb?".
The skill `publish-app` walks through it: local check, Test, and Live only on your request.

## What it sends where

The plugin talks to one address: the connector address you enter, which is your company's own
Auftrieb installation. It sends nothing to Weyrich Technologies GmbH or anyone else. Everything Claude Code
does there runs as you, with your permissions, and is written to your company's audit log.

## Licence

MIT, see `LICENSE`.
