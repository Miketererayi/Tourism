## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.
## 2026-06-25 - Textarea Accessibility
**Learning:** Found a pattern where form inputs (like textareas for messages) rely exclusively on placeholders for context instead of explicit labels or `aria-label` attributes. Since placeholders are often ignored by screen readers or vanish when text is entered, this makes forms inaccessible to visually impaired users.
**Action:** Always ensure that form elements without visible `<label>` elements have descriptive `aria-label` attributes for proper screen reader support.
