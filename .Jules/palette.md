## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.
## 2026-06-23 - Add Skip to Content Link
**Learning:** Verified that the site lacked a skip-to-content link, which is a crucial accessibility feature for keyboard users to bypass repetitive navigation and get straight to the main content.
**Action:** Implemented a skip-to-content link that is visually hidden by default and becomes visible on focus using existing CSS variables.
