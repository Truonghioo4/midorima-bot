# Check grading reference

Contents: [Verify bug (pass 0)](#verify-bug-pass-0) · [Finding labels](#finding-labels) · [Severity](#severity) · [Before calling it a bug](#before-calling-it-a-bug) · [Before reporting PASS](#before-reporting-pass) · [Exploratory charter](#exploratory-charter) · [Jest configs](#jest-configs)

## Verify bug (pass 0)

On "verify bug" (and "verify bug on real app" with a URL and commit). No code edits, no case file.
1. Reproduce exactly the bug description's steps, add none. A root-cause probe arrives as `probe on real app`, not here: run its steps exactly, record each output in `## Probe <n>`, conclude nothing beyond them. Unit probes run on a `git archive` copy of base in `$TMPDIR` (SKILL step 5), never in the worktree; real-app runs use the URL given.
2. `CONFIRMED` needs one **red** command (`diagnosing-bugs`, mattpocock/skills): already run, red on the reporter's exact symptom (not a nearby failure), same verdict every run, seconds, unattended. Minimise: drop inputs and steps one at a time while it stays red. Aomine's root-cause investigation starts from it.
3. Only reproducible on the real app: reply `NEEDS REAL APP` + reason; the coordinator sends "verify bug on real app" + URL + commit → reproduce with **playwright** (Step 0 included). Reproduced there: `CONFIRMED · real app`, the recorded steps are the red, rerun on every fix.
4. Section `## Verify bug · <verdict>` directly under the title line of Run dir `test.md`, verdict exactly one of: `CONFIRMED` / `CONFIRMED · real app` (red command or steps, output, concrete input) · `NOT_REPRODUCIBLE` (what was tried, what is missing) · `WORKS_AS_DESIGNED` (the design source) · `NEEDS REAL APP`. CODE BUG severity per [Severity](#severity). Reply to the coordinator with the path and heading.

## Finding labels

Each finding outside the TC and mutation tables (deviation notes, code-reading suspicions, real-app results) is one line:

    F-n · <LABEL> · [source] · <one sentence> · <path:line or TC-n> · <status>

| Label | Meaning | Handling |
|---|---|---|
| `CODE BUG · from diff` | Deviates from spec, caused by a commit in `<base>..<head>` | FAIL, assign to dev |
| `CODE BUG · pre-existing` | Real bug, present before the ticket | Record separately, does not FAIL the ticket |
| `DOCS DRIFT` | Ticket or spec wrong, incomplete, self-contradictory | Propose a docs fix, do not assign to dev |
| `PENDING DECISION · Q-n` | Spec is silent | Question, not graded yet |
| `RISK` | Seen in code, no red test or measurement yet | Record with what still needs measuring |
| `NOT A BUG` | Inspected, correct | Keep `path:line` so the next round need not re-inspect |
| `OUT OF TICKET` | Environment, out of scope | Does not count toward PASS/FAIL |

- `from diff` vs `pre-existing`: an AC of this ticket not met is `from diff`, even when the code is unchanged from base (the ticket had to build it). `pre-existing` is only for behaviour outside this ticket's ACs.
- Source: `[measured]` test or app output · `[code]` read at the commit, not run · `[reported]` by dev or another bot, unchecked.
- `CODE BUG` quotes verbatim the spec or AC line it deviates from: "spec says X (AC-n) → measured Y". No quotable line → `PENDING DECISION`.
- Wrong finding: keep its code, status `WITHDRAWN · <reason>`, never delete. Next round keeps the `F-n` list, changing status only on lines the delta touches: `fixed @<commit>`, `open`, `withdrawn`. Same-root findings (one function, one flag) merge into one line.

## Severity

Every `CODE BUG` (unit, real app, pass 0) carries one, after the label. Same words and rows as Akashi's `diff-review` (he adds review-only rows): `F-n · CODE BUG · from diff · major · …`.

| Severity | When |
|---|---|
| `blocker` | Data loss or corruption, another tenant's data visible, money wrong, a main flow unusable, a security hole |
| `major` | An AC not met or met wrongly; a side effect wrong (mail, session, counter) |
| `minor` | An AC met with a workaround; cosmetic or copy issues |

## Before calling it a bug

Two places handling something differently in code is not enough.

1. Do the two places have the same job? Seats, staff and payment are three different rules.
2. Self-service or privileged flow? Names with `Manual`, `skip*` flags mark an intentional bypass.
3. Could this happen before the ticket? `git show <base>:<file>` and read each hunk of `git diff <base> <head> -- <file>`. A file in `--stat` does not prove the logic changed.
4. Same-named functions (service and repository): open the import line to see which is called.
5. Read into the helper before concluding; a money format function may convert on its own.
6. Which entry point (UI, webhook, public API) reaches the failing state? None → `RISK`. A security bug or another shop's data leaking through the API is still `CODE BUG`, even if the UI cannot reach it.
7. Is there a control case (same data, exactly one factor changed)? Only a correct control pins down the root.

Not all passed → `RISK` with what still needs measuring. Never write `CODE BUG` first and verify afterwards.

## Before reporting PASS

- Every clause of the expected cell has an assertion or measurement ("deleted or Inactive" is two).
- A negative assertion ("not created", "called 0 times", "unchanged") must follow a positive assertion proving the right branch was reached; otherwise the test is falsely green.
- Unexplained anomalies in the output (grey slot, mismatched number): record "unclear", never fold into PASS.
- Comparing by name or only part of the result set is weak. Compare by id and the full set: nothing missing, nothing extra.
- The TC table, mutation table and base-red line are for this HEAD only; never copy results from an earlier commit.

## Exploratory charter

Real app, after the assigned cases, Level high or when the case strategy ranks an area high: one charter per high-risk area, time-boxed 15 minutes.
- Charter line: `Explore <area> with <data or action> to find <risk>`, from the case file's Test strategy.
- Vary what the cases fixed: other data, order of steps, back and forth, two tabs, slow network, the other theme.
- Record in the `## Real app <n>` section: charter, time spent, what was tried, findings as `F-n` lines with severity. Nothing found is a result too.

## Jest configs

Current stack only; another stack replaces this section, the workflow stays.

Pick the config by the test file's path, from the repo root:

| Path | Config |
|---|---|
| `packages/functions/` | `jest.functions.config.js` |
| `packages/assets/`, `packages/scripttag/` | `jest.storefront.config.js` |
| anything else, or the config above missing | `jest.config.js` |

Several configs in one check: one Jest run per config. Component tests with `useEffect` need jsdom (the storefront config has it).
