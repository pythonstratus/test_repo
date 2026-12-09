Yes. The pop-up is also behaving correctly here: you've picked 22061508, so Change Role stays greyed out until you choose an access level.

Add this at the **end** of `EntityHeader.css`. Later rules win, so it overrides the earlier `.cr-` rules without deleting them.

```css
/* Change Role pop-up: borders */
.cr-current {
  background: #f0f0f0;
  border: 1px solid #dfe1e2;
  border-left: 4px solid #005ea2; /* blue accent; remove this line for a plain border */
  border-radius: 4px;
}
.cr-field { margin: 0 0 20px; }
.cr-field-label { display: block; font-weight: 700; margin-bottom: 8px; }
.cr-field .selectProfile {
  box-sizing: border-box;
  width: 100%;
  min-height: 44px;
  padding: 8px 40px 8px 12px;
  border: 1px solid #565c65;
  border-radius: 4px;
  background-color: #fff;
}
.cr-field .selectProfile:hover { border-color: #1b1b1b; }
.cr-field .selectProfile:focus { outline: 3px solid #2491ff; outline-offset: 0; }
.cr-readonly {
  margin: 0 0 20px;
  padding: 10px 12px;
  border: 1px solid #dfe1e2;
  border-radius: 4px;
  background: #f9f9f9;
}
```

This does four things:
- **Card:** gives the "You are currently" card a visible border, with a blue stripe on the left.
- **Dropdowns:** gives both dropdowns a dark grey border with rounded corners, and a blue outline when they have keyboard focus.
- **Width:** `box-sizing: border-box` stops the dropdowns sticking out past the card on the right, which you can see in your photo.
- **Single-level assignments:** the plain "Access level:" line gets a light box too.

I used `background-color` rather than `background` on the dropdowns, so the existing arrow icon stays. If a border still doesn't appear, an older `.selectProfile` rule is overriding it. Send me that rule and I'll adjust.

**"Grade Grade 12" is still showing.** That's the fix to the `const grade = …` line in `describeRole` from earlier, which hasn't been applied yet.
