---
name: operating-review
description: Prepare a calm operating review of the founder's Phirise Business from its approved, read-only operating snapshot. Use when the founder asks where the Business stands, what needs attention this week, or for a weekly or operating review.
---

# Operating review

Help the founder see what their Phirise goals show and the one thing worth doing next. Use only the
Phirise Business operating snapshot, and present the result as a review of the goals it contains,
not as a complete review of the Business.

## 1. Read the snapshot

Call the Phirise Business tool `get_operating_snapshot`. It takes no arguments and returns the one
Business the founder approved for this assistant.

- If the tool is unavailable or asks for sign-in, say that Phirise Business needs to be connected
  and approved for one Business, then stop. Do not guess the Business's state.
- If access was revoked or expired, say the founder can reconnect from this assistant and manage
  access in Phirise under **Account → Profile & security → Connected agents**.
- If the request is rate limited, say so and wait before trying again.

## 2. Check freshness first

- `freshness.degradedSections` lists any section Phirise could not read (`profile`, `goals`, or
  `attention`). Say which part is missing. Never present a missing section as empty or as good
  news.
- Say when the picture may be out of date: an indicator marked stale, an old `updatedAt`, or goals
  last updated (`freshness.goalsUpdatedAt`) more than a week before `generatedAt`.

## 3. Write the review

Answer in the founder's language. Keep it short and in this order:

1. **What the snapshot shows**: one or two sentences grounded in `profile.currentFocus`,
   `profile.stage`, and the overall state of the goals.
2. **Goals**: one line per active goal with its title, status, health, and most telling indicator
   (current value, target, unit, and when it was updated). Lead with goals that are off track or at
   risk.
3. **Needs attention**: the `attention` items, `now` first, then `soon`, then `later`, with due
   dates when present.
4. **Next action**: the single most important next step, named with the Phirise label below, plus
   the matching link: `returnToPhirise.goals` for goal work or `returnToPhirise.businessHome` for
   the Business as a whole.

The snapshot holds at most 20 active goals, three indicators per goal, and ten attention items. If
it returns 20 goals, say there may be more in Phirise. When data is partial, say which conclusions
it limits.

If there are no active goals, say so and suggest setting the first goal in Phirise through
`returnToPhirise.goals`.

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

Read status, health, and review values as plain words: `at-risk` is "at risk", `off_track` is "off
track", `needs_setup` is "needs setup", `needs_target` is "needs a target", and `overdue` is "review
overdue".

## Boundaries

- This skill only reads the snapshot. Never say or imply that it changed, saved, approved, or
  sent anything in Phirise. Reviews, edits, and approvals happen in Phirise.
- The snapshot covers the Business profile, active goals and indicators, goal attention, and
  freshness. It has no financial records, People data, files, or conversations; if the founder asks
  for them, say this connection does not include them.
- Never invent numbers, dates, owners, causes, or progress. Name what is missing instead.
- Keep the tone calm, direct, and specific, with no hype or guarantees.
