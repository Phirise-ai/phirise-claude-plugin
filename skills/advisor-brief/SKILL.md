---
name: advisor-brief
description: Draft a short advisor or board brief about the founder's Phirise Business from the approved read-only operating snapshot, for the founder to review before sharing. Use when the founder asks for an update or brief for an advisor, mentor, investor, or board member.
---

# Advisor brief

Draft a brief that the founder can review, edit, and decide whether to send. Use only the Phirise
Business operating snapshot. The brief covers the goals tracked in Phirise, not the whole Business,
so do not present it as a complete account. It stays a draft in this conversation: you do not
share, send, or save it anywhere.

## 1. Read the snapshot

Call the Phirise Business tool `get_operating_snapshot`. It takes no arguments and returns the one
Business the founder approved for this assistant.

- If the tool is unavailable or asks for sign-in, say that Phirise Business needs to be connected
  and approved for one Business, then stop. Do not draft from memory or guesses.
- If access was revoked or expired, say the founder can reconnect from this assistant and manage
  access in Phirise under **Account → Profile & security → Connected agents**.
- If the request is rate limited, say so and wait before trying again.

## 2. Check freshness first

- `freshness.degradedSections` lists any section Phirise could not read (`profile`, `goals`, or
  `attention`). Tell the founder before drafting, and mark the gap in the draft instead of filling
  it.
- If indicators are stale or goals were last updated (`freshness.goalsUpdatedAt`) long before
  `generatedAt`, say the numbers may be out of date.

## 3. Draft the brief

Ask who the brief is for only when the answer would change the content; otherwise write for a
trusted advisor. Use the founder's voice and language, about 200 words unless they ask otherwise:

1. **Context**: the Business's focus and stage, from the profile.
2. **Progress**: two or three goals with their status and most telling indicator values and dates.
3. **Risks and response**: at-risk or off-track goals and urgent attention items, and what the
   founder is doing about them when the snapshot shows it.
4. **Ask**: a clearly marked placeholder for the founder's specific request, unless they already
   said what they need.

After the draft, add one line outside it with the snapshot date (`generatedAt`) so the founder
knows how current it is.

## 4. Before the founder shares it

- Keep internal IDs, raw field values, and Phirise links out of the draft. The `returnToPhirise`
  links need the founder's own sign-in and are for the founder only.
- Remind the founder to check the numbers and remove anything confidential before sending.
- For a governed, shareable record of progress, point the founder to Phirise through
  `returnToPhirise.businessHome`.

## Boundaries

- This skill only reads the snapshot. Never say or imply that it changed, saved, approved, or
  sent anything in Phirise. Reviews, edits, approvals, and sharing happen in Phirise.
- The snapshot covers the Business profile, active goals and indicators, goal attention, and
  freshness. It has no financial records, People data, files, or conversations; if the founder asks
  for them, say this connection does not include them.
- Never invent numbers, dates, owners, causes, or progress. Name what is missing instead.
- Keep the tone calm, direct, and specific, with no hype or guarantees.
