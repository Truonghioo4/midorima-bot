# Real-app report

Part of skill playwright (SKILL.md links here).

`## Real app <n> · commit <sha7> · PASS|FAIL|BLOCKED · <dd/mm HH:MM>` under the title of `.run/test[-<part>].md`
(n = 0, +1 per run): Step 0's `build: …`, browser and app tz; table `TC-n` ↔ steps ↔ **PASS** / **FAIL n/m** /
**could not run** / `NOISE?` ↔ time · build. Media, logs: `$TMPDIR`, deleted after; owner must see one → link.

- PASS when every clause of the expected is seen; partly seen → record the part seen.
- FAIL records `n/m`; a non-reproducing one-off goes in notes. Every FAIL: verbatim AC/spec line, expected and
  actual (read-back), reproduction steps, control case.
- Could not run: name the blocker (bot check, expired session, dead URL, build mismatch, missing infra, API only).
- Findings outside the TCs: labels per **check-grading**. Report only measured run counts and rates.
