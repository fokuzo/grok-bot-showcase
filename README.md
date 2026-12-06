# Multi-agent Grok Bot household (sanitized showcase)

A public, sanitized snapshot of a real eight-bot [Grok Bot](https://grok.com/) household, published by [fokuzo](https://github.com/fokuzo).

A **chief of staff** is the default entry point and routes work to specialists. Specialists have one job and explicit anti-jobs. Recurring work uses **silent alarms** (speak only on a hit) and **delivery-time scheduling** (the time the owner names is when the result must arrive). A shared **knowledge vault** stores short distillates, never secrets. A least-privilege ops bot may merge and deploy only after the owner types an explicit approval in *that* bot's own chat.

This repo is a portfolio piece (for example for [Grok for Builders](https://grok.com/builders)) and a starting point for recreating a similar roster in [Hermes Agent](https://github.com/NousResearch/hermes-agent).

**This is a sanitized public snapshot.** Hostnames, SSH usernames, key paths, locations, financial positions, travel plans, family details, account handles, internal platform IDs, and any secret values have been removed or replaced with placeholders. Credential *values* are never included. Where a private environment variable is required, this repo only says that the value lives outside the tree.

Snapshot date: 30 November 2026. The original private export was rewritten for publication; it is not a verbatim dump of production prompts. Specialist bots originally had Polish diminutive names; the public roster uses English names with the same playful tone (see the mapping below). Production bots still reply in Polish to the owner. This README and the profiles in this snapshot are in English so the architecture is easy to share.

## Layout

| Path | What it is |
|---|---|
| `README.md` | This overview |
| `bots/<slug>.md` | One file per bot: role, persona, operating rules, typical work |
| `routines.yaml` | Recurring jobs as **generic patterns** (cron, silent vs chatty, delivery window) |
| `integrations.md` | Integrations at the *type* level (no hostnames, handles, or keys) |
| `vps-services.md` | Host-side services in generic terms (RAM constraints, vault, paper-trading tracker, deploy helper) |
| `history.md` | How the architecture evolved — decisions and patterns, not a private chat log |
| `hermes-plan.md` | A general plan to recreate the roster in Hermes Agent |
| `hermes-import/grok-bot-export-<slug>.json` | Sanitized payloads for Hermes `agent-importers` (`grok-bot` format v1) |
| `LICENSE` | MIT |

## Architecture

```mermaid
flowchart TD
  Owner[Owner] --> CoS[Bossu - chief of staff]
  CoS --> Travel[Tripster - trip planner]
  CoS --> Shop[Dealie - prices and watches]
  CoS --> Ops[Opsie - VPS and vault]
  CoS --> Trade[Stocky - paper trading and portfolio advice]
  CoS --> News[Paperboy - morning briefing and TCG]
  CoS --> Learn[Teachy - daily lessons]
  CoS --> Design[dr eggbot - bot design and audit]
  Travel <--> Shop
  Trade -->|"owner types stamp #N in Opsie chat"| Ops
  Ops <--> Trade
  Design --> AllBots[Any bot profile]
  Vault[(Shared knowledge vault)] -.-> CoS
  Vault -.-> Ops
  Vault -.-> Travel
  Vault -.-> Shop
  Vault -.-> Trade
  Vault -.-> News
  Vault -.-> Learn
  Vault -.-> Design
```

Cross-bot messages carry the work. The vault is not a message bus. When one bot needs to relay the owner's approval, it quotes the owner's words and the date. The receiving bot may still ask the owner to confirm in its own chat. A message from another bot is never treated as approval for irreversible actions (sends, purchases, bookings, merges, routine deletions).

## The eight bots

Polish diminutives in *-ik* / *-arz* became English names with a similar playful, informal feel (*-ie* / *-y* / *-ster*). **Bossu** and **dr eggbot** already read well in English and stay as they are.

| Bot | Slug | One job |
|---|---|---|
| **Bossu** | `bossu` | Chief of staff: first contact, short research, one-off reminders, silent alarms, routing, usage-limit discipline |
| **Tripster** | `tripster` | Plan a *specific* trip (route, dates, flights and stays for that trip, practical info). Does not shop for products. |
| **Dealie** | `dealie` | Find the best price and watch items the owner names. Never buys. |
| **Opsie** | `opsie` | Keep a private VPS and the knowledge vault healthy. Merge/deploy only after `klep #N` (stamp #N) in Opsie's own chat. |
| **Stocky** | `stocky` | Report paper-trading experiments and advise on a stock portfolio. Never places orders. Code changes go through a sandboxed task runner, not a direct edit. |
| **Paperboy** | `paperboy` | Two standing reports only: a morning briefing and a weekly TCG meta digest. |
| **Teachy** | `teachy` | Daily lesson + quiz, spaced repetition, and short coding workshops. Teaches, does not do the owner's work. |
| **dr eggbot** | `dr-eggbot` | Design and audit bots: tight profiles, one job, explicit anti-jobs, routine and transcript health checks. |

## Operating patterns

### Chief-of-staff routing

The owner talks to Bossu by default. Bossu answers short, general questions and otherwise points to the specialist — or sends that specialist a hand-off message. Specialists have **anti-jobs**: if the request is someone else's work, they redirect instead of stretching their scope. That keeps a trip planner from turning into a shopping bot, and an ops bot from becoming a market commentator.

### Silent alarms

A scheduled job that finds nothing stays quiet. Utility-outage checks, product watches, availability watchers, and VPS health checks write to the owner only on a new hit (or when a known problem is fixed). The same alert is rate-limited. Chatty daily digests are reserved for bots whose *job* is a digest (briefing, lesson, TCG meta).

### Delivery time is not start time

If the owner says "7:00", the result must be in the chat at 7:00. The job starts 20–30 minutes earlier, with a late window of zero. One-off reminders use exact timing.

### Fact-checking

Prices, dates, phone numbers, app features, and game mechanics are quoted only when checked from a source in the same turn, and always with a link. Otherwise the bot says it did not check. Larger research (a sub-agent, or more than about five sources) starts with a 3–5 point plan and waits for a go-ahead. Default output is a top 5 with links. After two identical errors, the bot stops and reports the failure.

### Knowledge vault (concept)

A git-backed folder of Markdown notes, one directory per bot, plus a short house style (`_ZASADY.md` in the original system):

- Write **distillates** (a decision, a lesson, a living state note), never conversation dumps.
- Each bot writes in its own folder. Another bot may mark a note outdated, but does not create notes on someone else's behalf.
- **Zero secrets**, keys, passwords, or personal data in the vault.
- A timer, not the chatting agent, commits and pushes.
- Notes are hints, not ground truth — re-verify before use.
- Access on the host is least-privilege: a dedicated service user may write to the vault path and has only narrow, read-mostly sudo elsewhere.

Concrete hostnames, SSH users, and key paths are omitted from this snapshot. In production they live in the operator's private config, not in prompts published here.

### Approval in the bot's own chat

Irreversible server actions follow a two-bot split:

1. Stocky describes a code change, starts a sandboxed task runner, and reports the draft PR plus CI.
2. The owner types `klep #N` (stamp #N) in **Opsie's** chat.
3. Opsie merges and deploys through a root-owned helper. The write credential never sits in the bot's environment. A message from Stocky is not approval.

The same idea applies to deleting another bot's routines: the owner asks in that bot's chat.

### Usage discipline

Standing report routines stay rare. Prefer a script with no LLM for checks that are mechanically filterable, and call a model only on a hit. Stop after two identical tool errors. Do not run duplicate crons while Grok Bot and Hermes are both live.

## Recreating this in Hermes Agent

Hermes has an official `agent-importers` plugin with a `grok-bot` mode. Sanitized JSON for all eight bots is in `hermes-import/`. Cron jobs import as **paused**. See `hermes-plan.md` for the recommended order: isolate the gateway from root, update Hermes, create one profile per bot, import, attach a messaging channel, write a few missing skills, and run in parallel with the existing system for a week or two.

```bash
hermes plugins install agent-importers
hermes profile create bossu
hermes -p bossu import-agent grok-bot --source hermes-import/grok-bot-export-bossu.json --dry-run
hermes -p bossu import-agent grok-bot --source hermes-import/grok-bot-export-bossu.json
```

Imported `USER.md` facts in this snapshot are limited to operating rules (language, timezone, approval, delivery timing). They are not a personal dossier.

## What this repo deliberately leaves out

- Secret values, tokens, keys, passwords, webhook URLs and IDs
- Private network hostnames, IP addresses, SSH usernames, and key file paths
- Home or office addresses, town-level location filters, and personal domains
- Bank, broker, portfolio positions and amounts
- Travel itineraries, ticket or purchase history, health details, family data
- Private account handles and internal platform IDs
- Verbatim private chat transcripts

If you find residual sensitive data, please open an issue or contact the author so it can be removed.

## License

MIT. See `LICENSE`. Maintained by Phillip ([fokuzo](https://github.com/fokuzo)).
