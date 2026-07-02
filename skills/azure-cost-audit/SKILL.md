# Skill: Azure Cost Audit

**Purpose:** Turn a raw Azure billing/cost-management export into a client-ready audit — a structured report, a working Excel model, and a one-page executive summary — in a single delegated task instead of a manual multi-hour analysis.

## When to use this skill

Point Cowork at this skill when you have:
- An Azure Cost Management export (CSV) or equivalent billing data
- A need for both a detailed report (technical audience) and an executive summary (non-technical stakeholder)

## Inputs

Place in `input/`:
- `cost-export.csv` — raw export from Azure Cost Management + Billing (or equivalent)
- Optional: `client-context.md` — any known context (subscription structure, known one-off charges, environment names) to prevent Cowork misreading anomalies as trends

## Task prompt

```
Using the cost export in input/cost-export.csv (and client-context.md if present):

1. Produce a Word document report ("Azure Cost Audit — [Client/Env Name]") covering:
   - Total spend for the period
   - Breakdown by service/resource type, with percentage of total
   - Top 3 cost drivers, with a plain-language explanation of what's driving each
   - Month-over-month trend if the data spans multiple months
   - 3-5 concrete, prioritized cost-reduction recommendations (e.g. reserved
     instances, orphaned resources, oversized SKUs, storage tier mismatches)

2. Produce an Excel workbook with the underlying breakdown as LIVE FORMULAS
   (not static values) so the client can adjust assumptions and see totals
   recalculate.

3. Produce a one-page executive summary (Word or Markdown) written for a
   non-technical SMB owner: total spend, top finding, top recommendation,
   estimated savings range. No jargon.

Save all three to output/.
```

## Review checklist (do this every time — don't skip)

- [ ] Open the Excel workbook and manually re-derive 2-3 totals — confirm formulas are correct, not just plausible-looking
- [ ] Check that "top cost drivers" match your own read of the raw data (agentic tools can over-index on the most recent line items)
- [ ] Confirm no client-identifying data leaked into filenames or example text if this is meant for a sanitized/portfolio copy
- [ ] Read the executive summary as if you were the client — is the recommendation section actually actionable, or generic?

## Notes / limitations

- Recommendation quality depends heavily on data quality — a single month of data will produce weaker trend analysis than 3+ months
- This skill produces the *analysis and deliverable*, not the implementation of the recommendations (e.g. it won't itself resize a VM or purchase a reservation)
- Treat first-run output as a draft. Budget time to validate before sending to a real client.

## Time benchmark

Manual process (pull export, pivot table, write report, build summary): typically 3-4 hours.
With this skill: log your actual time here as you use it — `___ min` — that's your pitch metric.
