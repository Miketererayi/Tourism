## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.

## 2026-06-27 - Accessible Custom Dropdown
**Learning:** Custom dropdowns require aria-expanded attributes and Escape key handling to match native accessibility expectations.
**Action:** Always add aria-expanded, aria-controls, and an Escape key listener when building custom toggle menus.
