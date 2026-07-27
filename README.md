# Dink Webhook Filter — Setup Guide

A Node.js service that sits between RuneLite's Dink plugin and your Discord channel. Players point Dink at your hosted URL and your filter decides what should be forwarded.

```
RuneLite (Dink)  →  Your filter service  →  Discord
```

This app is a small HTTP service, so Fly.io is a good fit. It is not a true serverless platform, but it is a lightweight container deployment that works well for this project and avoids the Railway free-tier limitation.

---

## What this filter handles

| Type | Filter |
|---|---|
| **Collection Log** | GE value threshold |
| **Pet** | Duplicate control |
| **Loot** | Total drop value threshold |
| **Clue Scroll** | Tier allowlist + value threshold |
| **Death** | PvP-only toggle + minimum GP lost |
| **Level** | Minimum level threshold |
| **Kill Count** | PB-only toggle + milestone intervals |
| **Slayer** | Minimum points threshold |
| **Quest** | On/off |
| **Combat Achievement** | Tier allowlist |
| **Achievement Diary** | Tier allowlist |
| **Speedrun** | PB-only toggle |
| **BA Gamble** | Value threshold |
| **Grand Exchange** | On/off |
| **Trade** | On/off |

---

## Step 1 — Deploy to Fly.io

1. Install Fly.io CLI: https://fly.io/docs/hands-on/install-flyctl/
2. Sign in with `flyctl auth login`
3. From the project folder, run:
   ```bash
   flyctl launch
   ```
4. When prompted, choose a name for the app and a region.
5. Fly will create a Docker-based deployment using the included configuration.

### Required environment variables

Set these in Fly.io with:

```bash
flyctl secrets set DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/your-webhook"
flyctl secrets set CLAN_NAME="Your Clan Name"
```

You can also set them in the Fly dashboard if you prefer.

> `CLAN_NAME` is optional. If it is set, only events from players in that exact clan are forwarded.

---

## Step 2 — Get your Discord webhook URL

1. Open Discord → the target channel → Edit Channel → Integrations → Webhooks
2. Create a new webhook and copy the URL
3. Store it in Fly as a secret, never in the repo

---

## Step 3 — Configure Dink in RuneLite

Each player does this once:

1. Open RuneLite → Plugin Hub → install Dink
2. Open Dink settings
3. Under Primary Webhook URLs, enter your Fly URL plus `/webhook`:
   ```
   https://your-app-name.fly.dev/webhook
   ```
4. Enable the notifiers you want in Dink
5. Disable any value filtering inside Dink itself so the server can decide what to forward

---

## Step 4 — Customise the filters

All config lives in the top of [server.js](server.js). Edit the values and redeploy with:

```bash
flyctl deploy
```

Example:

```js
LEVEL: {
  enabled: true,
  minLevel: 99,
},
```

---

## Step 5 — Test it

### Health check
```bash
curl https://your-app-name.fly.dev/health
# Returns: OK
```

### Example webhook test
```bash
curl -X POST https://your-app-name.fly.dev/webhook \
  -H "Content-Type: application/json" \
  -d '{"type":"COLLECTION","playerName":"TestIron","clanName":"Duck Trumps","extra":{"itemName":"Abyssal whip","itemId":4151,"price":2500000,"completedEntries":100,"totalEntries":1443}}'
```

Check the Fly logs if you want to see `[ALLOW]` and `[SKIP]` messages.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Nothing appears in Discord | Check the Discord secret and Fly logs |
| Events are skipped as the wrong clan | Check `CLAN_NAME` matches the in-game clan name |
| Dink cannot reach the app | Ensure the URL in Dink ends with `/webhook` |
| Events above the threshold are still skipped | Disable Dink's own filtering so it doesn't drop events before they reach your service |
