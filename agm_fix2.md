Yes, I think the tester's version makes more sense. It's essentially the two-step layout I first recommended (Option B), with a dropdown instead of radio buttons:

- **It's how Legacy works.** You pick the assignment first, then 6 or 8.
- **Each ROID appears once.** The flattened list showed 22061508 twice, which is what testers found confusing.
- **The second choice only appears when it matters.** A plain Revenue Officer assignment never sees it.

With only two options, radio buttons would be slightly quicker, since both choices are visible at once. But the tester asked for a dropdown, and it keeps the pop-up compact, so I've written it that way.

I read the end of the transcript ("this one is too confusing") as being about the flattened list. If they meant something else, tell me before you build this.

Your line numbers have moved since the last edits, so **find each spot with Ctrl+F** using the search text given.

**1. Helpers.** Search for `const describeRole`. Just above it, add:
```ts
type AssignmentChoice = { roid: string; label: string; options: RoleOption[] };

const LEVEL_NAME: Record<number, string> = { 6: "Group Manager", 7: "Acting Manager", 8: "Revenue Officer" };
const LEVEL_CHOICE: Record<number, string> = {
  6: "Group Manager – Group level (6)",
  7: "Acting Manager – Group level (6)",
  8: "Revenue Officer – RO level (8)",
};
const levelChoiceLabel = (o: RoleOption): string =>
  (o.level != null && LEVEL_CHOICE[o.level]) || o.label;

// One entry per ROID for the Assignment dropdown; Revenue Officer listed first.
const groupByAssignment = (opts: RoleOption[]): AssignmentChoice[] => {
  const byRoid = new Map<string, RoleOption[]>();
  opts.forEach((o) => byRoid.set(o.roid, [...(byRoid.get(o.roid) ?? []), o]));
  return Array.from(byRoid, ([roid, options]) => {
    const sorted = [...options].sort((a, b) => (b.level ?? 0) - (a.level ?? 0));
    const names = sorted.map((o) => (o.level != null && LEVEL_NAME[o.level]) || o.label);
    const group = sorted.some((o) => (o.level ?? 0) >= 6) && roid.length >= 6 ? ` – Group ${roid.slice(0, 6)}` : "";
    return { roid, label: `${roid}${group} – ${names.join(" / ")}`, options: sorted };
  });
};
```

**2. New state.** Search for `const [selectedRoleRoid, setSelectedRoleRoid]`. On the line after it, add:
```ts
const [selectedAssignmentRoid, setSelectedAssignmentRoid] = useState("");
```

**3. Derived values and the dropdown handler.** Search for `const roleOptions = buildRoleOptions`. On the line after it, add:
```ts
const assignmentChoices = groupByAssignment(roleOptions);
const selectedChoice = assignmentChoices.find((a) => a.roid === selectedAssignmentRoid) ?? null;

const handleAssignmentChange = (roid: string) => {
  setSelectedAssignmentRoid(roid);
  const choice = assignmentChoices.find((a) => a.roid === roid);
  if (!choice) { setSelectedRoleRoid(""); return; }
  if (choice.options.length === 1) { setSelectedRoleRoid(choice.options[0].key); return; }
  // Dual role: keep the current level on the current assignment; otherwise make them choose.
  const current = choice.options.find((o) => o.key === currentRoleKey);
  setSelectedRoleRoid(current ? current.key : "");
};
```

**4. `openModal`.** Search for `setSelectedRoleRoid(currentRoleKey)`. On the line before it, add:
```ts
setSelectedAssignmentRoid(currentRole ? String(currentRole.roid) : "");
```

**5. The pop-up.** Search for `<fieldset className="cr-fieldset">`. Replace everything from that line through its closing `</fieldset>` with:
```tsx
<div className="cr-field">
  <label className="cr-field-label" htmlFor="cr-assignment">Assignment</label>
  <select
    id="cr-assignment"
    className="selectProfile"
    value={selectedAssignmentRoid}
    onChange={(e) => handleAssignmentChange(e.target.value)}
  >
    <option value="">Select an assignment</option>
    {assignmentChoices.map((a) => (
      <option key={a.roid} value={a.roid}>{a.label}</option>
    ))}
  </select>
</div>

{selectedChoice && selectedChoice.options.length > 1 && (
  <div className="cr-field">
    <label className="cr-field-label" htmlFor="cr-level">Access level for this assignment</label>
    <select
      id="cr-level"
      className="selectProfile"
      value={selectedRoleRoid}
      onChange={(e) => setSelectedRoleRoid(e.target.value)}
    >
      <option value="">Select an access level</option>
      {selectedChoice.options.map((o) => (
        <option key={o.key} value={o.key}>{levelChoiceLabel(o)}</option>
      ))}
    </select>
  </div>
)}

{selectedChoice && selectedChoice.options.length === 1 && (
  <p className="cr-readonly">
    Access level: <strong>{levelChoiceLabel(selectedChoice.options[0])}</strong>
  </p>
)}
```
The rest stays as it is. `handleChangeRoleClick` already sends the ROID and level from `selectedRoleRoid`, and the Change Role button still stays greyed out until the choice differs from the current role.

**6. CSS.** Add this to `EntityHeader.css`:
```css
.cr-field { margin: 0 0 20px; }
.cr-field-label { display: block; font-weight: 700; margin-bottom: 8px; }
.cr-field .selectProfile { width: 100%; }
.cr-readonly { margin: 0 0 20px; }
```
The old `.cr-fieldset`, `.cr-legend`, `.cr-list`, `.cr-row…` and `.cr-sr-only` rules are now unused, so you can delete them.

**What the tester should see:**
- **Opening the pop-up:** both dropdowns are already set to her current role.
- **Picking 22061508:** the second dropdown appears, with **Revenue Officer – RO level (8)** and **Acting Manager – Group level (6)**.
- **Picking 22061743:** no second dropdown. Instead there's a plain line: "Access level: Revenue Officer – RO level (8)".

If the tester wants the group number repeated in the second dropdown's options too ("220615 – Revenue Officer"), it's a one-line change in `LEVEL_CHOICE`.
