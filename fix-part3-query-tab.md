# EN-1676 part 3: Query tab ordering (HINF / 941 / MD / P99 / High Priority, dom + intl)

## Root cause
- UI `sortByPriorityAlpha` (tableUtils.ts) is fine: compares alpha only, stable sort keeps backend order inside each alpha.
- Backend: none of the SQLs has ORDER BY.
  - `getReturnHinf941MdCasesCache` (CaseAssignmentService ~L715) re-sorts by potentialAssignmentNumber only.
  - `getMandatoryPriority99Cache` / `getReturnHighPriortyCasesCache` (AssnQueryService) do not sort at all.
- Fix: return MODELRANK, sort once in Java with legacy order: priority (rank) asc, alpha suffix, MODELRANK desc (nulls first, Oracle DESC), TIN, TIN type.

## 1. SQL: add MODELRANK

### HINF941MDCaseDataPart1, Part2, IntlPart1, IntlPart2, IntlPart3 (all join TINSUMMARY b)
After `NVL (b.RISK, 399) as priority,` add:
```sql
       b.MODELRANK as model_rank,
```

### QueryUIPriority99(.sql / Intl.sql), QueryUIHighPriorityCases(.sql / Intl.sql)
a) Select list, after `ct2.rank,` (line 19) add:
```sql
       tsm.MODELRANK as model_rank,
```
b) Join, right after
```sql
   left join (select tinsid, tdacnt, tdicnt from trantrail) tt
   on cd.coresid = tt.tinsid
```
add
```sql
   left join (select tinsid, modelrank from tinsummary) tsm
   on cd.coresid = tsm.tinsid
```
(LEFT join so no rows are lost.)

## 2. CaseAssignmentQuery.java
```java
import java.math.BigDecimal;
...
    private BigDecimal modelRank;
```

## 3. RowMapper in queryUICaseAssignments
```java
q.setModelRank(rs.getBigDecimal("model_rank"));
```

## 4. Shared comparator (put in CaseAssignmentQuery or a util, e.g. as a static)
```java
public static final Comparator<CaseAssignmentQuery> LEGACY_ORDER =
    Comparator.comparing(CaseAssignmentQuery::getPriority, Comparator.nullsLast(Comparator.<Integer>naturalOrder()))
        .thenComparing(CaseAssignmentQuery::alphaSuffix)
        .thenComparing(CaseAssignmentQuery::getModelRank, Comparator.nullsFirst(Comparator.<BigDecimal>reverseOrder()))
        .thenComparing(CaseAssignmentQuery::tinNumber, Comparator.nullsLast(Comparator.<Long>naturalOrder()))
        .thenComparing(CaseAssignmentQuery::getTinType, Comparator.nullsLast(Comparator.<Integer>naturalOrder()));

private static String alphaSuffix(CaseAssignmentQuery q) {
    String a = q.getPriorityAlpha();
    return a == null ? "" : a.replaceAll("[0-9\\s]", "");
}

private static Long tinNumber(CaseAssignmentQuery q) {
    try { return q.getTin() == null ? null : Long.valueOf(q.getTin().trim()); }
    catch (NumberFormatException e) { return null; }
}
```
(needs `import java.util.Comparator;` and `java.math.BigDecimal`)

## 5. Use it
- CaseAssignmentService.getReturnHinf941MdCasesCache ~L715: replace the potentialAssignmentNumber sort with
```java
list = list.stream()
        .sorted(CaseAssignmentQuery.LEGACY_ORDER)
        .collect(Collectors.toList());
```
- AssnQueryService.getMandatoryPriority99Cache and getReturnHighPriortyCasesCache, right after `list = queryUICaseAssignments(sqlFile);`:
```java
list.sort(CaseAssignmentQuery.LEGACY_ORDER);
```
(queryUICaseAssignments returns a mutable list from JdbcTemplate; if it ever returns an immutable list use `list = new ArrayList<>(list); list.sort(...)`.)

## 6. After deploy
Hit /refresh-views-cache (results are cached). No UI change.

## Corrections after review (Dec 24, 4:05 PM)
- LEGACY_ORDER, alphaSuffix, tinNumber must live in **CaseAssignmentQuery.java** (model), not CaseAssignmentService; `CaseAssignmentQuery::alphaSuffix` / `CaseAssignmentQuery.LEGACY_ORDER` only compile there. In the helpers `q` is just the parameter name.
- AssnQueryService has its OWN RowMapper `queryUICaseAssignments(String sqlFile)` (~L42). Add there:
```java
ca.setModelRank(rs.getBigDecimal("model_rank"));
ca.setPriority(rs.getObject("rank", Integer.class));   // QueryUI SQLs select ct2.rank; mapper never set priority
```
