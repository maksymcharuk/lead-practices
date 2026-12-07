---
name: lead-code-review
description: Reviewing code as a lead - what to look for in priority order (correctness, security, data loss, leaks and races, accessibility, design, tests, readability), ranking findings as blocker/should-fix/nit, and writing respectful, actionable comments. Use when reviewing a pull request or diff, giving feedback on someone's code, or doing a code-review exercise.
---

# Code review

## Order of attention
1. **Does it do the right thing?** Read the ticket/PR description first; check behaviour against acceptance criteria and edge cases.
2. **Blockers**: security (XSS, sanitiser bypasses, injection, secrets, auth checks), data loss/corruption, resource leaks (unsubscribed streams, intervals, listeners), race conditions (stale responses overwriting new), crashes on realistic input, broken accessibility of core flows, breaking API changes.
3. **Should fix**: missing loading/error/empty states, wrong layer (HTTP in components), weak types (`any`), missing tests for new logic, performance traps (work in templates, no list keys/track, N+1 requests), mutating inputs/props.
4. **Nits**: naming, style the linter doesn't catch, small simplifications. Mark them as such — or skip.
5. **Good things**: call out what's done well.

Ranking matters as much as finding: never let nits bury a blocker, never block on a nit.

## Comment shape
`<label>: <what> — <why it matters, concretely> — <suggested fix> — <offer>`
Labels: `blocker:` · `should-fix:` · `suggestion:` · `question:` · `nit:` · `praise:`
Example:
> blocker: `bypassSecurityTrustHtml` on `bio` turns off XSS protection for user-controlled content, so a bio with `<img onerror=…>` runs script for every viewer. Could we render the highlight with a pipe that returns text segments instead? Happy to pair on it.

## Habits
- [ ] Review within the team SLA; small PRs get fast reviews — ask for splits on > ~400 lines.
- [ ] Ask questions when unsure ("What happens if the request fails?") rather than asserting.
- [ ] Comment on the code, not the person; "we" over "you".
- [ ] Move long debates to a call, then summarise the outcome in the PR.
- [ ] Recurring comments become lint rules, docs or a team convention (see `lead-team-standards`).
- [ ] Approve with minor comments when trust exists; don't hold PRs hostage for preferences.

## Summary comment template
```
Overall: <one line — e.g. solid approach; 2 blockers before merge>
Blockers: 1) … 2) …
Should fix: …
Nits/optional: …
Nice: …
```
