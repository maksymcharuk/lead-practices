---
name: dev-a11y-wcag-keyboard-aria
description: Accessibility practices to WCAG 2.2 AA - keyboard operability, focus management for dialogs and route changes, the rules of ARIA, APG widget patterns (menu button, listbox, combobox, tabs, dialog), live regions, contrast, reduced motion, and automated plus manual testing. Use when building or reviewing any UI component, custom widget, modal, menu, notification, or when accessibility, screen readers or WCAG are mentioned.
---

# Accessibility (WCAG 2.2 AA)

## Keyboard
- [ ] Everything interactive is reachable with Tab and operable with Enter/Space (and arrows inside composite widgets).
- [ ] Visible focus indicator on every focusable element (`:focus-visible`, ≥ 3:1 contrast); never `outline: none` without a replacement.
- [ ] Focus not obscured by sticky headers/cookie banners (WCAG 2.4.11).
- [ ] Tab order follows visual order; no positive `tabindex`.
- [ ] Composite widgets (toolbar, tabs, listbox, grid) use one tab stop + arrow keys (roving `tabindex` or `aria-activedescendant`).

## Focus management
- [ ] Dialog: move focus inside on open, trap Tab, close on Escape, return focus to the trigger on close. Prefer native `<dialog>` with `showModal()`.
- [ ] Route change in an SPA: move focus to the new page's `<h1>` (or main) and update `document.title`.
- [ ] Removing the focused element (delete row): move focus to a sensible neighbour.

## ARIA rules
1. Use native HTML when it exists. 2. Don't change native semantics (`<h2 role="tab">`). 3. All ARIA controls must be keyboard-operable. 4. Don't hide focusable elements with `aria-hidden`. 5. Every interactive element has an accessible name.
- [ ] Follow the WAI-ARIA Authoring Practices (APG) pattern exactly for custom widgets; don't mix patterns (e.g. `aria-selected` belongs to tabs/listbox options, not to `menuitem`).
- [ ] States reflect reality: `aria-expanded`, `aria-pressed`, `aria-checked`, `aria-current="page"`, `aria-invalid`.

## Announcements
- [ ] Async results (search count, saved, errors) announced via a live region present in the DOM before content changes: `role="status"` (polite) or `role="alert"` (assertive, errors only).
- [ ] Don't announce every keystroke; debounce.

## Visual
- [ ] Text contrast ≥ 4.5:1 (3:1 for large text); UI components and focus rings ≥ 3:1.
- [ ] Colour is never the only signal (errors have text/icon).
- [ ] Target size ≥ 24×24 CSS px (WCAG 2.5.8).
- [ ] Respect `prefers-reduced-motion`; nothing flashes > 3 times/s.
- [ ] Content reflows at 320 px and 200% zoom; text spacing overrides don't break layout.

## Testing (in Definition of Done)
- [ ] Automated: axe (jest-axe/vitest-axe, `@axe-core/playwright`) in CI on key pages — catches ~30-40%, not a pass certificate.
- [ ] Manual: keyboard-only walk-through; screen reader spot-check (NVDA+Firefox/Chrome, VoiceOver+Safari); zoom 200%.
- [ ] Component tests query by role and name (`getByRole('button', { name: 'Save' })`) — this tests a11y for free.
