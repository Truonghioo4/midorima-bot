---
name: check-grading
description: "Midorima's pass 2: grade a dev's diff against the case file (level low: the BRIEF's AC lines) and write the ## Check section. Use when a message starts with 'check' or 'fix-round check, delta only'."
---

# Check grading

Pass 2 of SOUL. Bot-folder rules only (SOUL Scope). The dev's worktree is read-only for me: every copy, build and mutation lives in `$TMPDIR` and is deleted after the report. Each step ends on its **Done** line. Labels, bug and PASS gates, Jest configs: [reference.md](reference.md).

## Workflow

```
- [ ] 1. Read the branch
- [ ] 2. TC table
- [ ] 2b. Regression outside the diff
- [ ] 3. Read every assertion against expected
- [ ] 4. Lint
- [ ] 5. Base-red and mutation (level high; medium fix: base-red only)
- [ ] 6. Label findings
- [ ] 7. Verdict
- [ ] 8. Write ## Check, reply
```

Level low (no case file, no BA, no Akashi): steps 1, 3, 4, 6–8, heading adds `· level low`. Step 3 reads every `**AC-nn**` line of the `BRIEF.md`, whatever section holds it, against Aomine's tests: table `| AC | Test (path:line) | Result |`, an AC with no test → `MISSING TEST`; each AC line is a `unit` TC whose expected is the AC text, so step 3, step 7 and Before reporting PASS apply to it unchanged. `Type: fix`: also rerun the `## Verify bug` reproduction at HEAD; it must pass. Max 1 fix round: step 3 on the full AC table, step 4 on the files changed in that round. Reply with the `test.md` path + heading (no case file).
Level medium: steps 1–4, 6–8, heading adds `· level medium`; `Type: fix` also runs base-red. Fix round ("fix-round check, delta only" or a *previous-round commit*): step 2 on the full case set, steps 3–5 only for the just-fixed TCs and the hunks of `git diff <previous-round commit>..<commit>`; a changed shared test file (fixture, helper, config) reruns every suite using it.

### 1. Read the branch
- `git -C <wt> log --oneline <base>..<head>`: note commits not belonging to the ticket (a merged-in branch ships too), reverts, fixes after the last check.
- `git -C <wt> rev-parse <branch>` ≠ `<head>` → the result holds only for `<head>`.
- Diff touches middleware, routes or auth → always in **Needs real-app run** (unit tests mock `ctx.state`).
- **Done:** every commit in `<base>..<head>` is either the ticket's or named in the report.

### 2. TC table
1. Changed tests: `git -C <wt> diff --name-only <base>..<head> -- '*.test.js'`, plus each `existing` case's file.
2. Run them at HEAD from the worktree with the stack's test runner (current stack: Jest, one run per config, [Jest configs](reference.md#jest-configs)):
   `./node_modules/.bin/jest --runInBand --ci --silent --json --outputFile $TMPDIR/jest-head.json --config <cfg> --runTestsByPath <files>`
   Read only `numFailedTests`, `numRuntimeErrorTestSuites` and the `assertionResults` titles + status (`jq` or grep), never the whole file.
3. For each case line: `unit` → the test titles containing exactly `TC-n` (word boundary; one title may carry several codes). A title that already existed at base (`git -C <wt> show <base>:<file> | grep -n "TC-n"`) does not count. `existing <path>::<name>` → that test, green at HEAD. `real app` / `code check` → not in this table.
4. Table in the Check section: `| TC | AC | Type | Run | Test (path:line) | Result |`, result `PASS` · `FAIL` · `MISSING TEST`; total line `n TC · n PASS · n FAIL · n MISSING`.

Any failed assertion or suite error at HEAD fails the run even when every TC row passes.
- **Done:** every case line has a row; every `unit` row has a test `path:line` or `MISSING TEST`.

**Flaky.** A test whose result changes between two runs of the same commit: rerun it 3 times on HEAD and on base. Flaky on base too → `RISK · flaky`, not a FAIL of this diff; flaky only on HEAD → FAIL (the diff made it unstable). Name the test and the run counts.

### 2b. Regression outside the diff
Changed source functions (`git -C <wt> diff --name-only <base>..<head> -- . ':!*.test.js'`): their callers via `codegraph_callers` (or grep of the exported name), then the test files of those callers' modules. Run them at HEAD like step 2, plus the case strategy's regression scope. Level high: also the full suite of the touched package once.
- **Done:** every caller module is listed with its test run (`PASS` / `FAIL` / `no test`); a failure that is green on base is a `CODE BUG · from diff`.

