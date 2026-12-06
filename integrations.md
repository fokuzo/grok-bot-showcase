# Integrations (type level)

This file lists *kinds* of integrations the household uses. It does not include hostnames, account handles, key paths, or secret values. Where a credential is required, this repo only says that the value lives in private operator config or a profile environment file, never in this tree.

## Connectors and MCP

| Integration | Role in the household | Notes for a Hermes port |
|---|---|---|
| **X (Twitter) MCP** | Read posts, profiles, and news. Used by the chief of staff and the briefing bot; the shopping bot may watch a producer's public account. | Hermes has a bundled social-read skill that needs the operator's own API credentials, stored only in a private environment file. Grok Bot's connector does not require pasting those keys into a bot prompt. |
| **GitHub** | The in-app GitHub connector was not used. Git access for deploy and PRs goes through the VPS: a deploy key for the private vault repo, and a root-owned helper that is the only path allowed to write. Bots never hold a write credential. | The host `gh` CLI, or a GitHub App plugin, with credentials only in private host config. |
| **Private overlay network** | Reaches a private VPS from the shared bot machine. | If Hermes already runs *on* the VPS, this hop is unnecessary. |
| **Obsidian** | Formatting help for the Markdown vault. The vault itself is an ordinary git folder on the VPS. | Bundled note-taking skill; optional dashboard plugin. |
| **Mail / calendar** | No mail connector was wired into these bots. | A community mail plugin or a webhook, if you need it. |

## Built-in Grok Bot capabilities in use

- **Web search and fetch** — every bot.
- **Product search** — shopping bot. Hermes has no 1:1 equivalent; fall back to search, a browser, or a hotel/flight plugin.
- **Flight search / site playbooks** — trip planner and shopping bot (open-ended cheap-flight watches).
- **Headful browser** on the shared bot machine — booking widgets and shop pages that need JavaScript. Prefer logged-out public pages. Hermes: a browser plugin or computer use.
- **Image generation** — occasional, for the chief of staff.
- **Bot-to-bot messages** — hand-offs and coordination. Hermes: `message_agent` in Bot Mode (headless setups need extra session tagging, or Hermes Desktop in front of a remote gateway).
- **Routines** — cron with an exact or flexible window, plus webhook-triggered jobs. Hermes: cron and webhook routes.
- **Per-bot memory and shared owner facts** — Hermes: `MEMORY.md` and `USER.md` per profile (or a shared memory provider such as Honcho).
- **Credential vault / cards** — these bots are forbidden from buying. Hermes has its own credential vault if you later need it.

## Private VPS access (pattern)

- Network: a private overlay to a VPS. **Hostnames are omitted here.**
- Identity: a dedicated, non-root service user with a key that lives only on the operator's machine, not in this repo.
- Permissions: read-mostly access on app data; write access only to the knowledge vault path; narrow sudo for a task runner (`start|status|list`) and a deploy helper (`merge <N>` / `deploy <sha>`).
- The deploy helper is the only path that uses a write credential, and that credential stays with root.

After a move to Hermes, the agent already runs on the VPS, so inbound SSH from a bot box goes away. The new risk is that the agent may see the whole host. Recreate the same least-privilege split with one Linux user per profile, or at least a non-root gateway user. See `hermes-plan.md`.

## Notification channels

- Default delivery today: the owner's chat with that bot in the Grok Bot app (desktop and iOS).
- A host-side messenger already forwards some tracker events (credentials only in private host config).
- A lightweight push service was used in a short test of a webhook alarm. Hermes can do the same.

## Browser sessions

Bots mostly work **logged out** on public shop, maps, and booking pages. Connected social accounts go through MCP, not through a browser cookie jar. Logged-in Hermes sessions would need to be created separately. This snapshot does not list cookies, profile IDs, or account handles.

## Who uses what

| Bot | Social read | Web | Browser | Product / flight search | VPS | Vault write | Bot-to-bot |
|---|---|---|---|---|---|---|---|
| Bossu | yes | yes | yes | rarely | yes | any folder, only to amend | heavy |
| Tripster | — | yes | yes | flights / stays | vault | own folder | with Dealie |
| Dealie | sometimes | yes | yes | yes | vault | own folder | with Tripster |
| Opsie | — | little | — | — | primary | own folder + vault hygiene | with Stocky and dr eggbot |
| Stocky | — | yes | — | — | read + task runner | own folder | with Opsie |
| Paperboy | yes | yes | — | — | vault | own folder | — |
| Teachy | sometimes | yes | — | — | vault | own folder | — |
| dr eggbot | — | yes | — | — | read | own folder | with everyone |
