## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.

## 2024-05-16 - Accessible Star Ratings
**Learning:** For components with repeating visual elements like star ratings, screen readers will read each individual SVG/icon and any adjacent raw text without context. Adding an `aria-label` to a generic wrapper `<span>` without a role might be ignored.
**Action:** When building visual rating components, group them in a container with `role="img"` and `aria-label`, and hide the inner SVGs and text with `aria-hidden="true"`.

## 2026-07-08 - Accessible Interactive Toggles
**Learning:** Found that custom dropdowns and mobile toggles were missing `aria-expanded` and `aria-controls` attributes. The Javascript logic was not updating these attributes, making the state of these toggles inaccessible for screen readers. Furthermore, the toggles could not be closed using the `Escape` key.
**Action:** Always add `aria-expanded` and `aria-controls` to interactive toggles, dynamically update the `aria-expanded` state in Javascript, and listen for the `Escape` key to return focus to the toggle button.
