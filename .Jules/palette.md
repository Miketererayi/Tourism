## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.

## 2026-06-30 - Accessible Star Ratings
**Learning:** Screen readers may completely ignore `aria-label` attributes on generic elements like `<span>` if their child nodes are hidden with `aria-hidden="true"`. The container must be given an appropriate ARIA role (e.g., `role="img"`) to ensure the `aria-label` is announced.
**Action:** When hiding visual elements like SVGs in ratings, always add `role="img"` alongside `aria-label` and `title` on the parent container.
