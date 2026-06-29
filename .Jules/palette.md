## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.
## 2026-06-29 - SVG Star Rating Accessibility
**Learning:** Grouping individual SVG stars visually into a rating requires adding `aria-hidden="true"` to the inner SVG container and text string, and placing the descriptive `aria-label` (and `title` for tooltip) on the parent container to prevent screen readers from fragmenting the rating score.
**Action:** Always group repeating visual SVG rating components using `aria-hidden="true"` on the children and `aria-label` on the parent to ensure cohesive screen reader announcements.
