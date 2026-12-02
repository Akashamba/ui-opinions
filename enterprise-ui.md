# Enterprise UI guide

Use this guide when you build or restyle the UI of an internal or enterprise tool for me. It records the choices I made during the FlySBS UI rehaul (Nov–Dec 2026). Where a rule gives a number, I approved that number. Where it doesn't, use your judgment and tell me what you picked.

## 1. What I want overall

- Internal tools should be simple and easy to use. They should feel premium because they are easy to use and have subtle animations, not because they are decorated.
- The reference is **Linear**: quiet neutral colors, sentence case, small headings, few font weights, fast and small motion.
- Client-facing products (marketing sites, customer portals) can be luxurious. Internal tools take only a few accent colors from that brand and use them sparingly.
- Consistency matters more than individual screens. If one table, button or animation works differently from the others, fix it in the shared code so every instance changes.

## 2. Color and backgrounds

- **Light theme only** unless I ask for dark mode. I tried a light/dark toggle and removed it.
- **Neutrals carry the UI**: off-white page (`#fbfbfc`), white cards (`#ffffff`), near-black text (`#1c1d21`), grey secondary text (`#6c6f78`), light grey borders (`#e7e7eb`).
- **One primary accent** (the brand color) for primary buttons, focus rings, the active nav item and links that need emphasis.
- **A second brand color used rarely**: badges and the logo only.
- **Status colors have one meaning everywhere**: green = done or won, amber = waiting on someone, red = lost or blocked, blue = in progress. Use soft tinted backgrounds for pills and tags, not saturated fills.
- **Text must clearly stand out from its background.** If you have to look twice to read it, the contrast is too low.
- **Too many colors is a problem.** Remove color before adding it.
- **No decorative backgrounds behind data screens.** Use a solid background. The FlySBS app had a 3D globe behind every page and I removed it. It came back only on the page whose content is the globe. A decorative visual belongs only on the screen where it is the data.
- **All colors come from one place**: CSS variables in one global stylesheet (or the equivalent token file). Components never hard-code colors. Before finishing a restyle, search for hard-coded colors and inline styles. Those components are the ones that will look wrong after the change, as the "New enquiry" and assistant buttons did.

## 3. Buttons

- Primary buttons use the brand accent as the background with white (or accessible) text.
- Never put a white button on a white page, and don't use plain black-and-white inverted buttons. They don't match the brand.
- Every primary action uses the same button style, including buttons that live in separate components such as the sidebar CTA, a floating assistant button or a page header action.

## 4. Typography

- **UI font**: Inter (or Geist). Do not use wide geometric display fonts such as Montserrat for body text, tables or forms.
- **Monospace font** (Geist Mono or JetBrains Mono) with tabular numbers for codes, IDs, times, flight numbers and amounts, so columns line up.
- **Brand font only for the logo text**.
- **Sentence case everywhere.** No `text-transform: uppercase` with letter-spacing on headings, labels, pills or tags. That reads as a marketing site.
- **Sizes**: page title (h1) about 24px, weight 600, line-height 1.2. Section title (h2) about 16px, weight 600. Small labels 12px, weight 500, muted color.
- **Weights**: 400, 500 and 600 only. Nothing at 700 or 800 except the logo.

## 5. Sidebar navigation

- **Group pages by workflow.** Related pages go in one group; for example, every pricing page goes under "Pricing", not split across Sales and Operations. Put groups in the order work moves through the business.
- **No subheadings under nav items.** Put that description in a tooltip instead, with the same text.
- **Every item gets its own icon** (use `lucide-react`). Don't repeat an icon. If no icon is clearly right, show me two or three options.
- **Space above each group header**: 20–24px.
- **The logo area at the top and the account/sign-out area at the bottom stay fixed.** Only the list of links scrolls.
- **Show counts for work waiting on someone**, e.g. enquiries "to price", approvals pending, orders "to confirm".
- Make groups collapsible when the list is long (FlySBS had 29 items).
- Give each page its own browser tab title.
- Use names that say what the page does ("Price check", "Imported files"), not internal names.

## 6. Tooltips

- One tooltip component for the whole app, which handles every `title` attribute and SVG `<title>`.
- Text should be large enough to read comfortably. I asked for larger tooltips twice.
- Same look, size and timing everywhere.

## 7. List tables

- **The whole row is clickable** in every list table and opens the record. If there is no record page, the row opens the same dialog its row button opens.
- **No permanent underlines on links in tables.**
- **On row hover**: tint the whole row and underline the main name link in the first cell. Other links in the row underline only when hovered themselves.
- **Keyboard**: `:focus-visible` (or `:focus-within` on the row) shows the same underline and tint, plus the focus ring.
- Pointer cursor on clickable rows.
- The name or ID column is medium weight so it stands out from the rest of the row.
- **Action and status columns stay visible.** Pin them to the right edge or move them into the first column. Never cut off status text.
- Column filters are expected on main lists (they can come in a second version).
- When a table loads or refreshes, the data appears without row animations.

## 8. Detail pages

- **Information you can take in at a glance comes first; details come after.** Put the key facts, the next action and any warnings (such as a price below cost) at the top. Consider a sticky summary.
- Put long breakdowns (cost details, history) in collapsed sections.
- **Check card layouts for uneven gaps.** A tall card next to a short one leaves empty space and pushes later cards down. Balance the grid, or stack cards so no card ends with a large empty area. Check every page, not just the one where you noticed it.
- Show related records (quote versions, enquiries, trips) as compact lists.

## 9. Forms

- Every form has basic validation.
- Mark required fields.
- Show all errors inline at once, next to their fields, not one at a time.
- Use a type-to-search picker instead of long dropdowns (airports, customers). Search on the server as the user types.
- Fill in what you can from what the user already typed. For example, look up the customer from a phone number.
- Remove duplicate or overlapping options.
- Use the same term everywhere. If a term changes (FlySBS changed "Broker" to "Partner"), change it across the whole app, and tell me if the value comes from the backend or the data.

