---
title: A hidden sign-in form in the amazon.nl nav made a signed-in session read as signed out
date: 2026-12-11
category: integration-issues
module: amazon client (sign-in detection)
problem_type: integration_issue
component: service_layer
symptoms:
  - "`amazon-nl-mcp login` prints \"The nav still reads signed out\" although the window shows \"Hello, <name>\""
  - "`amazon-nl-mcp doctor` and amazon_session_status report signed_out on a profile that opens signed in"
  - /readyz answers 503 not_ready on a working login
root_cause: wrong_api
resolution_type: code_fix
severity: high
tags: [sign-in-detection, selectors, hidden-elements, playwright-visibility, is-signed-in, amazon-nav]
---

# A hidden sign-in form in the amazon.nl nav made a signed-in session read as signed out

## Problem
`AmazonClient.is_signed_in` returned False on a signed-in amazon.nl front page, so login, doctor,
`amazon_session_status`, `/readyz`, cart reads and searches all treated a working session as signed out.
The account itself was fine: the login window reopened already signed in.

## Symptoms
- `login` ended with "The nav still reads signed out. Nothing was saved" right after a successful sign-in.
- `doctor` reported `session state : signed_out`, while a headful `login` window showed "Hello, <name>".

## What Didn't Work
- **Assuming the sign-in had not stuck.** "Nothing was saved" and the signed_out state both pointed at the
  account or the "Blijf ingelogd" checkbox. Neither was the cause: the profile held a valid session.
- **Guessing which tell misread.** The first suspect was the generic `input[name='email'][type='email']`
  entry in `selectors.SIGN_IN_PAGE_MARKERS`, on the theory that a newsletter or flyout field matched. A
  per-marker count disproved it: that selector matched nothing. Reading the signals one by one, with a
  total count and a visible count for each marker, is what found the cause in one page load (below).

## Solution
Count the sign-in page markers only when an element is visible. `extract.any_visible` is
`extract.exists` with Playwright's `Locator.filter(visible=True)` before `count()`, and
`AmazonClient.is_signed_in` uses it for `S.SIGN_IN_PAGE_MARKERS`:

```python
# before
if "/ap/signin" in page.url or await X.exists(page, S.SIGN_IN_PAGE_MARKERS):
    return False
# after
if "/ap/signin" in page.url or await X.any_visible(page, S.SIGN_IN_PAGE_MARKERS):
    return False
```

Regression tests in `tests/test_client_flows.py::TestSessionStatus`:
`test_a_hidden_nav_signin_form_does_not_read_as_signed_out` (fixture `home_signed_in.html`) and
`test_a_visible_signin_form_still_reads_as_signed_out` (fixture `signin_form.html`, whose nav reads signed
in so that only the markers can report signed out). Measured: with `any_visible` reverted to `exists`
the hidden-form test fails; with the marker check removed the visible-form test fails.

The fix is on branch `fix/signin-hidden-nav-form`, unmerged as of this writing.

## Why This Works
`extract.exists` answers "does the DOM contain a match" (`locator(selector).count() > 0`), and
`count()` includes hidden elements. Observed on live amazon.nl on 2026-12-11, signed in: the front page
carried one `form[name='signIn']`, `form#ap_navbar_form` inside the nav, with **0 visible**. The other
three markers matched nothing; the account element was a `<div>` with no href, there was no
`data-nav-role="signin"`, and the greeting read "Hello, <name>" (not a signed-out marker). So the first
check in `is_signed_in` returned False and the greeting was never read.

A real sign-in page shows its form, so a visibility filter keeps that case. A sign-in page whose form is
not yet visible still reads signed out: it has no nav greeting, and `/ap/signin` is caught by the URL.

## Prevention
- **A marker that describes what the page shows needs a visibility test; a marker that describes what
  the page contains does not.** Amazon ships hidden copies of some forms in the nav. Before adding a
  selector to a list read with `X.exists`, ask whether a hidden copy of it would mean something different.
- **Deliberately not changed:** the bot-wall check (`AmazonClient._raise_if_blocked` reads
  `S.CAPTCHA_MARKERS` with `X.exists`). There, a false positive costs a backoff and a false negative walks
  the account into an automation check, so presence is the right test.
- **Rejected alternative:** excluding `#ap_navbar_form` by name in the selector. It fixes this page and
  breaks again on the next hidden copy under another id.
- **Diagnosing the next false signed_out:** load the front page from the same profile and print, per entry
  in `SIGN_IN_PAGE_MARKERS`, `locator(sel).count()` and the visible count, plus `data-nav-role`, the
  account element's tag and href, and the greeting text (mask the name). Compare that with each check in
  `is_signed_in`, in its order: the first check that disagrees with the visible page is the cause.
- A log field naming which check decided "signed out" would have shown this without a diagnostic; that is
  a proposed change to `is_signed_in`, not yet made.

## Related Issues
- `docs/runbook.md`, "The failure states" (`signed_out`) and "When Amazon changes the layout": as of this
  writing they attribute `signed_out` only to an expired or invalidated session and a stale selector; a
  selector matching a hidden element is a third cause they do not name.
