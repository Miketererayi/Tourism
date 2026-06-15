## 2024-05-15 - Add Keyboard Focus Styles
**Learning:** Found that many interactive elements (buttons, links) lack proper `focus-visible` styles, making keyboard navigation difficult and inaccessible. Relying only on `hover` or default browser focus is insufficient for a polished, accessible app.
**Action:** Adding global `focus-visible` styles in `app.css` to ensure consistent and clear keyboard focus rings across all interactive elements.

## 2024-05-16 - Enhance Form Accessibility
**Learning:** Found that relying solely on HTML validation attributes (like `required`) without clear visual indicators (`*` or placeholder text) and missing `aria-label` attributes on label-less inputs degrades accessibility. Screen readers rely on semantic attributes, while sighted users require visual cues.
**Action:** Updated contact forms and search inputs across the application to consistently include visual required indicators and explicit `aria-label` attributes where visible labels were omitted for design purposes.
