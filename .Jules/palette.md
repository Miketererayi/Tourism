## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.
## 2024-06-14 - Add Skip-to-Content Link
**Learning:** Adding a "skip to main content" link at the top of the page is crucial for keyboard navigation and screen reader users to bypass repeated header content, reducing fatigue.
**Action:** Always include a visually hidden skip link that becomes visible on focus, targeting an ID on the main content area (with `tabindex="-1"` if it is not natively focusable).
