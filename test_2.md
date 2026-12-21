The cache isn't the cause, because the autoselect code skips it (`cachedList = null`). My top suspect is the duplicate check I flagged earlier.

**Why:** the merge uses a TreeSet keyed on `PRIORITY_ORDER`, which compares priority, rank, **tin**, and **tinFileSource**. `tinFileSource` is the *label* ("IMF", "BMF", "No MF Designation"), not the raw fs number. For example, fs 0 and fs 5 both map to "No MF Designation". So if one TIN has two queue modules with the same priority and the same label, the TreeSet treats them as one case and drops one. That would give exactly 1247 → 1246.

**Check it in TOAD (one run).** Use the fixed queue query from last week (`QueuePriorityCaseDataAssnPart1`, with the same 4 values: 25054517, 25054517, 25054500, 25054599), wrapped like this:
```sql
SELECT COUNT(*) total,
       COUNT(DISTINCT tin||'-'||tinfs||'-'||tintype)                              by_raw_fs,
       COUNT(DISTINCT priority_alpha||'-'||tin||'-'||tin_file_source||'-'||tintype) by_label
FROM ( <fixed query> )
WHERE rank BETWEEN 99 AND 108
  AND potential_assignment_number = 25054517;
```
- If **by_raw_fs = 1247 and by_label = 1246**, that confirms the TreeSet merge. Run this to see the case:
```sql
SELECT tin, tinfs, tin_file_source, tintype, priority_alpha, rank, taxpayer_name
FROM ( <fixed query> )
WHERE rank BETWEEN 99 AND 108 AND potential_assignment_number = 25054517
  AND tin IN (SELECT tin FROM ( <fixed query> ) WHERE rank BETWEEN 99 AND 108
              AND potential_assignment_number = 25054517
              GROUP BY tin, tin_file_source, tintype HAVING COUNT(DISTINCT tinfs) > 1);
```
- If both come out at 1247, the row is being lost somewhere else. In that case, send me the result of this console line on the High Priority response (stored as `temp1` like last time):
```js
temp1.length
```
Then we'll compare it against the Part2 file, which also feeds the queue.

Send the numbers, and if it's the merge, I'll give you the comparator fix. It's a one-line change to compare the raw fs (or `coresid`) instead of the label.
