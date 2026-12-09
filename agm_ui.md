Yes, it's in `EntityHeader.tsx`, lines 999–1047: the non-staff branch of the pop-up. Most of the logic is already there:

- `filteredAvailableRoles` already has one entry per role, each with its own `optionKey` (line 1021).
- `handleChangeRoleClick` already sends the ROID and level.

So this is mostly a visual change: replace the plain dropdown with the two-column list from your mockup, and make the "You are currently" card match it.

**Make the edits from the bottom of the file up**, in the order below. Then the line numbers from your photos stay correct as you go.

**1. Change Role button, lines 1028–1031.** Add a `disabled` line so the button stays off until the user picks a different row:
```tsx
<button
  onClick={handleChangeRoleClick}
  className="primary"
  disabled={!selectedRoleRoid || selectedRoleRoid === currentRoleKey}
>
```

**2. Pop-up body, lines 1008–1026.** Replace everything from `<div className="role-card">` through the `</div>` right after `</select>` with:
```tsx
<div className="cr-current">
  <p className="cr-current__label">You are currently</p>
  <p className="cr-current__role">{currentRoleView.headline}</p>
  <p className="cr-current__meta">{currentRoleView.meta}</p>
</div>
<div className="role-select">
  <fieldset className="cr-fieldset">
    <legend className="cr-legend">Role</legend>
    <div className="cr-list">
      <div className="cr-row cr-row--head" aria-hidden="true">
        <span>Role</span>
        <span>Assignment</span>
      </div>
      {roleOptions.map((opt) => (
        <label
          key={opt.key}
          className={`cr-row${selectedRoleRoid === opt.key ? " cr-row--selected" : ""}`}
        >
          <input
            type="radio"
            name="changeRoleOption"
            className="cr-sr-only"
            value={opt.key}
            checked={selectedRoleRoid === opt.key}
            onChange={() => setSelectedRoleRoid(opt.key)}
          />
          <span>{opt.label}</span>
          <span className="cr-row__assignment">{opt.roid}</span>
        </label>
      ))}
    </div>
  </fieldset>
```
This re-opens `<div className="role-select">`, so leave the existing closing `</div>` at line 1044 where it is. Each row is a real radio button, so keyboard and screen-reader users can use the arrow keys.

**3. Header label, line 674.** This fixes the header still saying "ACTING MANAGER" while the user is in Revenue Officer mode. Replace:
```
${newTitle !== null ? newTitle : currentRole.title}
```
with:
```
${roleNameFor(newTitle !== null ? newTitle : currentRole.title, currentRole.elevel ?? null)}
```

**4. `openModal`, lines 497–500.** Make the pop-up start with the current role selected:
```ts
const openModal = (e: { preventDefault: () => void }) => {
  e.preventDefault();
  setSelectedRoleRoid(currentRoleKey); // issue-1742: start on the current role
  setIsOpenx(true);
};
```

**5. After line 94** (the `})();` that ends `originalRole`), add:
```ts
// issue-1742: data for the Change Role pop-up
const currentRoleKey = roleKeyOf((currentRole ?? null) as unknown as RoleLike | null);
const currentRoleView = describeRole((currentRole ?? originalRole ?? null) as unknown as RoleLike | null);
const roleOptions = buildRoleOptions(filteredAvailableRoles as unknown as RoleLike[]);
```

