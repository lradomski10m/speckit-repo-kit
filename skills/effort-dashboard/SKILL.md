---
name: effort-dashboard
description: Create and maintain one high-level progress dashboard (a markdown file) while a complex effort unfolds. Use when work spans several stages, repos or agents, when the user asks for a dashboard or to track progress of an effort, and whenever a status changes on an effort that already has a dashboard. Not for small, single-step tasks.
---

# Effort dashboard

One markdown file the user can glance at to see where a complex effort stands.

## Where it lives

- `docs/claude/tmp/<effort-slug>-dashboard.md` if `docs/claude/tmp/` exists in the repo.
- Otherwise `/tmp/<effort-slug>-dashboard.md`. Tell the user it is there, because `/tmp` can be cleared on a reboot.
- Work across several repos: one dashboard only, in the main repo of the effort (ask if unclear).
- Look for an existing dashboard of the same effort first, and continue it instead of starting another.
- After creating it, open it with `idea <path>`. If `idea` is not available, give the user the path.

## Format

- High level only: stages and main points, not a breakdown of every task.
- Stages are a numbered list. Each item inside a stage is its own subpoint with its own status, never several items joined on one line.
- Lists everywhere, except "By repo", which is a table.
- Every known bug or blocker gets one line.
- Short, plain wording. No history or change log: the file shows the current state.

Statuses: ✅ done · 🔄 in progress · ⏳ not started · 🙋 needs the user · ⛔ blocked

```markdown
# <Effort>: dashboard

**Now:** <one line: what is happening>
**Legend:** ✅ done · 🔄 in progress · ⏳ not started · 🙋 needs you · ⛔ blocked

## Stages

1. 🔄 **<Stage>**
   - ✅ <item>
   - 🔄 <item> (`agent-name`)
   - 🙋 <approval or decision by the user>
2. ⏳ **<Stage>**
   - ⏳ <item>

## By repo            (only when several repos are involved)

| Repo | Spec | Build | Verified | PR |
|---|---|---|---|---|

## Scope

## Needs you

## Bugs / blockers

## Links
```

## Agents

- Give each agent a short name made of repo or area plus task, e.g. `services-spec`, `security-review`.
- Put that name in the agent's name or description when starting it, and next to the item it works on in the dashboard.
- Remove the name when the item is done.

## Upkeep

- Update the file in the same turn as the change: agent started or finished, PR opened or merged, decision made, bug found or fixed, approval given.
- Mark an item ✅ only when its result has been checked, not when an agent says it is finished.
- Keep "Now" and "Needs you" accurate. Remove a request as soon as the user has handled it.
- Only the coordinating session edits the dashboard. Agents report back to it.
