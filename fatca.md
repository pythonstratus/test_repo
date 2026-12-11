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
