# EN-1861: Case Assignment CSV fixes, round 1

Based on screenshots of `caseAssignmentCsv.ts`, `tableUtils.ts` (formatIndicatorFATCA),
`case-assignment-intl/query-reports/million-dollar/page.tsx`, `GroupSummaryQueryResults.tsx`
and `case-assignment-intl/pending-case/page.tsx`.

## Where things stand

Already done in your working copy:
- `caseAssignmentCsv.ts` has the shared formatters and `buildCsvExportFilename`.
- Intl pending-case exports through `exportToCSVFileName(buildCsvExportFilename("pending_cases_intl"), tableData, columns, caseListCsvFormatters)`.

Still broken:
1. **FATCA still shows 0.** `formatIndicatorFATCA` trims the value into `returnValue` but then runs
   `switch(value)` on the original value. A number `0`, or a padded DB char like `"0 "`, never matches
   `case "0"`, so the code falls through to `default` and returns `"0"`.
2. **Group Summary CSV only formats the assignment number.** `groupSummaryCsvFormatters` has one key,
   so balance, dates, FATCA, TIN, TIN File Source, zip and PROID go out raw. Group Summary also
   lets users pick their own layout columns (`viewFieldMaster`), so a fixed list can't cover it.
3. **TIN File Source is not rendered on screen.** The million-dollar page has no body for
   `tinFileSource`, so it shows the raw code (or nothing if the API doesn't send it).

---

## Fix 1: `src/utils/tableUtils.ts`, formatIndicatorFATCA (around line 1167)

Replace the whole function:

```ts
const formatIndicatorFATCA = (value: string | number | null | undefined) => {
    const s = value == null ? "" : String(value).trim().toUpperCase();
    // EN-1861: blank when there is no value. Covers null, "", "0", 0, "00", "0.0", "N".
    if (s === "" || s === "N" || (!isNaN(Number(s)) && Number(s) === 0)) {
        return "";
    }
    switch (s) {
        case "U":
        case "1":
            return "YES";
        case "P":
            return "PRIMARY";
        case "S":
            return "SECONDARY";
        case "B":
            return "BOTH";
        default:
            return s;
    }
};
```

This fixes both the screen and the CSV, since both call it.
If `"N"` is a real FATCA code that should print, take `s === "N" ||` out.

---

## Fix 2: `src/utils/caseAssignmentCsv.ts`

### 2a. Export `fmtTinFileSource` and `fmtAssignment` (the screens will reuse them)

Change the export block at the bottom to:

```ts
export {
    buildCsvExportFilename,
    queryReportCsvFormatters,
    caseListCsvFormatters,
    groupSummaryCsvFormatters,
    buildCsvFormatters,
    fmtTinFileSource,
    fmtAssignment,
};
```

### 2b. Make FATCA safe for null in the query map (line 77)

```ts
    fatcaIndicator: (v) => formatIndicatorFATCA(v),
```

### 2c. Add a rule-based fallback, above `groupSummaryCsvFormatters`

```ts
// Rules for fields that aren't in a fixed map (Group Summary layouts let users
// pick any column). Same rules as the Views export:
//   *Date / *Dt         -> MM/DD/YYYY, 1900 dates blank (engine guard)
//   balance/amount/amt  -> decimals, no $
//   assignment # / roid / proid -> xxxx-xxxx
//   fatca               -> blank for 0
//   tinFileSource       -> label
//   tin                 -> formatted TIN
//   zip                 -> 5 digits
const ruleFor = (field: string): CsvFormatter | undefined => {
    const f = field.toLowerCase();
    if (f === "tin") return fmtTin;
    if (f.includes("tinfilesource")) return fmtTinFileSource;
    if (f.includes("fatca")) return (v) => formatIndicatorFATCA(v);
    if (f.includes("assignmentnumber") || f === "roid" || f.includes("proid")) return fmtAssignment;
    if (f === "zip" || f === "zipcode") return fmtZip5;
    if (f.endsWith("date") || f.endsWith("dt")) return (v) => formatToStandardDateNoTimezone(v);
    if (f.includes("balance") || f.includes("amount") || f.includes("amt")) return (v) => formatMoneyToCurrency(v);
    return undefined;
};

// Builds the formatter map for exactly the columns being exported. Explicit
// entries win; anything else falls back to the rules above.
const buildCsvFormatters = (
    columns: { field: string }[],
    explicit: CsvFormatterMap = {},
): CsvFormatterMap => {
    const map: CsvFormatterMap = {};
    for (const { field } of columns) {
        const fmt = explicit[field] ?? ruleFor(field);
        if (fmt) map[field] = fmt;
    }
    return map;
};
```

### 2d. Replace `groupSummaryCsvFormatters`

```ts
// Group Summary: same rules as the query screens and case lists.
const groupSummaryCsvFormatters: CsvFormatterMap = {
    ...queryReportCsvFormatters,
    ...caseListCsvFormatters,
    assignmentNumber: fmtAssignment,
};
```

Then in `GroupSummaryQueryResults.tsx`, wherever it calls `exportToCSVFileName`, pass
`buildCsvFormatters(columns, groupSummaryCsvFormatters)` instead of `groupSummaryCsvFormatters`,
so custom layout columns are covered too.

---

## Fix 3: show TIN File Source on the query screens

In `case-assignment-intl/query-reports/million-dollar/page.tsx`, add this branch inside
`selectedColumns.map(...)`, right before `} else if (col.field === 'fatcaIndicator') {`:

```tsx
} else if (col.field === 'tinFileSource') {
    return <Column className="table-entry" key={col.field} field={col.field} header={col.header}
        body={(rowData) => fmtTinFileSource(rowData[col.field], rowData)} />;
```

and add `fmtTinFileSource` to the import from `@/utils/caseAssignmentCsv`.
Do the same in the other four query pages, domestic and intl.

If the column is still empty after this, the API isn't returning `tinFileSource`, and the fix is in the
backend SQL and DTO (see the open questions).




EN-1861 – Update

Root cause
- Case Assignment CSV exports used raw API values instead of the Views export rules.
- formatIndicatorFATCA switched on the untrimmed raw value, so numeric 0 or a padded "0 " fell through and displayed "0" (screen and CSV).
- Group Summary export only formatted Assignment #.
- Query screens had no display formatting for TIN File Source, and the domestic pages were missing the FATCA / Assignment # cell formatting.

Changes (entity-ui)
- src/utils/caseAssignmentCsv.ts: shared CSV formatters for all Case Assignment screens
  - Assignment # / PROID → xxxx-xxxx
  - Amounts → decimals (no $)
  - Dates → MM/DD/YYYY, no 1900 dates
  - FATCA → blank when no value
  - TIN File Source → label
  - TIN and Zip (5-digit) formatted
  - Descriptive, timestamped file names per screen (e.g. million_dollar_cases_2026-12-12_..., pending_cases_intl_...)
  - New buildCsvFormatters() applies the rules by field name, so custom Group Summary layout columns are covered
- src/utils/tableUtils.ts: formatIndicatorFATCA now trims and normalizes before matching; blank for null / "" / 0
- Query report pages (domestic + intl): on-screen cells use the same formatters as the CSV, so screen and export match
- Pending Case (domestic + intl): export uses the shared formatters and file name

Tested
- Million Dollar (domestic): FATCA blank, Assignment # shows xxxx-xxxx on screen; CSV export formatted correctly

To verify
- Priority 99, HINF, Egregious 941, High Priority (domestic + intl)
- Hold/Skip and Group Summary exports
- TIN File Source populated (if blank, the API may not return it; backend SQL/DTO change would be needed)
