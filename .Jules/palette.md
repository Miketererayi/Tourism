## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.

## 2024-05-16 - Accessible Star Ratings
**Learning:** For components with repeating visual elements like star ratings, screen readers will read each individual SVG/icon and any adjacent raw text without context. Adding an `aria-label` to a generic wrapper `<span>` without a role might be ignored.
**Action:** When building visual rating components, group them in a container with `role="img"` and `aria-label`, and hide the inner SVGs and text with `aria-hidden="true"`.

## 2024-07-09 - Robust Keyboard Accessibility for Custom Interactive Elements
**Learning:** Custom interactive elements like dropdowns, mobile menus, and drawers often lack robust screen reader and keyboard accessibility out of the box. Specifically, missing `aria-expanded` and `aria-controls` attributes leave screen reader users unaware of the state and relationship of the elements. Additionally, lacking `Escape` key handling traps keyboard users inside these menus or forces them to tab through all content to exit.
**Action:** Always ensure that toggle buttons for custom menus have `aria-expanded` and `aria-controls` attributes. Dynamically update `aria-expanded` via JavaScript when the menu's state changes. Finally, implement global `Escape` key listeners to dismiss these menus and restore focus back to the toggle button, creating a seamless and accessible experience for all users.
