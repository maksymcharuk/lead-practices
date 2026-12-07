---
name: dev-web-semantic-html-forms
description: Semantic HTML and form practices - headings, landmarks, native elements before ARIA, button vs link, images and alt text, labels, fieldset/legend, input types, autocomplete, validation and accessible error messages. Use when writing or reviewing markup, templates, JSX, forms, inputs, buttons or clickable elements.
---

# Semantic HTML and forms

## Structure
- [ ] One `<h1>` per page; heading levels don't skip; headings describe sections, not styling.
- [ ] Landmarks: `<header>`, `<nav>` (labelled if several), `<main>` (exactly one), `<aside>`, `<footer>`.
- [ ] Lists are `<ul>/<ol>`, tabular data is `<table>` with `<th scope>` and `<caption>`.
- [ ] Native first: `<button>`, `<a href>`, `<dialog>`, `<details>/<summary>`, `<select>`, `<input type=…>` before custom widgets.

## Interactive elements
- [ ] Actions are `<button type="button">`; navigation is `<a href>`. Never a clickable `<div>`/`<span>`.
- [ ] Buttons inside forms set `type` explicitly (default is `submit`).
- [ ] Icon-only controls have an accessible name (`aria-label` or visually-hidden text).
- [ ] `<img>` has `alt`: descriptive for content, `alt=""` for decorative. Set `width`/`height` to avoid layout shift.

## Forms
- [ ] Every control has a visible `<label for>` (placeholder is not a label).
- [ ] Related controls (radio groups, address) are in `<fieldset>` with `<legend>`.
- [ ] Correct `type` (`email`, `tel`, `url`, `number` only for quantities) and `inputmode`; `autocomplete` tokens (`email`, `given-name`, `current-password`, `one-time-code`…).
- [ ] Required fields marked in text, not only by colour or `*`.
- [ ] Errors: shown after blur or submit (not on first keystroke), next to the field, linked with `aria-describedby`, field gets `aria-invalid="true"`.
- [ ] On submit with errors: focus the first invalid field or an error summary that links to fields.
- [ ] Submit button stays enabled (disabled buttons hide why); prevent double submit by tracking pending state.
- [ ] Hints are linked with `aria-describedby` too; don't rely on `title`.
- [ ] Forms work with Enter to submit; `<form>` element used with a submit handler.
