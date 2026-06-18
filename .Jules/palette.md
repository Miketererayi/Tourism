## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.

## 2024-11-20 - Ensure Inputs Relying on Placeholders Have ARIA Labels
**Learning:** Inputs that rely solely on `placeholder` attributes without an explicit visible `<label>` element (often seen in single-field forms like search bars or newsletter signups) are not fully accessible to screen readers, as the placeholder does not adequately replace a label.
**Action:** Always add an `aria-label` attribute to input fields that do not have an associated `<label>` tag to ensure screen reader users understand the field's purpose.
