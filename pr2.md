**Switching `entity-service` back.** Your branch went into `dev`, so I've used `dev` below. If your team's main branch really is `main`, use that name instead.

```powershell
cd "C:\Users\szcsb\OneDrive - Internal Revenue Service\Documents\projects\entity-service"
git switch dev
git pull
```
- **`AuthenticationFilter.java`:** its uncommitted changes come along with you. That's fine. If Git refuses to switch because of it, run `git stash` first and `git stash pop` after the pull.
- **Get the merged work:** if the PR has been approved but not yet merged, `git pull` won't include it yet. Pull again once it's merged.
- **Optional, after the merge:** delete the old branch with `git branch -d feature/issue-1742-agm-dual-role-backend`.

**Front end (`entity-ui`).** Check two things before committing.

1. **`isStaff` is back to normal.** Search for `const isStaff =` in `EntityHeader.tsx`. If you tried my quick-look trick earlier, it must read `currentRole?.roid?.toString().startsWith("859062") || false`, not `false`.
2. **The three pending fixes are in:** the "Grade Grade" line, the hint text in place of `title`, and the padding CSS. They're all in Section 4 of `AGM_DualRole_Status_2026-12-09.md`. Otherwise "Grade Grade 12" goes into the PR.

Then run:

```powershell
cd "C:\Users\szcsb\OneDrive - Internal Revenue Service\Documents\projects\entity-ui\entity-ui"

# 1. See what's changed
git status

# 2. Check for TypeScript errors (VS Code's Problems tab showed 1 earlier)
npx tsc --noEmit

# 3. Make a branch for this work
git switch -c feature/issue-1742-agm-dual-role-ui

# 4. Stage only the two files for this change
git add src/app/components/Header/EntityHeader.tsx
git add src/app/components/Header/EntityHeader.css

# 5. Check what's staged: it should list exactly these 2 files
git diff --cached --stat

# 6. Commit
git commit -m "issue-1742: Change Role pop-up for dual-role users (RO + Acting Manager)" `
  -m "Assignment dropdown (one entry per ROID), plus an Access level dropdown when the assignment offers both RO level (8) and Acting Manager (group level 6); read-only line for single-level assignments." `
  -m "'You are currently' card and header label follow the active level; Change Role is disabled while the choice equals the current role, with a hint; styles for the new layout."

# 7. Push the branch
git push -u origin feature/issue-1742-agm-dual-role-ui
```

Then open the PR from `feature/issue-1742-agm-dual-role-ui` into `dev`.

**Leave these files out.** Your editor had other files open that may have unrelated changes: `CaseViewTable.tsx`, `TimeViewTable.tsx`, `EmployeeViewTable.tsx`, `ViewController.ts`, `tableUtils.ts` and `fieldListUtils.ts`. Don't stage them for this PR. Never commit `.env.local` or any other `.env` file. Staging the two files by name, as above, keeps all of these out.

**If `npx tsc --noEmit` shows errors,** send them to me before pushing.
