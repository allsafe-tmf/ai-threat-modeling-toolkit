# Report export review

Copy this fictional case into the prompts. Keep the evidence IDs.

```text
E1 — Product brief
Should we expand the staging pilot of the monthly CSV export? Finance managers need their own company's invoice totals. Finance requires an audit trail linking each completed export to a user, organization, time and outcome. The product owner decides whether to expand.

E2 — Architecture walkthrough
A manager's browser requests the export from the Reports API over HTTPS using a session cookie. The API checks the finance role and organization membership. It queries the invoice store for that organization using a service identity with read access. The store returns totals. The API streams a CSV back to the browser and sends a completion event to the audit service. The team owns the API and invoice store. A platform team operates the audit service.

E3 — Staging review
A reviewer observed an authorized export succeed and an ordinary member's export request get denied. The audit schema and a completed export event contain organization, timestamp and outcome only. The engineering lead confirmed there is no other record linking exports to users.

E4 — Business notes
Several managers share each organization. A disputed export would require manual investigation. The pilot has no dispute history or approved scoring matrix. The team has not supplied evidence of organization isolation tests. No expansion decision has been recorded.
```

[Start with scope](../01-system-scope.md) · [Compare results](report-export.md)
