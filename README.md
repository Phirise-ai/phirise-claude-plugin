# Phirise

![Phirise](assets/logo-black-on-white.svg)

Phirise connects Claude to your Business in [Phirise](https://phirise.com). Claude can
read one founder-approved operating snapshot and prepare private documents and Goal Plans that you
approve inside Phirise. Sending stores a private proposal for review. Saved Business documents
and Goal Plans change only after the Business owner approves them there.

## What you can ask

- Where the Business stands, what needs attention this week, and the one next step
  (`operating-review`).
- Which goals are at risk, off track, overdue for review, or missing evidence (`goal-risk-check`).
- A short brief for an advisor, mentor, investor, or board member, for you to review before
  sharing (`advisor-brief`).
- A private document, or a plan for an existing Goal. Claude shows you the exact draft and asks
  before sending it. Sending creates a private proposal in Phirise. Only the Business owner can
  approve it: an approved document is saved in Library, and an approved plan replaces that Goal's
  saved Goal Plan.

## Connect

This package is designed for hosted Claude (web, Desktop, and mobile) and Cowork. Installation
of this distribution candidate and acceptance in each listed app are still pending. Claude Code
is not supported yet.

1. Install the plugin, open its **Connectors** tab, and connect Phirise.
2. Sign in to Phirise, choose one Business, and approve access.

Server URL: https://phirise.com/mcp/business

Access covers that one Business, lasts 30 days, and can be revoked at any time in Phirise under
**Account → Profile & security → Connected agents**. Revoking stops future access but cannot
retract what was already shared with Claude; Claude's retention policies apply to it.

## Permissions

- Read a bounded operating snapshot: the Business profile, active goals and their indicators,
  attention items, and freshness.
- Send private document drafts and Goal Plan drafts for review, and check their review status
  without returning draft content.

Claude cannot approve drafts, create Goals, publish, run or schedule work, send anything outside
Phirise, or charge credits. The snapshot excludes raw financial and bank-account data, People data,
files, and conversations.

## Support

- Documentation: https://phirise.com/developers
- Support: https://phirise.com/contact
- Privacy: https://phirise.com/privacy
- Terms: https://phirise.com/terms

Licensed under the MIT License (see `LICENSE`).

## Distribution

This repository contains the plugin package, with `.claude-plugin/plugin.json` at its root.
The display name is **Phirise**. The technical plugin and connector identifier remains
`phirise-business` so existing references keep working. The icon has an opaque white background
and a black Phi symbol for contrast in both light and dark themes.

Version `0.2.1` is a distribution candidate. It remains disabled by default until directory
acceptance and publication. This repository is not an approved directory listing. Once the
plugin is listed, install it from Claude's directory and connect it as described above.

The package contains only its manifest, remote MCP configuration, three skills, documentation,
license and icon. It includes no credentials, local commands, executable hooks or installation
scripts. Claude Code support is not claimed: its direct OAuth identity requires separate
acceptance from the hosted Claude connection.
