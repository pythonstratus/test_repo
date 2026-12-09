The test file settles every open point. Here's what it showed:

- **It confirms the column name:** the test builds records with `.type("R")`, so the getter is `getType()`.
- **Three of its five tests fail today:**
  - **National exclusion (lines 64–74):** the National row still shows up as an option.
  - **Stale role (lines 76–88):** `staleRoleAdjusted` is never set.
  - **Rejected level (lines 90–101):** `allowedLevels` is missing from the rejection response.
- **Nothing in it checks the grade or the default level,** so those two fixes are safe.

All line numbers below are from your photos. **Work from the bottom of the file up** so they stay correct as you edit.

## `ChangeRoleService.java`

**1. Lines 455–456** (`buildRoleDisplayText`): stop inventing "Grade 11".
```java
String grade = e.getGrade() != null ? "Grade " + e.getGrade() : null;
return grade != null ? title + " - " + grade + " - " + e.getRoid() : title + " - " + e.getRoid();
```

**2. Line 442** (`buildCurrentRoleDTO`):
```java
.grade(e.getGrade() != null ? "Grade " + e.getGrade() : null)
```

**3. Line 256** (success response): add this right after `.newElevel(requestedLevel)`:
```java
.allowedLevels(allowedLevels)
```

**4. Line 226** (the "not permitted" response): add the same line right after the `.message(...)` that ends on line 226, before `.build()`. This fixes the test at line 100.
```java
.allowedLevels(allowedLevels)
```

**5. Line 221**: when no level is sent, default to the stored level instead of 8:
```java
Integer stored = newAssignment.getELevel();
Integer requestedLevel = request.getLevel() != null
        ? request.getLevel()
        : (stored != null && allowedLevels.contains(stored) ? stored : allowedLevels.get(0));
```

**6. Line 168**:
```java
displayText = grade != null ? title + " - " + grade + " - " + roid : title + " - " + roid;
```

**7. Line 155**:
```java
String grade = e.getGrade() != null ? "Grade " + e.getGrade() : null;
```

**8. Lines 130–144** (`getGeneralUserRoles`, from `Map<String, RoleOptionDTO> optionsByKey` down to the closing `.build();`): replace the whole block with the code below. It fixes the National and stale-role tests.
```java
        Map<String, RoleOptionDTO> optionsByKey = new LinkedHashMap<>();
        for (EntEmp e : assignments) {
            // National (ELEVEL 0) is reached through the staff flow, never this list (Q4 / D3-01).
            if (e.getELevel() != null && e.getELevel() == AgmAccessUtils.NATIONAL_ELEVEL) {
                continue;
            }
            for (Integer level : AgmAccessUtils.getAllowedAccessLevels(e, assignments)) {
                RoleOptionDTO option = buildRoleOption(e, level, currentRole);
                optionsByKey.putIfAbsent(option.getOptionKey(), option);
            }
        }
        List<RoleOptionDTO> roleOptions = new ArrayList<>(optionsByKey.values());
        roleOptions.sort(Comparator.comparing(RoleOptionDTO::getDisplayText));

        // Q5 / D3-10: if the session's level is no longer offered for its ROID (e.g. the
        // ACTING MANAGER title reverted overnight), drop to the least-privileged level still
        // offered for that ROID and tell the UI.
        boolean staleRoleAdjusted = false;
        if (currentRole != null && currentRole.getRoid() != null && currentRole.getElevel() != null
                && !optionsByKey.containsKey(currentRole.getRoid() + "-" + currentRole.getElevel())) {
            Optional<RoleOptionDTO> fallback = roleOptions.stream()
                    .filter(o -> currentRole.getRoid().equals(o.getRoid()))
                    .max(Comparator.comparing(RoleOptionDTO::getElevel));
            if (fallback.isPresent()) {
                currentRole.setElevel(fallback.get().getElevel());
                currentRole.setTitle(fallback.get().getTitle());
                currentRole.setDisplayText(fallback.get().getDisplayText());
                staleRoleAdjusted = true;
            }
        }

        return GeneralUserRolesDTO.builder()
                .currentRole(currentRole)
                .availableRoles(roleOptions)
                .totalRoles(roleOptions.size())
                .staleRoleAdjusted(staleRoleAdjusted)
                .build();
```
No new imports are needed, because line 26 already imports `java.util.*`.

## `AgmAccessUtils.java`

**9. Lines 138–142:** replace the `if (isActingManager(record)) { … }` block. This is what makes Ranjitha's Revenue Officer rows appear. All five tests still pass with it.
```java
        if (isActingManager(record)) {
            // Dec 3 rule (matches Legacy): TYPE 'R' + TITLE 'ACTING MANAGER' offers both RO (8)
            // and Acting Manager (7) on the same ROID, whatever other groups the person has.
            return "R".equals(trimOrNull(record.getType()))
                    ? List.of(RO_ELEVEL, ACTING_GM_ELEVEL)
                    : List.of(ACTING_GM_ELEVEL);
        }
```
Leave `isSameGroupActingManager` where it is; it's just no longer called. Optionally, update the comment at lines 126–128 to match the new rule.

## Then run the tests

```powershell
mvn test "-Dtest=ChangeRoleServiceTest"
```
All five should pass. If any fail, send me the output.

**Two things to know:**
- **Non-staff National users lose their National row from this list.** Fix 8 hides every ELEVEL 0 row, which is what the test and the Dec 3 design asked for. If any non-staff National users exist (an `85…` ROID at level 0 that doesn't start with `859062`), they'd no longer see that row in Change Role. Confirm with the team that this is fine.
- **The stale-role fix (Q5) won't trigger outside the tests yet.** It only works when the server is told the session's level. Right now `getChangeRoleConfig` passes in the stored role. Since the front-end fix keeps the switched level in the browser, this can be a follow-up rather than a blocker.
