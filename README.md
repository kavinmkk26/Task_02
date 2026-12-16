# Task 02 – Analyze Supplied Network Logs

## Project status
Completed analysis package based on the 24-row synthetic practice dataset supplied in the learning guide.

## Files
- `practice-data-original.csv` – preserved source records transcribed from the supplied PDF.
- `log-analysis-detailed.csv` – original fields plus review flag and analyst note.
- `alerts-grouped-by-asset.csv` – all events sorted and grouped by asset.
- `asset-wise-summary.csv` – counts by asset, severity, decision and potential false-positive candidates.
- `validation-evidence.csv` – three validation cases.
- `explanation-report.docx` – detailed project explanation.

## Objective
Group sample alerts by asset and identify possible false positives for analyst review.

## Input schema
`event_id`, `asset`, `service`, `severity`, `event_type`, `decision`.

Allowed practice values observed:
- severity: `low`, `medium`, `high`
- decision: `allow`, `deny`, `review`

The event IDs are identifiers and must be preserved as text.

## Method
1. Load the supplied synthetic records without changing the six original fields.
2. Check required columns and expected categorical values.
3. Group and count events by asset.
4. Summarize severity and decision values for each asset.
5. Apply a conservative review heuristic: a low-severity event with decision `allow` is marked as a *potential false-positive candidate*.
6. Preserve all original records and add review fields rather than deleting events.

## Important interpretation
The input does not contain ground-truth labels, analyst adjudications, rule IDs, timestamps, or corroborating activity. Therefore, no event can be confirmed as a false positive from this dataset alone. The candidate flag is a triage suggestion only; an analyst must verify context before classifying an alert as a false positive.

## Validation
See `validation-evidence.csv` for:
- T01 normal input
- T02 missing/empty input
- T03 constraint violation

The empty-input and constraint-violation cases are documented validation checks, not screenshots of independently executed software tests. Do not present them as runtime screenshots.

## Reproduction
Open the CSV files in Excel, LibreOffice Calc, or another spreadsheet application. To reproduce the analysis programmatically, use Python with pandas and group the records by `asset`. The outputs in this package are already generated.

## Limitations
- Synthetic practice data only; not a real client or production log.
- No timestamp or source/destination context.
- No ground-truth false-positive labels.
- The heuristic cannot prove an event is benign.
- Decisions such as `allow`, `deny`, and `review` are preserved as supplied and are not treated as proof of legitimacy.

## Safety and privacy
No real accounts or production systems were accessed. No credentials or personal data were used.