## 10. Numbers, dates and IDs

- One money format, one date format, one time format and one ID style across the whole app, all from one shared formatting helper.
- FlySBS used full rupee amounts (`₹21,33,000`), `6 Mar 2026` for dates, `13 Nov, 14:05 IST` for timestamps, and the `ENQ-000037` style everywhere. For a new project, pick one of each and tell me.

## 11. Home page and queues

- The home page is a working page that shows counts of what needs action, not a placeholder or a welcome screen.
- Where people work through a queue (approvals, orders), let them act from the list: Approve / Send back buttons on each card. Label exactly which figure or item they are approving.
- Slow screens are a UI problem. Fetch in bulk instead of one request per row (FlySBS approvals went from 11s toward under 1s that way).

## 12. Motion

Animations should be consistent across the app and short. Define these variables first and make every transition use them:

```css
--dur-fast: 120ms;   /* hover, press, color changes */
--dur-base: 200ms;   /* menus, popovers, tooltips, expanding sections */
--dur-slow: 300ms;   /* drawers, modals */
--ease-out: cubic-bezier(0.2, 0.8, 0.2, 1);
```

| Component | Motion |
|---|---|
| Buttons, rows, nav links | Background and color change over `--dur-fast` |
| Menus, popovers, tooltips | Fade in and move 4px from the trigger over `--dur-base`; close faster |
| Drawers | Slide in from the edge over `--dur-slow` |
| Modals | Backdrop fades in; dialog scales from 0.98 to 1 |
| Toasts | Slide up 8px and fade in |
| Expanding sections | Height opens over `--dur-base` |

- Nothing over 300ms for a response to a user action.
- No page transitions, no staggered list entrances, no springy or bouncy easing. People use these screens all day.
- One global `prefers-reduced-motion` rule that turns animations off.
- When an app already has animations, first move them onto the shared variables without adding new ones. Add new motion only after I approve it.

## 13. Documents customers see

Quotes, invoices and other documents that leave the company:
- Fold internal margins into the line items. Don't show them separately.
- Show tax (GST) once.
- Show one total, not a range plus a fixed total.
- Fill in the company contact details. Don't leave blanks.

## 14. How to work with me on UI

- **Change shared styles, not single pages.** I expect a change to apply app-wide, and I'm fine with that. If I ask to try something on one page first, scope it with a page class and confirm it is visible before reporting it done.
- **Survey first when a change touches many pages.** List every affected page (in a table) before editing, and ask about any edge cases you find.
- **One step at a time.** For a large restyle, split it into steps (colors, then nav, then fonts, then casing, then motion). Stop after each step so I can look at it.
- **Run the work so I can compare.** Serve the branch on a separate port from main (reachable over Tailscale), so I can view old and new side by side.
- **Ask before picking between design options** (icons, which tables get a behavior). Give a recommendation.
- **Report what changed as a list of rules or files**, plus what to look at and on which page.
- **Point out changes you didn't make** if other sessions edited the same files.
- Don't add things I didn't ask for. If you think something else is worth doing, propose it separately.

## Appendix: starting tokens

A light, Linear-style token set from the FlySBS rehaul. Replace the two brand colors with the new project's colors and keep the rest.

```css
:root {
  color-scheme: light;
  /* Neutrals */
  --paper: #fbfbfc;        /* page background */
  --sheet: #ffffff;        /* cards, panels, inputs */
  --sheet-2: #f4f4f6;      /* subtle fill, sidebar */
  --ink: #1c1d21;          /* main text */
  --ink-2: #3d3f46;
  --muted: #6c6f78;        /* labels, secondary text */
  --rule: #e7e7eb;         /* borders */
  --rule-strong: #d5d6dc;  /* input borders */
  --hover: rgba(28, 29, 33, 0.06);

  /* Brand: replace per project */
  --accent: #5b2b82;       /* primary buttons, focus, active nav */
  --accent-ink: #ffffff;
  --accent-soft: #f2ecf7;  /* focus ring, selected background */
  --accent-2: #c9963f;     /* badges and logo only */
  --accent-2-soft: #faf2e2;

  /* Status: same meaning everywhere */
  --ok: #1d7f48;    --ok-soft: #e6f4ec;     /* done, won */
  --amber: #9a5b00; --amber-soft: #fdf3e2;  /* waiting on someone */
  --bad: #c22f48;   --bad-soft: #fcebee;    /* lost, blocked */
  --info: #2f63c8;  --info-soft: #ebf1fc;   /* in progress */

  --shadow: 0 1px 2px rgba(16, 17, 20, 0.04);
  --shadow-lg: 0 16px 48px -12px rgba(16, 17, 20, 0.22);

  /* Type */
  --body: var(--font-sans), system-ui, sans-serif;   /* Inter */
  --mono: var(--font-mono), ui-monospace, monospace; /* Geist Mono */

  /* Motion */
  --dur-fast: 120ms;
  --dur-base: 200ms;
  --dur-slow: 300ms;
  --ease-out: cubic-bezier(0.2, 0.8, 0.2, 1);
}

body { background: var(--paper); color: var(--ink); font-family: var(--body); font-size: 14.5px; line-height: 1.5; }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; }
.panel { background: var(--sheet); border: 1px solid var(--rule); border-radius: 8px; padding: 18px 20px; }
input, select { border: 1px solid var(--rule-strong); border-radius: 5px; padding: 7px 9px; }
input:focus, select:focus { outline: none; border-color: var(--accent); box-shadow: 0 0 0 3px var(--accent-soft); }
```
