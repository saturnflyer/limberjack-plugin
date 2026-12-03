# Limberjack

Connect Claude or ChatGPT to your gym's [Limberjack](https://getlimberjack.com) account.

Limberjack is workout programming software for gym owners and coaches. With this plugin your assistant can read your gym's workouts, cycles, plans and calendar, price the intensity and time of any workout, check muscle fatigue and balance across a week, and draft workouts for your approval. Drafts wait in Limberjack until you approve them.

You need a Limberjack account with an active subscription and the admin or programmer role at the gym you connect.

## What is in here

| Path | For |
| --- | --- |
| `.claude-plugin/plugin.json`, `.mcp.json` | The Claude plugin |
| `.claude-plugin/marketplace.json` | Installing it in Claude Code from this repository |
| `plugin.json`, `mcp.json` | The ChatGPT plugin |
| `skills/get-started/SKILL.md` | Shared instructions for both assistants |
| `assets/logo.png` | The icon |

The plugin holds no code and no secrets. It points the assistant at Limberjack's server, `https://getlimberjack.com/mcp`, and you sign in to Limberjack in your browser to approve the connection.

## Install in Claude Code

```
claude plugin marketplace add saturnflyer/limberjack-plugin
claude plugin install limberjack@limberjack
```

Then run `/mcp`, choose `limberjack` and sign in.

## Install in Claude or ChatGPT

Find Limberjack in the app's directory and choose Connect. The full steps are in [Connect Claude or ChatGPT](https://getlimberjack.com/guides/connect-claude-or-chatgpt).

## Build the ChatGPT upload

```
script/package-chatgpt
```

This writes `dist/limberjack-chatgpt.zip` with only the files ChatGPT reads.

## Disconnect

Open your gym's page in Limberjack and choose Connected apps.

## Support and privacy

- Support: https://getlimberjack.com/support
- Privacy: https://getlimberjack.com/privacy
- Terms: https://getlimberjack.com/terms
