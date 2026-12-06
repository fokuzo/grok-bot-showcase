# Recreating the roster in Hermes Agent

A general migration plan. It does not include private hostnames, SSH users, region codes, or personal schedules.

Sources checked at snapshot time (30 November 2026): local Hermes docs for v0.23.0, [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) on `main`, and [agent-importers](https://github.com/NousResearch/hermes-official-plugins/tree/main/agent-importers).

Not checked: the live Hermes home under root (the least-privilege user cannot read it), measured RAM for eight concurrent profiles, or the fine print of consumer subscriptions when an unattended agent uses them.

## 1. Hermes already has a Grok Bot importer

The official **`agent-importers`** plugin (Nous Research, v1.2.1, Hermes >= 0.21.6) has a `grok-bot` mode. Docs: [Import from Other Agents](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/import-from-other-agents.md). Code: [grok_bot.py](https://github.com/NousResearch/hermes-official-plugins/blob/main/agent-importers/grok_bot.py).

| Grok Bot | Hermes |
|---|---|
| Bot instructions | Profile `SOUL.md` |
| Bot memory / owner facts | `memories/MEMORY.md` / `memories/USER.md` |
| Scheduled routine | Cron job `<Bot>: <routine>`, same cron and timezone, **created paused** |
| Event routine (webhook and similar) | A note under `grok-bot-import/` for manual recreation |
| Skills | `skills/grok-bot-imports/<name>/` |
| MCP apps | `mcp_servers` in `config.yaml` |

This repo ships sanitized JSON at `hermes-import/grok-bot-export-<slug>.json`, format `grok-bot-export` v1. Routine prompts are marked as reconstructions, not verbatim production text. Owner facts are limited to operating rules.

```bash
hermes plugins install agent-importers
hermes profile create bossu   # repeat for the eight slugs
hermes -p bossu import-agent grok-bot --source hermes-import/grok-bot-export-bossu.json --dry-run
hermes -p bossu import-agent grok-bot --source hermes-import/grok-bot-export-bossu.json
```

Slugs: `bossu tripster dealie opsie stocky paperboy teachy dr-eggbot`.

## 2. Target architecture

- **One bot = one Hermes profile** ([Profiles](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/profiles.md)). Each profile has its own `SOUL.md`, memory, skills, crons, environment file, and model.
- **Bot Mode** ([Bot Mode](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/bot-mode.md)): a roster with chats, crons tagged `[bot:<name>]`, groups, and bot-to-bot `message_agent`. On a headless server, `message_agent` does not appear until a session is tagged as a Bot Chat (see the upstream "What actually makes a chat a Bot Chat" section), or until **Hermes Desktop** is connected to the remote gateway.
- **Channel to the owner:** Telegram is the closest match ([telegram](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/messaging/telegram.md), [multi-profile gateways](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/multi-profile-gateways.md)):
  - (a) one Telegram bot per profile — credentials only in that profile's private environment file, restricted to the owner;
  - (b) one multiplexed gateway with profile routes.
  Option (a) preserves "one chat per specialist". Crons deliver through the messenger.
- **Shared knowledge:** keep the vault as a local directory on the same host (no SSH hop). Add the bundled Obsidian skill and a small `vault-note` skill that encodes the house style.
- **Shared memory of the owner:** Grok Bot shares owner facts across bots; Hermes has a `USER.md` per profile. Either import the same short `user_facts` block into each profile (already in the JSON) or use [Honcho](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/honcho.md). Hosting cost for Honcho was not checked.

## 3. Mapping routine *patterns* to Hermes

| Pattern (owner) | Hermes mechanism | Notes |
|---|---|---|
| Morning briefing (Paperboy) | Cron plus messenger delivery, catch-up window so a late run is not sent mid-morning | Chatty by design |
| Weekly hobby digest (Paperboy) | Weekly cron | — |
| Daily lesson + evening workshop (Teachy) | Crons; attach a checklist skill ([skill-backed cron](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/cron.md)) | — |
| VPS health (Opsie) | **Script-only cron `--no-agent`** ([guide](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/guides/cron-script-only.md)): empty stdout means silence | Plus a cheap dead-man cron |
| Weekly vault hygiene (Opsie) | Cron with an LLM | Speak only on problems |
| Experiment milestones (Stocky) | One-shot or dated crons | Keep the list short; drop retired experiments |
| Task-runner completion (Stocky) | **Webhook route** that triggers a cron job ([webhooks](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/messaging/webhooks.md)) | Better than polling every 25 minutes. Any signing secret lives only in a private environment file. |
| Utility-outage silent alarm (Bossu) | Script-only prefilter, model only on a hit | Filter terms live in private config, not in this repo |
| One-shot reminders, weekly household nags | One-shot or weekly crons | — |
| JS booking-widget watcher (Tripster) | Cron plus a [browser](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/features/browser.md) tool | — |
| Product watch (Dealie) | Weekly cron, speak only on change | — |
| Queue / webhook alarm (Bossu) | Webhook route | Recreate only if the use case returns |
| Transcript / routine healthcheck (dr eggbot) | Cron; Hermes can search other profiles' sessions | Easier than in Grok Bot |

## 4. Gaps (Hermes will not give you these out of the box)

1. **Product search and product cards.** No 1:1 equivalent. Use web search, a browser, or community hotel/flight plugins. Datacenter IPs are often blocked by shop sites.
2. **First-class flight search.** Browser or a travel plugin; weaker than Grok Bot's tools.
3. **X.** Grok Bot's MCP does not require the operator to supply API keys. Hermes' bundled skill does, and paid API tiers may be required (pricing not checked).
4. **Mail / calendar.** A community plugin or a Graph webhook.
5. **Headless bot-to-bot, Pages, video, voice, iOS app.** A messenger replaces the mobile chat. Images can go through an image-generation plugin.
6. **Approvals and isolation.** Grok Bot has Auto-review and approval cards. Hermes has [dangerous-command approval](https://github.com/NousResearch/hermes-agent/blob/main/website/docs/user-guide/security.md), command allowlists, and memory write approval. **A default Hermes install on this host was running as root.** Recreate least privilege before importing bots (step 2 below).
7. **"Approval only from the owner, in this bot's chat."** Encode it in `SOUL.md`, restrict the messenger to the owner, and keep bot-originated commands like "stamp #N" from being honored automatically.
8. **RAM.** A 4 GB host with no swap, about 1 GB free, and ~1.5 GB already used by Borg, will not comfortably run eight model-backed profiles. Disable or cap Borg, or move to a larger host.
9. **Chat history does not import.** This repo's `history.md` is a pattern summary only.

## 5. Models

- A coding-agent runtime that can ride an existing consumer subscription (without putting a raw API key in a prompt) is a reasonable default for most of the roster, if the CLI is already on the host. Check the current provider terms before leaving an unattended agent on a personal work quota.
- Hint: put digest and lesson bots on a cheaper model; ops and trading on a stronger one; give the chief of staff solid web search.

## 6. Recommended order

1. **Decide the host.** On a 4 GB machine, first cap or disable `borg-service`, or install Hermes on a larger box. Back up the Hermes home as root before any change.
2. **Isolate.** Run the Hermes gateway as a non-root user with the same narrow sudo the current service user has (task runner, deploy helper), read-mostly access on trading data, and write access only to the vault path.
3. **`hermes update`** to the current stable. Confirm the dashboard and any existing crons come back.
4. **Enable the chosen model runtime** and sign the CLI in on the account that runs the gateway.
5. **Create eight profiles**, with the owner's timezone in each `config.yaml`.
6. **Import** with `agent-importers` (crons arrive paused).
7. **Messaging:** one messenger bot per profile, credentials only in that profile's private environment file, restricted to the owner. Point crons at that channel.
8. **Skills to write** (the patterns are in the bot files):
   - `vault-note` (house style),
   - `research-rules` (plan, top 5, "I did not check", stop after two errors),
   - `task-runner-flow` (Stocky),
   - `stamp-merge` (Opsie: PR file list, CI, deploy helper),
   - `lesson-checklist` (Teachy),
   - `briefing-sources` (Paperboy: weather warnings, FX, primary-source rule). Region filters belong in private config.
9. **No-LLM scripts** for the ops watchdog and the utility-outage watcher. Webhook route for the task runner (signing secret only in a private environment file).
10. **Bot-to-bot:** Hermes Desktop in front of the gateway, or manual Bot Chat tags. Test a hand-off from Bossu to Tripster.
11. **Browser plugin** for the trip planner and the shopping bot.
12. **Run both systems for one or two weeks.** Resume a Hermes cron only after the Grok Bot counterpart is off. Start with Paperboy and Teachy, which need no logins.
13. **Rewrite the ops bot's anti-job** so it *monitors* the Hermes gateway (RAM, process health) instead of ignoring it. That is a profile change for another bot, so it needs the owner's approval.

## 7. Plugins worth considering

Checked against a local plugin catalog (~1000 entries) at snapshot time. Community plugins were not audited; read the code before installing.

| Plugin | Why | Tier |
|---|---|---|
| `agent-importers` | Import from Grok Bot | official |
| `honcho` | Shared owner model across profiles | catalog (Plastic Labs) |
| `obsidian-memory` | Edit the vault from the dashboard | community |
| `microsoft365` | Mail and calendar, if you need them | community, pre-release |
| `github_app` | PRs and issues with write approval | community |
| `pricewin` | Hotel and flight prices | community |
| `telegram-notify` | Turn-progress notifications | community |
| `ntfy-approval` | Approvals over a lightweight push channel | community |
| Bundled | browser, image generation, delegation, memory, messenger platforms, social-read and Obsidian skills | core |
