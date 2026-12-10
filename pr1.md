Here are the commands, run in PowerShell from the `entity-service` folder. The approach is to put the work on a new branch and stage the four backend files **by name**, so `AuthenticationFilter.java` and `application-local.properties` stay out.

```powershell
cd "C:\Users\szcsb\OneDrive - Internal Revenue Service\Documents\projects\entity-service"

# 1. See what's changed
git status

# 2. Make a branch for this work (your uncommitted changes come with you)
git switch -c feature/issue-1742-agm-dual-role-backend

# 3. Stage only the backend files for this change
git add src/main/java/gov/irs/sbse/os/ts/csp/alsentity/ale/util/AgmAccessUtils.java
git add src/main/java/gov/irs/sbse/os/ts/csp/alsentity/ale/model/dto/rbac/RbacDTO.java
git add src/main/java/gov/irs/sbse/os/ts/csp/alsentity/ale/service/rbac/ChangeRoleService.java
git add src/test/java/gov/irs/sbse/os/ts/csp/alsentity/ale/service/rbac/ChangeRoleServiceTest.java

# 4. Check what's staged: it should list exactly these 4 files
git diff --cached --stat

# 5. Commit
git commit -m "issue-1742: dual-role (RO + Acting Manager) Change Role on one ROID" `
  -m "AgmAccessUtils: TYPE 'R' + ACTING MANAGER offers RO (8) and Acting Manager (7); NATIONAL_ELEVEL public." `
  -m "ChangeRoleService: hide National rows from the general list, downgrade stale roles, return allowedLevels on accept and reject, default to the stored level, drop the placeholder Grade 11." `
  -m "RbacDTO: add staleRoleAdjusted and allowedLevels. ChangeRoleServiceTest: service tests for the above."

# 6. Push the branch
git push -u origin feature/issue-1742-agm-dual-role-backend
```

Then open the PR from `feature/issue-1742-agm-dual-role-backend` into `dev`.

**Before step 3, check the `git status` output for two things:**
- **Other new files that this code needs.** `ChangeRoleService` calls `ScopeLevelUtils`. If `ScopeLevelUtils.java`, or any other `.java` file under `src/main`, shows as untracked (red, or a U in VS Code), add it with another `git add`. Otherwise the build will break for everyone else. If you're not sure, send me the `git status` output.
- **What to leave out:** `AuthenticationFilter.java` and `application-local.properties`. The properties file may contain database credentials, so it should never be committed. Also avoid `git add .` and `git commit -a`, because both would pick these up.

**Optional but worth it before pushing:** run the full test suite once with `mvn clean test`. It would catch any other test that relied on the old "only group" rule.

**If the PR says your branch is behind `dev`:** run `git fetch origin`, then `git merge origin/dev`, then `git push`. Avoid `git rebase` here: it refuses to run while `AuthenticationFilter.java` has uncommitted changes.

**A short PR description you can paste:**
> **Change Role for dual-role users (RO + Acting Manager on one ROID), issue-1742.** A record with TYPE 'R' and title ACTING MANAGER now offers both RO level (8) and Acting Manager (group level 6). Other types, such as 'M', get Acting Manager only. The server checks the requested level and returns `allowedLevels`. National rows are excluded from the general list. Stale roles are downgraded and flagged. The placeholder "Grade 11" is removed. `ChangeRoleServiceTest` passes 5/5.

Tell me when you're ready for the front-end commands. The `entity-ui` files are `EntityHeader.tsx` and `EntityHeader.css`.
