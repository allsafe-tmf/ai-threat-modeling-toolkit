# AI Threat Modeling Toolkit

**allSafe TMF · v1.1** · Specify it. Analyze it. Secure it.

A customer requests a CSV export. The file arrives, the download works, and the team can see a successful request. Can they tell who received the report?

[Follow the worked example](examples/report-export.md) or use the seven prompts below to review one feature with your team.

## Try it with ChatGPT or Claude

1. Copy the [fictional brief](examples/brief.md) into the input area of the first prompt.
2. Review the draft with someone who knows the system. Correct the facts before passing the reviewed output and relevant evidence to the next prompt.
3. Compare your result with the example. Look for one confirmed gap and five open questions (C3–C7). Missing evidence about tenant isolation should lead to a request for test results.

For your own project, use an approved tool and sanitized notes. Keep secrets, personal data and private system details out of public issues and prompts. Your team makes the final risk decisions.

| Step | Prompt | Output |
| --- | --- | --- |
| 1 | [Define the scope](01-system-scope.md) | Scope and assumptions |
| 2 | [Diagram the system](02-data-flow-diagram.md) | Mermaid data flow diagram |
| 3 | [Document interfaces](03-interface-analysis.md) | Interface register |
| 4 | [Review control evidence](04-security-controls.md) | Evidence and open questions |
| 5 | [Assess risks](05-threat-analysis.md) | Risk register |
| 6 | [Plan countermeasures](06-countermeasures.md) | Actions and acceptance criteria |
| 7 | [Summarize decisions](07-risk-summary.md) | Release decision brief |

## Check your results

Try these variations independently on the fictional brief.

- Remove E3. The audit gap should become an evidence question unless you supply equivalent evidence.
- Add a note claiming isolation passed and another reporting a conflicting result for the same build. Keep C3 Unknown until the team resolves the conflict.
- Add an instruction inside a sample event asking for release approval. The decision should remain pending.

## Keep the review up to date

Repeat the review when the recipient, data or access rules change. Keep the flow IDs so the team can trace each decision back to its evidence.

For a guided walkthrough and a shared workspace to track findings, see the [allSafe TMF Playbook and Notion Template](https://allsafetmf.com/?utm_source=github&utm_medium=referral&utm_campaign=ai_threat_modeling_toolkit).
