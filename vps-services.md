# Host-side services (generic)

A snapshot of the *kinds* of services that share the VPS with this agent household. Provider names, public hostnames, personal app URLs, SSH usernames, and private commit hashes are omitted.

Inspection date: 30 November 2026, read-only.

## Machine (capacity matters)

- Ubuntu 22.04 LTS in an LXC container.
- **4 GB RAM, no swap.** At the time of inspection roughly 3 GB was in use, leaving about 1 GB free.
- Modest disk (tens of GB, around half used).
- A private overlay network is used to reach the host. External SSH is open; a few HTTP ports serve unrelated personal apps that are **out of scope** for this snapshot and are not listed.

The RAM ceiling is the main constraint if you run Hermes Agent here with several profiles. Hermes's optional Borg memory service alone was observed in the 1.5 GB range. Eight model-backed profiles will not fit comfortably next to it. Options: disable or cap Borg, or move the agent host to a machine with more memory (for example 12 GB).

## Hermes Agent (already present)

| Item | State at snapshot |
|---|---|
| Install | System-wide checkout of [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent), **v0.23.0** (five stable patches behind **v0.23.5**) |
| Dashboard | `hermes serve` on localhost, running as **root** — this should be changed before the household moves here |
| Borg memory service | Active, and the largest single RAM consumer on the host |
| Agent home under root | Not readable by the least-privilege service user; profiles, crons, and environment files were not inspected |

The ops bot's current written job still says Hermes is slated for removal. If the household moves onto Hermes, that line in the ops profile must be rewritten (with the owner's approval) so the bot *guards* the gateway instead of ignoring it.

## Portfolio and paper-trading tracker

A private application on the host (service user separate from the bots) exposes:

- A local runtime API and background workers.
- systemd timers for paper-trading ticks, daily reports, market snapshots, backups, and health checks. Most timers do **not** call an LLM.
- Optional alert forwarders to a messenger.
- Data directories readable by the bot service user via access-control lists; some databases are not.

Code changes follow a tight path: a specialist bot starts a sandboxed task runner, CI runs on GitHub Actions, the owner approves in the ops bot's chat, and a root-owned deploy helper merges only from allowed branches and restarts services. The helper has no default action if invoked without a subcommand.

Experiment policy is operator-owned and is not documented here (no positions, no amounts, no broker details).

## Sandboxed coding task runner

A root-owned CLI starts a job under a dedicated unprivileged account: clone, apply a change with a coding agent, open a draft PR, and leave a status file (including a CI tests field). The trading bot may start and poll jobs through narrow sudo; it may not merge. The ops bot may merge only after the owner's stamp.

## Knowledge vault

- A git repository of Markdown notes, one folder per bot, plus a short house-style file and an index.
- An hourly cron, running as the service user, commits and pushes **only when something changed**, using a deploy key that is not in this repo.
- Bots write distillates into their own folders and do not run `git commit` or `git push` themselves.

## Other applications on the host

The same VPS also runs several unrelated personal web apps, a local database, and backups. They are out of scope for this showcase and are not inventoried here.

## Intentionally not inspected / not published

- Hermes configuration, profile secrets, and environment files under the root home.
- Contents of the task-runner account and its config directory.
- Any personal application vhost or public domain.
