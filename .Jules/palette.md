## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.

## 2024-05-16 - Accessible Star Ratings
**Learning:** For components with repeating visual elements like star ratings, screen readers will read each individual SVG/icon and any adjacent raw text without context. Adding an `aria-label` to a generic wrapper `<span>` without a role might be ignored.
**Action:** When building visual rating components, group them in a container with `role="img"` and `aria-label`, and hide the inner SVGs and text with `aria-hidden="true"`.

## 2025-02-14 - Keyboard and Screen-Reader Accessible Toggles
**Learning:** Found that custom interactive toggles (like mobile hamburger menus or custom select dropdowns) lack context for screen readers when they are just buttons toggling a CSS class. Without `aria-expanded`, screen readers don't know the state, and without an `Escape` key listener, keyboard users get trapped.
**Action:** Always add `aria-expanded` and `aria-controls` to the toggle button, dynamically update `aria-expanded` via JavaScript on state changes, and implement an `Escape` keydown listener to close the menu and return focus back to the toggle button (`element.focus()`).
