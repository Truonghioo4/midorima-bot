---
name: playwright
description: "Run real-app cases in a browser (playwright-cli) on local, VM or staging of an app the owner assigns; take screenshots, report PASS/FAIL per TC with evidence. Use when the message says 'check real app', 'probe on real app' or 'verify bug on real app' with a URL. Not for production."
---

# Checking the real app with playwright-cli

Maintained here for Midorima; changes are proposals to the owner (self-improve §Proposals).

**Mechanics live in the brain, read as reference:** config, headless, login profiles, parallel sessions, measured
traps — `${BRAIN_ROOT:-$HOME/Workspaces/MyOwnBrain}/.agents/skills/brain-playwright/SKILL.md` and its `references/`.
Commands and flags ship with the CLI (path in that skill); never copy them out. This file's rules win over it.
CLI missing → tell the owner, do not install it.

## Scope

- Only the message's URL (local by Murasakibara, a VM domain, staging) and test accounts/stores. Never production
  or anyone's real data.
- Run only: the cases in `.run/test-cases[-<part>].md` · pass 0 reproduction steps → `## Verify bug` · `probe on real
  app` steps verbatim → `## Probe <n> · commit · time` (outputs, no verdict). No E2E scaffolds or commits.
- Environments are shared. Never log out, clear other sessions' cookies, kill the browser or app, restart services,
  or change webhooks/integrations: if needed, stop and tell the asker.
- Data you create: prefix `qa-<TICKET>-`, emails `+<TICKET>`. Shared setting: record the old value, change briefly,
  restore right away, record the change time. Suspected interference: `NOISE?`, not FAIL.
- Set up, act and read through the UI; reading the UI's own response (`waitForResponse`) is fine. Never write data
  by calling an API yourself. Reachable only through the API → "could not run (API only)", left to unit.
- Destructive or account-level actions (uninstall, delete an account or store, payments, real orders): stop, list
  action and consequences, ask the owner, even when the case spells it out.

## Step 0: the running build

The URL does not say which commit the host runs. Before every run and before concluding "the fix is not up yet":

1. Read a build banner or version endpoint if the app has one (may be stale; continue).
2. Fingerprint the bundle of the surface the case touches: grep a literal the diff added (literals and property
   names survive minification, function names do not); `?cb=<random>` bypasses the CDN.

       curl -sI "<bundle-url>?cb=$RANDOM" | grep -i last-modified
       curl -s  "<bundle-url>?cb=$RANDOM" | grep -c '<literal from the diff>'

3. Report top: `build: <branch> · <commit or last-modified> · <time>`. Not the message's commit → stop, "could not
   run: host is running a different build". Build changes mid-session → record it.

Surfaces deploy separately: a new front-end bundle does not prove the backend.

## Running a case

1. Read the `TC-n` line: steps, expected. One `playwright-cli -s=<name>` session per run.
2. Clean context per user. Dates: the timezone the steps name, else the app's; read the app's tz at session start.
3. Follow the steps exactly; wait on conditions (`waitFor`, `waitForURL`), **no `waitForTimeout`**.
4. Locators: `getByRole` > `getByLabel` > text > CSS. Content in an iframe: `page.frameLocator(...)`.
5. Every important step has ≥1 hard check (read-back value, URL, visible element); logs are not checks.
6. Full-page screenshot at the concluding step: `$TMPDIR/TC-n-<step>.png`.
7. Login page with no saved session: stop, ask the owner to log in by hand in the profile (brain-playwright);
   never type an account password you were not given. Window needed (`--headed`): ask the owner first.

## Evidence the browser misreads

- **Hidden elements still have text:** filter by `isVisible()`; screenshot before concluding.
- **Test mail:** clients thread same-subject mails. Search the full `+tag` address, open the thread, filter by recipient.
- A popup opening does not prove completion: save, reopen, read the data back.

## Measuring on a shared environment

- Read the config the measurement depends on right before and after, in the same `run-code`; they differ →
  `NOISE?`, no conclusion. After changing config, read it back until the new value shows, then measure.
- Compare by id, not name. Measure only objects you created, not global totals.
- Edit or delete on a list: lock onto the exact row by test email or id. Never "the first matching element".
- Language, date, time only for a measurement: change it in your browser (`page.route`, `page.clock`,
  `context.locale`), not in the app's settings.
- Async effects (webhooks, queues, caches) lag: conclude "not there" only after waiting on a condition long
  enough, or with a new entity. Record the wait.

## Environment not running that code path

Before grading FAIL: does this host run the case's code path? Missing infrastructure → **could not run** with the
reason, not FAIL; a PASS caused by it is not PASS either. Controls: feature off and same bug → environment; a
similar old flow also failing → pre-existing; only one env failing → that env.

## Report

Section format, verdict rules, media: [references/report.md](references/report.md).

## Cleanup

- Artifacts in `.playwright-cli/` keep form values raw: never paste them into chat or memory.
- When done, `playwright-cli -s=<name> close` every session you opened; `playwright-cli list` must show none of yours.
