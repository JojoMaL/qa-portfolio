# BUG-001: Login fields have no autocomplete attribute

| | |
|---|---|
| Reported | December 12, 2026 |
| Application | https://the-internet.herokuapp.com/login |
| Area | Login form |
| Type | Accessibility / usability |
| Severity | Low |
| Priority | Low |

## Summary

The Username and Password inputs on the login page have no `autocomplete` attribute, so the browser and password managers get no hint about what the fields are for.

## Steps to reproduce

1. Open https://the-internet.herokuapp.com/login
2. Right-click the Username field and choose Inspect.
3. Repeat for the Password field.

## Expected result

The Username input has `autocomplete="username"` and the Password input has `autocomplete="current-password"`, which is what WCAG 2.1 SC 1.3.5 (Identify Input Purpose) asks for on a login form.

## Actual result

Neither input has an `autocomplete` attribute. The Username input is a plain text input named `username`. The Password input is a password input named `password`.

## Impact

Password managers cannot reliably offer to fill or save the credentials, so a user with a long password types it by hand every time. Assistive technology also gets no programmatic hint about the purpose of each field.

## Evidence

Page source of https://the-internet.herokuapp.com/login, checked December 12, 2026: both input tags are served without an `autocomplete` attribute.

## Suggested fix

Add `autocomplete="username"` to the Username input and `autocomplete="current-password"` to the Password input.

---

## Template

Copy this file for a new bug and fill in:

- **Title**: BUG-00X, then what is wrong in one line.
- **Reported / Application / Area / Type / Severity / Priority**
- **Summary**: one or two sentences.
- **Steps to reproduce**: numbered, exact enough that someone else gets the same result.
- **Expected result**: what should happen.
- **Actual result**: what does happen.
- **Impact**: who is affected and how bad it is for them.
- **Evidence**: screenshot, page source, log line, date, environment.
- **Suggested fix**: optional.
