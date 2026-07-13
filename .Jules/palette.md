## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.

## 2024-05-16 - Accessible Star Ratings
**Learning:** For components with repeating visual elements like star ratings, screen readers will read each individual SVG/icon and any adjacent raw text without context. Adding an `aria-label` to a generic wrapper `<span>` without a role might be ignored.
**Action:** When building visual rating components, group them in a container with `role="img"` and `aria-label`, and hide the inner SVGs and text with `aria-hidden="true"`.
## 2024-07-13 - [Keyboard Accessible Custom Dropdowns]
**Learning:** Custom interactive elements (like the country dropdown menu in `app.blade.php`) require explicit ARIA attributes (`aria-expanded`, `aria-controls`) and keyboard event listeners (`Escape` to close and return focus) to be fully accessible.
**Action:** When implementing or modifying custom dropdowns or modals, always ensure `aria-expanded` is dynamically toggled and an `Escape` key listener is present to manage focus state.