**6. Between the last import (line 31) and `const EntityHeader` (line 34)**, add the helpers:
```ts
// issue-1742: one Change Role row per (ROID, level). A same-group
// Acting Manager has one ROID but two rows: Acting Manager (7) and RO (8).
type RoleLike = {
  roid?: string | number | null;
  elevel?: number | null;
  title?: string | null;
  grade?: string | number | null;
  optionKey?: string | null;
  displayText?: string | null;
  allowedLevels?: number[] | null;
};
type RoleOption = { key: string; roid: string; level: number | null; label: string };

const ROW_LABEL: Record<number, string> = {
  6: "Group Manager (group level 6)",
  7: "Acting Manager (group level 6)",
  8: "Revenue Officer (RO level 8)",
};
const SCOPE_LABEL: Record<number, string> = {
  0: "National level (0)", 2: "Area level (2)", 4: "Territory level (4)",
  6: "Group level (6)", 7: "Group level (6)", 8: "RO level (8)",
};

// Level from an "ROID-level" key, else the record's ELEVEL.
const levelOf = (r: RoleLike): number | null => {
  const k = r.optionKey ?? "";
  const sep = k.lastIndexOf("-");
  const n = sep > 0 ? Number(k.slice(sep + 1)) : NaN;
  return Number.isFinite(n) ? n : (r.elevel ?? null);
};

// A dual-role record keeps TITLE "ACTING MANAGER" in RO mode, so name it by level.
const roleNameFor = (title: string | null | undefined, level: number | null): string =>
  level === 8 && /acting/i.test(title ?? "") ? "REVENUE OFFICER" : (title ?? "");

const roleKeyOf = (r: RoleLike | null): string =>
  r ? (r.optionKey ?? `${r.roid}-${levelOf(r)}`) : "";

const buildRoleOptions = (roles: RoleLike[]): RoleOption[] =>
  roles
    .flatMap((r) => {
      const roid = String(r.roid ?? "");
      const levels: (number | null)[] = r.optionKey
        ? [levelOf(r)]
        : r.allowedLevels?.length ? r.allowedLevels : [r.elevel ?? null];
      return levels.map((level) => ({
        key: r.optionKey ?? `${roid}-${level}`,
        roid,
        level,
        label:
          level != null && ROW_LABEL[level] && roid.length >= 6
            ? `Group ${roid.slice(0, 6)} – ${ROW_LABEL[level]}`
            : (r.displayText ?? `${r.title ?? ""} ${roid}`.trim()),
      }));
    })
    .sort((a, b) => a.roid.localeCompare(b.roid) || (a.level ?? 0) - (b.level ?? 0));

const describeRole = (r: RoleLike | null) => {
  if (!r) return { headline: "Loading…", meta: "" };
  const level = levelOf(r);
  const roid = String(r.roid ?? "");
  const grade = r.grade != null && r.grade !== "" ? ` – Grade ${r.grade}` : "";
  const scope = level != null ? (SCOPE_LABEL[level] ?? `Level ${level}`) : "";
  const group = level != null && level >= 6 && roid.length >= 6 ? `Group ${roid.slice(0, 6)}` : "";
  return {
    headline: `${roleNameFor(r.title, level).toUpperCase()}${grade} – ${roid}`,
    meta: [scope, group].filter(Boolean).join(" · "),
  };
};
```

**7. Styles.** Add this to the end of `EntityHeader.css`, which is in the same folder:
```css
/* issue-1742: Change Role pop-up */
.cr-current { background: #f0f0f0; border-radius: 4px; padding: 16px 20px; margin: 16px 0 24px; }
.cr-current p { margin: 0; }
.cr-current__label, .cr-current__meta { color: #565c65; }
.cr-current .cr-current__role { font-weight: 700; font-size: 1.25rem; color: #1b1b1b; margin: 8px 0; }
.cr-fieldset { border: 0; margin: 0 0 24px; padding: 0; min-width: 0; }
.cr-legend { font-weight: 700; margin-bottom: 8px; padding: 0; }
.cr-list { border: 2px solid #005ea2; border-radius: 4px; max-height: 320px; overflow-y: auto; }
.cr-row { position: relative; display: flex; justify-content: space-between; align-items: center; gap: 16px; padding: 12px 16px; border-top: 1px solid #dfe1e2; cursor: pointer; }
.cr-row--head { border-top: 0; cursor: default; color: #71767a; font-size: 0.85rem; letter-spacing: 0.05em; text-transform: uppercase; }
.cr-row:not(.cr-row--head):hover { background: #f0f0f0; }
.cr-row.cr-row--selected, .cr-row.cr-row--selected:hover { background: #d9e8f6; }
.cr-row:focus-within { outline: 3px solid #2491ff; outline-offset: -3px; }
.cr-row__assignment { color: #565c65; white-space: nowrap; font-variant-numeric: tabular-nums; }
.cr-sr-only { position: absolute; width: 1px; height: 1px; margin: -1px; padding: 0; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; border: 0; }
.modal-actions2 .primary:disabled { opacity: 0.5; cursor: not-allowed; }
```

**To test with Ranjitha's account:**
1. Open Change Role. You should see five rows like the mockup, with the current row highlighted and Change Role greyed out.
2. Pick "Group 220615 – Revenue Officer" and click Change Role. The header should now read REVENUE OFFICER 22061508, and Change Access should disappear.
3. Reopen the pop-up. The card should say "RO level (8) · Group 220615".

**If something looks wrong:**
- **The Revenue Officer rows for 22061508 and 22061618 don't appear.** That's the back-end rule in `AgmAccessUtils` I flagged earlier, which only offers both roles when the person has no other group. It isn't the UI.
- **The card still says Acting Manager after switching.** Then `currentRole.elevel` isn't the session level, and I'll need `roleSlice.ts`.
- **"Grade" doesn't show.** It only appears if the role data has a `grade` field. If you want it, tell me which field holds the grade.
- **TypeScript complains about any of these lines.** Send me the error.
