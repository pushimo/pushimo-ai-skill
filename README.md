# Pushimo for Claude

Get a push notification on your phone when Claude finishes a task, fails, or needs your OK.

This repository holds the **Pushimo skill**. It teaches Claude the `/pushimo` command and works together with the
**Pushimo connector** (`https://api.pushimo.com/mcp`), which does the sending. No API key: you sign in to Pushimo once.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pushimo-claude-demo-dark.svg">
  <img alt="Claude Code finishes a pushimo: task and Pushimo sends a push to your phone" src="assets/pushimo-claude-demo-light.svg" width="100%">
</picture>
</p>

## 1. Add the connector (required)

Open [claude.ai/customize/connectors](https://claude.ai/customize/connectors), click **Add custom connector**,
name it **Pushimo**, paste `https://api.pushimo.com/mcp`, click **Add**, then **Connect** and **Allow**.

Claude Code: `claude mcp add --transport http pushimo https://api.pushimo.com/mcp`, then `/mcp` › Authenticate.

## 2. Add the skill (for the /pushimo command)

**Claude Code:**

```
/plugin marketplace add pushimo/pushimo-claude
/plugin install pushimo@pushimo
```

**Claude app:** download `pushimo-skill.zip` from the [latest release](../../releases) (or from pushimo.com/ai-tools)
and upload it in **Customize › Skills**.

## 3. Commands

| Command | What it does |
|---|---|
| `/pushimo fix the failing tests` | Claude does the task, then sends one push with the result. High priority if it fails or needs your OK |
| `/pushimo Pixel 8 deploy the site` | Start with a phone name: only that phone rings, this time only |
| `/pushimo devices` | Lists all your phones and shows which ones get pushes |
| `/pushimo devices Pixel 8` | From now on, only Pixel 8 gets pushes (several: `devices Pixel 8, iPhone`) |
| `/pushimo all devices` | Every phone gets pushes again |
| `/pushimo 2m` | Only tasks of 2 minutes or more send a push. Also `30s`, `5m`, `1h` |
| `/pushimo every task` | A push after every task, however short |
| `/pushimo usage` | Pushes used this month, your limit and the reset date |
| `/pushimo test` | Sends a test push to check your phone |
| `/pushimo` | Shows your current settings and this list |
| "Notify me when the deploy is done" | Plain words work too, in any language |

Settings are saved in your Pushimo account, so they follow you to every app and computer.

**No skill installed?** Claude apps treat a message starting with `/` as a command, so start with `pushimo:` instead:
`pushimo: fix the failing tests`, `pushimo: devices`, `pushimo: 2m`. Everything else works the same.

### Good to know

- Pushes are short: the outcome in the title ("Done: tests pass", "Failed: build error"), one or two sentences below.
- Failures and questions arrive as **high priority**, so they stand out on your phone.
- Each push counts toward your monthly Pushimo quota like any other push.

## Privacy

The connector can send pushes and read your phone names and usage. It cannot read your notifications, keys or billing.
Disconnect any app in your Pushimo dashboard under **AI assistants**.

Free on every Pushimo plan. More at [pushimo.com/ai-tools](https://pushimo.com/ai-tools/).
