## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.

## 2024-05-16 - Accessible Star Ratings
**Learning:** For components with repeating visual elements like star ratings, screen readers will read each individual SVG/icon and any adjacent raw text without context. Adding an `aria-label` to a generic wrapper `<span>` without a role might be ignored.
**Action:** When building visual rating components, group them in a container with `role="img"` and `aria-label`, and hide the inner SVGs and text with `aria-hidden="true"`.
## 2024-07-14 - Interactive Dropdowns & Accessibility
**Learning:** For robust keyboard and screen-reader accessibility on custom interactive elements (dropdowns, mobile menus), ensuring users have `aria-expanded` and `aria-controls` explicitly defined is necessary. In addition, providing an `Escape` key fallback mechanism greatly aids keyboard users in retreating from opened sub-menus without using the mouse or relying strictly on clicking elsewhere.
**Action:** Always add `aria-expanded` and `aria-controls` to interactive toggles, dynamically update `aria-expanded` via JavaScript, and implement `Escape` key listeners to close menus and return focus to the toggle button.
