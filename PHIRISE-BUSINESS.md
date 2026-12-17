# Phirise for Claude

Turn the goals and metrics you track in [Phirise](https://phirise.com) into an investor update, a weekly review or a plan for your next milestone. You need a Phirise account and the owner's permission for one Business.

## Connect

1. In Claude, open **Connectors** and look for **Phirise**. An existing connection may appear as **Phirise Business**. If you already use Phirise through the [Phirise plugin](https://claude.ai/plugins/id/7d502c7e-89e4-4be3-bac9-168918377c32%40anthropic-plugin-directory), use that connection.
2. Choose **Connect**. Sign in on `phirise.com`, check the selected Business and review the requested permissions before granting access.
3. In a conversation with Phirise enabled, ask “Which goals need my attention this week? Show the last recorded values and flag stale information.”

Phirise supports the hosted Claude connection on the web, desktop, mobile and in Cowork. Direct sign-in from the standalone Claude Code client is currently unsupported.

### For workspace administrators and custom connections

If Phirise is unavailable in your workspace, an authorized administrator can enable it in organization settings. When adding a [custom web connector](https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp), check for an existing entry before adding another.

| Setting | Value |
| --- | --- |
| Server URL for all users | `https://phirise.com/mcp/business` |
| Sign-in | Required before use, through OAuth 2.0 |
| OAuth client | Claude’s client ID metadata document (CIMD) |
| Additional headers or client secrets | None |

Each person authorizes access individually. The separate public address `https://phirise.com/mcp` answers product questions and cannot access a private Business.

## What you can do

| Ask Claude | What happens |
| --- | --- |
| “Which goals might slip? What evidence is missing?” | Claude reads one Business snapshot. Check the dates on individual indicators before drawing conclusions about a deadline. |
| “Draft an investor update. Compare results with targets, date each figure and flag missing data. Show me the draft first.” | Claude prepares a document using available metrics. Check the figures and dates. If you confirm, Claude can submit the draft to Phirise for private owner review. |
| “Draft two milestones for my existing activation goal. Show me the plan before sending.” | Phirise prepares a temporary context for that goal. You decide whether to send the proposed plan to the owner. |
| “Is the draft we just sent still waiting for review?” | Claude can check a proposal's status through the same connection. This check does not retrieve its contents. |

For example, if a team has completed 9 of 12 pilots, an update can report “9 pilots completed, 75% of target.” A single count cannot show a trend. Ask Claude to flag missing comparisons and keep estimates separate from recorded results.

Documents support Markdown or a static HTML fragment of up to 32 KiB in UTF-8. Use headings, paragraphs, lists or simple tables with supported lowercase tags. Leave out attributes, styles, scripts, document wrappers, embedded media and external resources. Review the new preview if you change formats.

## What approval does

Check the destination, title, format and content before confirming a submission in Claude. A submitted draft is private and pending. The business owner can review it in **Actions → Approvals** in Phirise.

- Approving a document saves it in **Library → Outputs** under the Business's existing permissions.
- Approving a Goal Plan replaces the saved plan for the selected goal.
- Claude cannot approve proposals, create goals, share an update with investors or execute a plan. Creating and sharing a Proof is a separate step in Phirise. Opening a saved document does not require a second approval.

## Permissions and data

The connection covers one Business for 30 days. The snapshot includes a limited business profile, up to 20 active goals, indicators, items needing attention and information about how recent the data is. It excludes raw financial and bank account data, People records, files and conversations. Review any information you choose to include in a draft before sending it.

| OAuth permission | Purpose |
| --- | --- |
| `operating_snapshot:read` | Read the authorized Business snapshot. |
| `document_drafts:submit` | Submit a private document proposal. |
| `goal_plan_drafts:submit` | Prepare planning context and submit a private plan proposal for an existing goal. |
| `operating_drafts:read_status` | Check the status of a proposal from this connection with the corresponding submission permission. |

To stop future access, revoke the connection in Phirise under **Account → Profile & security → Connected agents**. Revocation does not erase information already shared with Claude. That information is subject to Claude’s retention policies.

## Troubleshooting

- **A connection already exists.** Use the existing entry for the exact Business URL. On managed plans, ask the workspace administrator to check its availability.
- **Access expired or was revoked.** Review Connected agents in Phirise. Reconnect from Claude if you want to authorize access again.
- **Only Markdown appears.** Start a new conversation with the same connection. Ask which formats are available before preparing the draft.
- **A Goal Plan is blocked.** Check that the goal exists and has both a scope and a tracking method. If the goal changed, prepare a fresh preview.
- **A document is missing.** Check the proposal status and Actions before resending. A pending proposal has not been saved to Library.

[Contact Phirise support](https://phirise.com/contact) with the approximate time, the step that failed and a redacted error message. Keep credentials and private business data out of support requests.

[Privacy](https://phirise.com/privacy) · [Terms](https://phirise.com/terms) · [Developer resources](https://phirise.com/developers)
