## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.
## 2024-06-20 - Skip to Content Link Accessibility
**Learning:** Found that keyboard users have no way to bypass the main navigation and jump straight to the content on pages. Providing a skip link improves keyboard navigation accessibility significantly.
**Action:** Implemented a visually hidden 'Skip to main content' link that becomes visible on focus. Applied it globally to `layouts/app.blade.php`.
