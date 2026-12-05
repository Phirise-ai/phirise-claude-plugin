---
name: goal-risk-check
description: Check which of the founder's Phirise goals are at risk, off track, overdue for review, or missing evidence, using the approved read-only operating snapshot. Use when the founder asks what is at risk, which goal needs attention, or what could slip.
---

# Goal risk check

Find the goals that most need the founder's attention and show why, using only the Phirise
Business operating snapshot. The check covers only the goals in the snapshot; do not present it as a
full risk review of the Business.

## 1. Read the snapshot

Call the Phirise Business tool `get_operating_snapshot`. It takes no arguments and returns the one
Business the founder approved for this assistant.

- If the tool is unavailable or asks for sign-in, say that Phirise Business needs to be connected
  and approved for one Business, then stop. Do not guess which goals are at risk.
- If access was revoked or expired, say the founder can reconnect from this assistant and manage
  access in Phirise under **Account → Profile & security → Connected agents**.
- If the request is rate limited, say so and wait before trying again.

## 2. Check freshness first

- `freshness.degradedSections` lists any section Phirise could not read (`profile`, `goals`, or
  `attention`). If `goals` is listed, say the risk check cannot be completed and stop at what is
  known. Never treat a missing section as "no risk".
- Treat stale indicators and old `updatedAt` values as a data gap, not as evidence that a goal is
  fine.

## 3. Rank the risks

Use only the snapshot's own signals, in this order of weight:

1. Goal health `off_track`, then `at_risk`, or goal status `at-risk`.
2. Review state `overdue`, then `due`.
3. Indicators that are `off_track`, `at_risk`, or `stale`, or that need a target or setup.
4. Attention items with urgency `now`, or with a due date that has already passed.
5. A timeframe that ends soon while `overallProgress` is low.

Do not compute a new score or call something a risk without one of these signals behind it.

## 4. Write the check

Answer in the founder's language:

- **Top risks**: up to three goals. For each one, give the goal title, the signal behind the risk
  (for example "review overdue since a date" or "an indicator at its current value against its
  target, updated on a date"), and the next step with its Phirise label.
- **Watch list**: other goals with weaker signals, one line each.
- **What looks steady**: one sentence, only when the snapshot supports it.
- **Next action**: the single most important step and the `returnToPhirise.goals` link.

If no goal shows a risk signal, say so plainly and name any data gaps (missing indicators, stale
values, or degraded sections) that limit the check. If the snapshot returns 20 goals, its maximum,
say there may be more goals in Phirise that this check did not see.

## Phirise labels

Use Phirise's own words for `recommendedNextAction`. When answering in another language, translate
the label naturally and keep the names Phi and Goal Plan. Never show raw values, field names, or IDs.

| Snapshot value              | Say                       |
| --------------------------- | ------------------------- |
| `log_review`                | Log checkpoint with Phi   |
| `continue_execution`        | Continue review with Phi  |
| `refine_brief`              | Refine goal               |
| `define_indicators`         | Set metric/evidence       |
| `build_plan`                | Design Goal Plan          |
| `approve_execution`         | Approve execution         |
| `resume_execution`          | Resume execution          |
| `resolve_execution_blocker` | Resolve execution blocker |
| `refresh_metrics`           | Refresh metrics           |
| `resolve_risks`             | Resolve risks             |
| `create_portal`             | Create business profile   |
| `refresh_portal`            | Refresh profile           |
| `open_portal`               | Open proof                |

## Boundaries

- This skill only reads the snapshot. Never say or imply that it changed, saved, approved, or
  sent anything in Phirise. Reviews, edits, and approvals happen in Phirise.
- The snapshot covers the Business profile, active goals and indicators, goal attention, and
  freshness. It has no financial records, People data, files, or conversations; if the founder asks
  for them, say this connection does not include them.
- Never invent numbers, dates, owners, causes, or progress. Name what is missing instead.
- Keep the tone calm, direct, and specific, with no hype or guarantees.
