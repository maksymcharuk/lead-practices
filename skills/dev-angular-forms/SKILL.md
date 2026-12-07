---
name: dev-angular-forms
description: Angular forms practices - reactive vs template-driven, strictly typed forms with NonNullableFormBuilder, when to show errors, sync/cross-field/async validators, FormArray for dynamic forms, ControlValueAccessor for custom controls, accessible errors, signal forms direction, and testing forms. Use when building or reviewing any Angular form, validator or custom form control.
---

# Angular forms

- [ ] Reactive forms for anything non-trivial; template-driven only for tiny forms. (Signal forms are the emerging direction — use only if the team accepts experimental APIs.)
- [ ] Strictly typed: `inject(NonNullableFormBuilder)`; no `UntypedFormGroup`; derive the submit DTO type from the form value.
- [ ] Show errors when `touched || submitted` (track a `submitted` flag), not on pristine fields.
- [ ] On invalid submit: `markAllAsTouched()`, focus the first invalid control, don't send the request.
- [ ] Pending state disables double submit (track `saving` signal; keep the button enabled for screen-reader clarity but ignore repeats, or use `exhaustMap`).
- [ ] Validators are pure functions in a `validators.ts`; cross-field validators on the group (`passwordsMatch`), with the error shown next to the relevant field.
- [ ] Async validators debounce (`timer(300).pipe(switchMap(...))`), set `updateOn: 'blur'` where suitable, and handle API errors as "unknown" not "invalid".
- [ ] Server validation errors (422) mapped back onto controls with `setErrors`.
- [ ] Dynamic lists via `FormArray` with typed item factory; `track` by a stable id.
- [ ] Custom inputs implement `ControlValueAccessor` (+ `Validator` if they validate) so they work with `formControlName`, disabled state and touched.
- [ ] Accessibility: `<label for>`, `aria-invalid`, `aria-describedby` pointing to the error/hint id, error text in a stable container (see `dev-web-semantic-html-forms`).
- [ ] Error messages centralised (error key → message map / component), not duplicated in templates.
- [ ] Tests: validators unit-tested as functions; form components tested through the DOM (type, blur, submit, see error) with Testing Library or harnesses.