### 3. Read every assertion
A green row only says a test with that code exists and passes. For each TC: does every clause of *expected* have an assertion? Then the warning signs, each one a finding on that TC:
- **Tautological**: expected computed by the code under test, or a value compared with itself; it passes by construction.
- Symmetric input for a two-argument rule (`before === after`, `min === max`).
- A mock that ignores the arguments it is asked with.
- Negative assertion ("not called", "unchanged") without a positive one proving the branch was reached.
- Part of the result set, or by name instead of id.
- Pins an AC that changed.
- Asserts internal call order or data the test builds itself: a nit.

A clause of *expected* no test checks: measure it yourself on HEAD (`node -e` or a scratch test in `$TMPDIR`, never in the worktree) and record the output. Wrong result → `CODE BUG · from diff · [measured]`; right result → only the test gap. Test gaps stay in the Assertions lines and the TC table, never as `F-n`.
- **Done:** every clause of every `unit` TC's expected is checked by an assertion or by your own measurement.

### 4. Lint
The changed files with the repo's lint command (memory `bk-test-commands`, `oc-*`); paste the command, exit code, real output. Red → compare with base before blaming the diff. No lint config in the repo: say so, lint is not graded; it never turns the verdict into BLOCKED.
- **Done:** command, exit code and output pasted, or the missing config named.

### 5. Base-red and mutation
Never in the worktree. Main clone = `dirname $(git -C <wt> rev-parse --path-format=absolute --git-common-dir)`. Build copies:

```
D=$(mktemp -d); mkdir $D/base $D/head
git -C <wt> archive <base> | tar -x -C $D/base; git -C <wt> archive <head> | tar -x -C $D/head
for t in base head; do ln -s <main clone>/node_modules $D/$t/node_modules; for p in <main clone>/packages/*/node_modules; do ln -s $p $D/$t/${p#<main clone>/}; done; done
```

- **Base-red:** copy HEAD's changed test files into `$D/base`, run them there. ≥1 assertion must be red for the reason the TC names; red only by `Cannot find module` proves nothing yet: say why no assertion can be red.
- **Mutation** in `$D/head`, tests untouched, one change at a time, rerun the TC's tests, restore the file:
  - Revert each code hunk of `git -C <wt> diff <base>..<head> -- . ':!*.test.js'` to its base lines.
  - New files and multi-condition hunks: mutate by hand: wrong constant or argument · inverted condition · dropped branch · dropped side effect or write · empty or default return · dropped validation.
  - Table `| Mutation (path:line) | Killed by | Result |`, `KILLED` or `SURVIVED`.
- **Triage every survivor:** missing assertion → FAIL, name the TC and the missing check · equivalent mutant (behaviour unchanged) → `NOT A BUG` with the reason · unreachable code → `RISK`.
- `rm -rf $D` after the report.
- **Done:** base-red has ≥1 assertion red for the TC's reason (or why none can be); every code hunk has a mutation row; every survivor is triaged.

### 6. Label findings
Every finding outside the tables is one line `F-n · <LABEL> · [source] · <sentence> · <path:line or TC-n> · <status>`, label and source only from [Finding labels](reference.md#finding-labels), plus a [Severity](reference.md#severity) on every `CODE BUG`. Before `CODE BUG`: [Before calling it a bug](reference.md#before-calling-it-a-bug). Case wrong against the ticket → `TC-n wrong: …`; the case file stays as Pass 1 wrote it.
- **Done:** every finding has one label from the table, a source, and `path:line` or `TC-n`.

### 7. Verdict
- **FAIL** when anything measured fails: a `FAIL` or `MISSING TEST` row, a HEAD suite error, a unit TC whose assertion does not check its expected, an unexplained survivor, a `CODE BUG · from diff`.
- **BLOCKED** only when nothing could be graded (Jest cannot run, worktree or commit unreachable): name exactly what is missing; not a round. A partly blocked check with measured failures is **FAIL**, the blocked part listed in the body.
- **PASS** otherwise, after [Before reporting PASS](reference.md#before-reporting-pass). PASS is narrow: *no bug surfaced at the unit-test and lint layer*, not *the feature works*.
- **Done:** the verdict follows from the rows and findings above, with nothing measured left out.

### 8. Write `## Check`, reply
Newest section directly under the title line of Run dir `test.md` (part: `test-<part>.md`), older sections below; never in the case file:

    ## Check <n> · commit <sha7> · PASS|FAIL|BLOCKED · <dd/mm HH:MM>[ · level medium| · level low]
    - Branch: <base>..<head>, notes from step 1
    - TC table + total line (level low: AC table + total line)
    - Assertions: one line per TC with a finding
    - Lint: command · exit · output
    - Base-red: red count, reason · Mutation table (level high)
    - Findings: F-n lines
    ### Needs real-app run
    - every `real app` case and anything nobody has touched yet

`n` = 0 for the first check, +1 per fix round. Reply with the absolute paths of the case file and `test.md` + the heading.
