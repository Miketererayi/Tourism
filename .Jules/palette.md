## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.

## 2024-05-16 - Accessible Star Ratings
**Learning:** For components with repeating visual elements like star ratings, screen readers will read each individual SVG/icon and any adjacent raw text without context. Adding an `aria-label` to a generic wrapper `<span>` without a role might be ignored.
**Action:** When building visual rating components, group them in a container with `role="img"` and `aria-label`, and hide the inner SVGs and text with `aria-hidden="true"`.

## 2024-07-12 - Reusable Accessible Dropdown Pattern

**Learning:** Custom interactive elements (like mobile menus and dropdowns) require robust keyboard and screen-reader support, which is often missed when only toggling CSS classes. Simply toggling an `active` class is insufficient for accessibility. Users relying on assistive technologies need state announcements (`aria-expanded`) and relationship context (`aria-controls`). Furthermore, keyboard-only users expect standard interactions like using the `Escape` key to close a menu and having focus securely returned to the originating toggle button.

**Action:** For all custom dropdowns, mobile menus, or collapsible elements:
1.  **HTML Setup:** Always add `aria-expanded="false"` and `aria-controls="[target_id]"` to the toggle button.
2.  **State Management:** Dynamically update `aria-expanded` (to `true` or `false`) in JavaScript alongside the visual CSS class toggle.
3.  **Keyboard Navigation:** Implement an `Escape` key listener (`keydown`) that closes the menu, resets `aria-expanded` to `false`, and explicitly calls `.focus()` on the toggle button.
4.  **Click Outside:** When handling clicks outside the menu to close it, ensure `aria-expanded` is also reset to `false`.
