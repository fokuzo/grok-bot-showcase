# How the architecture evolved

This is a **pattern history**, not a transcript and not a diary of private trips, purchases, or finances. Dates refer to late November 2026, when the household was assembled on Grok Bot after an earlier Hermes experiment.

## Design sequence

1. **Start from a goal, then a process.** A loose "research" bot was created too early and removed. The first lasting decision: one chief of staff, and specialists only after the owner accepts a plan.
2. **Split by job, not by topic.** A trip planner and an ops bot came first. When usage spiked (the trip planner burned most of a weekly limit in two days), standing work was split out: a briefing bot, a trading bot, a tutor, and a shopping bot. The chief of staff kept only first contact, short research, one-off reminders, and silent alarms.
3. **A bot designer in the loop.** A dedicated designer/auditor bot writes tight profiles (one job, one voice, explicit anti-jobs, no leftover tools), moves routines between bots, and runs weekly health checks on transcripts and token-heavy schedules. It does not delete another bot's routine unless the owner asks in that bot's chat.
4. **Delivery time is a global rule.** A briefing that started at 7:00 arrived late. The rule became: the time the owner names is the arrival time, so jobs start 20–30 minutes earlier with a zero late window.
5. **A shared vault, with boring hygiene.** A git-backed Markdown vault went onto the VPS, with an hourly commit-and-push timer and a weekly hygiene pass (frontmatter, stale notes, a secret scan). House style: distillates, living state notes, no conversation dumps, no secrets, no calendar spam.
6. **Least privilege on the host.** Bots reach the VPS as a dedicated service user: read-mostly, vault write only, narrow sudo. Failed short hostnames taught a simple ops rule: use the complete private DNS name from config, never a guessed short form. Those names are not published here.
7. **Two-bot change control.** Code changes to the portfolio tracker go through a sandboxed task runner and CI. Merge and deploy happen only when the owner types a stamp (`klep #N`) in the ops bot's own chat. A peer bot cannot authorize a merge. The write credential stays with root.
8. **Scripts for mechanical checks.** VPS health and similar filters are candidates for a no-LLM cron that wakes a model only on a hit, plus a dead-man timer so silence is not confused with a dead watcher.
9. **Run in parallel before cutting over.** The same lesson applies to a Hermes move: import profiles with crons paused, resume a Hermes cron only after its Grok Bot counterpart is off, and start with bots that need no logins.

## Standing rules worth copying

1. Never send, buy, or book without the owner's explicit approval.
2. Approval is not transitive. For merges, routine deletions, and server changes, the owner writes in that bot's chat.
3. The owner's clock time is the delivery deadline.
4. Research: plan first when the work is large; top 5 with links; say "I did not check" instead of guessing; stop after two identical errors.
5. One bot, one job, with anti-jobs and routing (see the README).
6. Vault: distillates, own-folder writes, timer commits, zero secrets.
7. Server: the service user is read-mostly; changes are proposed as paste-ready commands with a risk note, except for the explicit stamp-to-merge path.
8. Spend the model budget on judgment, not on polling. Prefer rare routines, silent alarms, and scripts without an LLM where a script will do.
