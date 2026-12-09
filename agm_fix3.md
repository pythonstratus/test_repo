**The tooltip:** browsers often don't show a `title` on a disabled button. Disabled buttons ignore the mouse, and many stylesheets also turn off pointer events on them. A hover tooltip also never reaches keyboard or touch users. A short visible hint works better.

1. **Delete line 1169** (the `title=...` line).
2. **Just above line 1164** (`<div className="modal-actions2">`), add:
   ```tsx
   {(!selectedRoleRoid || selectedRoleRoid === currentRoleKey) && (
     <p className="cr-hint">
       {!selectedRoleRoid
         ? "Choose an assignment and access level to continue."
         : "This is your current role. Choose a different assignment or access level to switch."}
     </p>
   )}
   ```

**Padding:** yes, it needs some. The card, the labels and the dropdowns all touch the edges of the pop-up, while the title has a gap. Add this at the end of `EntityHeader.css`. It also styles the hint.

```css
/* Change Role pop-up: line content up with the title */
.modal-content_staff_nonstaff .cr-current {
  margin-left: 24px;
  margin-right: 24px;
}
.modal-content_staff_nonstaff .role-select {
  box-sizing: border-box;
  padding: 0 24px 8px;
}
.cr-hint { margin: 0 0 12px; color: #565c65; font-size: 0.9rem; }
```

I used padding on `.role-select` rather than margins, so it won't overflow if an older rule gives it `width: 100%`. The buttons are inside that block too, so they'll line up with the dropdowns. If the 24px gap doesn't match the title exactly, change it in both places.

If you also want to close the large empty gap under "Select a new profile to switch", it comes from the existing `.modal-subtitle` margin, not from anything we added.

**"Grade Grade 12" is still showing.** In `EntityHeader.tsx`, search for `` – Grade ${r.grade} ``. It's inside `describeRole`. Replace that whole `const grade = …` line with:
```ts
const g = r.grade != null ? String(r.grade).trim() : "";
const grade = g ? ` – ${/^grade/i.test(g) ? g : `Grade ${g}`}` : "";
```
The server already sends "Grade 12", so this stops the second "Grade" being added.
