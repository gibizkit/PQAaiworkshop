---
name: uat-progress-email-draft
description: 'Draft the daily UAT test-report e-mails as Word (.docx) for the lead to review before sending: the UAT Progress e-mail (one per group, "[NEXT <go-live> Release][<Group>] UAT progress report as of <date>") from the UAT Daily Report v2 workbook, and the UAT Regression e-mail ("[UAT NEXT Regression <go-live> Release] Daily Summary Report: Test Execution and Defects as of <date>") from the Regression v1 workbook. Use whenever the user wants to prepare, draft, preview or check the daily report mail, "ร่างเมลรายงาน", "เตรียมเมล daily", "draft email UAT progress", "เมล regression", wants all groups drafted at once, wants a past Day drafted, or asks whether the Excel holds everything the e-mail needs. Does not send mail.'
---

# UAT progress e-mail draft (.docx)

Builds a Word draft that mirrors the e-mails PQA sends today (layout taken from the Investment UAT progress
mail of 3-Jul-2026 and the Regression mail of 15-May-2026). The draft opens with a yellow **reviewer box**
(things the lead must check, delete before sending), then To/Cc/Subject and the body.

Nothing is sent. The lead reviews the .docx, then pastes the body into Outlook.

## Files

| Path | Use |
|---|---|
| `scripts/build_email_draft.py` | Workbook → .docx. Recomputes every number from the input cells (same rules as the workbook formulas), so any Day can be drafted without opening Excel |
| `scripts/docx_writer.py` | Tiny stdlib .docx writer (tables, shading, hyperlinks, A4 landscape). No python-docx / Node / LibreOffice needed |
| `assets/email_config.json` | What the Excel does not hold: To/Cc per group and for Regression, signature, test-execution / dashboard / kanban links, Jira statuses counted as closed |
| `references/gap-analysis.md` | Excel vs e-mail field mapping, missing data, metric-definition differences — read before changing what the mail shows |

Requires Python 3 + `openpyxl` (same as the Excel skills).

## Run

```bash
# UAT: one group, latest reported day
python scripts/build_email_draft.py uat UAT_Daily_Report.xlsx --group Investment --outdir drafts
# UAT: every group in Setup › Groups, a given day
python scripts/build_email_draft.py uat UAT_Daily_Report.xlsx --all-groups --day 5 --outdir drafts
# Regression
python scripts/build_email_draft.py regression UAT_Regression_Report.xlsx --outdir drafts
# Defect tables from a Jira CSV export instead of screenshot placeholders
python scripts/build_email_draft.py regression REG.xlsx --defects jira_export.csv
```

Options: `--config` (another email_config.json), `--out` (file name, single draft), `--json` (print the figures).
Default Day = the latest day that has numbers in the Daily Log.

## What the draft contains

UAT (per group): headline (status, test period, day X of N, execute/pass/block/fail/defect rate, coverage,
planned vs accumulated cases) → Key Highlight (raised ≤ selected date, newest first; resolve date hidden if
closed later) → A. summary row → "Day N as of …" table per ticket with status colours → link → chart paste boxes
→ B. Defects / Outstanding (tables from the workbook's **Defects** sheet, or `--defects jira.csv`, else placeholders) → Dashboard/Kanban links → signature.

Regression: same headline → 1. Key Highlight → 2. per-suite table (New Version / Backward / Attest / Summary)
+ status by suite → chart paste boxes → 3./4. Defects (Defects sheet, all suites) → links → signature.

## Rules that matter

- Defects source order: `--defects` CSV > workbook Defects sheet > yellow placeholder. Owner rule mirrors the sheet:
  UAT group = override or `_<Group>_Defect` label; Regression suite = override or the first suite. Closed statuses come
  from Lists › DefClosed. The reviewer box flags unmatched labels, a missing/old Exported at, and counts that differ
  from the Daily Log (UAT) or Suite_Daily outstanding (Regression).

- Metric definitions are in `rates()` and `status()` only. They follow the workbook (Pass Rate = Pass ÷ (Pass+Failed),
  Defect rate = Valid defects ÷ (Pass+Failed+Block)). The legacy mails used other denominators — see
  `references/gap-analysis.md` §5 before "fixing" a number to match an old mail.
- Regression Daily_Log / Suite_Daily: blank input = same as yesterday (carry-forward), Today = max(0, today − yesterday),
  Epics outside In/Out-of-scope days are excluded — same as the workbook.
- UAT: tickets not reported on the selected day are left out of totals and listed in the reviewer box.
- Charts are pasted by hand (lead's decision, 5 Nov 2026): the draft has dashed paste boxes laid out like the legacy
  mail — UAT 2×2 (Today pie | % today per task, Accumulation pie | % accumulation), Regression (Accumulation pie |
  Today pie, then % Execution full width) — each saying which sheet and Day to copy from. Boxes grow with the image.
  With no defect data, the Defects section gets boxes for the Jira screenshots (Root Cause | Severity, Outstanding
  summary, Outstanding list). Built by `Doc.image_boxes()`; do not switch to generated charts unless asked.
- Never send or create an Outlook/Gmail draft from this skill unless the user explicitly asks; recipients come only
  from `email_config.json`.

## Verify after changing the generator

1. Draft a mid-release day (e.g. UAT Investment `--day 5`, Regression `--day 4`) with `--json`.
2. Compare with Excel's own calculation: copy the workbook, set Dash G4 / Summary B3 to that day via Excel
   AppleScript, read the KPI cells. Last check (5 Nov 2026): Investment D5 exec 80.92% / pass 88.77% / status
   On Track, Regression D4 New Version exec 97.93% / pass 97.38%, Summary 97.85% — all identical.
3. Open the .docx in Word (AppleScript `save as … file format format PDF`) and read the PDF: no repair prompt,
   tables fit the landscape page.
