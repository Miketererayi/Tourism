## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.

## 2024-05-16 - Accessible Star Ratings
**Learning:** For components with repeating visual elements like star ratings, screen readers will read each individual SVG/icon and any adjacent raw text without context. Adding an `aria-label` to a generic wrapper `<span>` without a role might be ignored.
**Action:** When building visual rating components, group them in a container with `role="img"` and `aria-label`, and hide the inner SVGs and text with `aria-hidden="true"`.

## 2024-07-05 - Keyboard Accessible Interactive Menus
**Learning:** Custom interactive elements like mobile menus and dropdowns must explicitly manage accessibility attributes. Without `aria-expanded` and keyboard event listeners, screen reader users do not know the menu state, and keyboard users can get trapped.
**Action:** When building or enhancing custom interactive menus, always add `aria-expanded` and `aria-controls` to the toggle button, dynamically update `aria-expanded` via JavaScript, and implement `Escape` key listeners to close the menus and return focus to the toggle button.
