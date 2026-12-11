Your `formatIndicatorFATCA` already turns `"0"` into a blank, so you don't need my helper. The 0 is still showing for one of two likely reasons:

1. **This screen never calls it.** Right-click `formatIndicatorFATCA` and choose Find All References. If `GroupSummaryQueryResults.tsx` isn't in the list, that's the gap.
2. **The value arrives as a number, not a string.** `switch` matches strictly, so `0` never matches `case "0"`. TypeScript won't catch this if the API data is loosely typed.

The two changes below fix both.

**1. Make the formatter accept numbers** (in `tableUtils.ts`, top of the function):

```ts
const formatIndicatorFATCA = (value: string | number | null) => {
  let returnValue = value == null ? "" : String(value).trim();
  switch (returnValue) {
    // ...keep all your cases exactly as they are
```

Places that already pass strings keep working, and null also comes out blank. Check that the function is exported from `tableUtils.ts`.

**2. Apply it where the rows are loaded,** not in the column list. Lines 333–349 only name the columns. In `GroupSummaryQueryResults.tsx`, find where the query response is saved to state. It's probably in the `useEffect` that starts at line 487. Format the field before saving:

```ts
const rows = response.data.map((row) => ({
  ...row,
  fatcaIndicator: formatIndicatorFATCA(row.fatcaIndicator),
}));
setTableData(rows); // use your existing setter
```

Because the data is formatted once, the table and the CSV both get the blank, as long as the download builds from that same state. Click download after the change to confirm.

**Things to watch:**

- **Two field names:** this screen's FATCA column is `fatcaIndicator`. The layout list at line 277 uses `fatcaInd`, so if that path is still used, format that field too.
- **TypeScript error:** if it complains that `fatcaIndicator` is a number, change its type in the model to `string | number`.
- **Existing pattern:** your fields include `formattedLfiIndicator`, so the app probably already formats indicators somewhere. Find All References on `formatIndicatorCaution` will show where. If that's in this screen's data flow, add the FATCA line there to match.

If you send a screenshot of the `useEffect` at line 487, I can give you the exact line to change.


Here are the two exact spots.

**1. Table: add a FATCA branch to the column chain**

Put your cursor at the start of **line 1285**, the line `}else if (col.field === 'tinFileSource') {`, and paste this block above it:

```tsx
}else if (col.field === 'fatcaIndicator') {
    return <Column key={col.field} field={col.field} header={col.header} body={(rowData) => {
        return rowData[col.field] != null ? formatIndicatorFATCA(rowData[col.field].toString()) : "";
    }}/>
```

This copies your HINF and 941 branches exactly. The existing `}else if` on line 1285 closes the new block, so the braces stay balanced. The `.toString()` turns a numeric `0` into `"0"`, so it matches `case "0"`. That means you can skip the `String(value)` change I suggested earlier for the formatter.

**2. CSV: replace line 918** in `exportToCSV`:

```ts
const csvData = tableData.map((row) => ({
  ...row,
  fatcaIndicator: row.fatcaIndicator != null ? formatIndicatorFATCA(row.fatcaIndicator.toString()) : "",
}));
exportToCSVFileName(filename, csvData, selectedColumns);
```

Only the export gets the formatted copy. `tableData` itself isn't changed, so statistics and row selection keep seeing the raw values.

**3. Import it.** At the top of `GroupSummaryQueryResults.tsx`, find the line that imports `formatIndicatorHINF` from `tableUtils` and add `formatIndicatorFATCA` to it. Then check that `formatIndicatorFATCA` is exported from `tableUtils.ts` the same way `formatIndicatorHINF` is.

**To test:** refresh the page. Rows where FATCA is 0 should now be blank, and rows with a code should show YES, PRIMARY and so on. Then click download and open the CSV to confirm it matches.

If the other screens draw their columns with the same if/else chain, the same two changes should work there too.
