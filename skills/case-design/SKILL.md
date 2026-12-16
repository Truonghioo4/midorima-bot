---
name: case-design
description: "Midorima's pass 1: design and write the case file before code. Use when a message starts with 'review spec', 'write cases' or 'rebuild case mapping'."
---

# Case design

Pass 1 of SOUL. Bot-folder rules only (SOUL Scope). Details and examples: [reference.md](reference.md). The workflow is done when Coverage prints nothing and every item below holds:

- Every AC has ≥1 case, or is named with the reason; every AC with an error branch has an error case; every AC with shop data has a cross-shop case.
- Every case names the code change that turns it red.
- `## Case sources checked` has one line per source.
- Every open question is a `Q-n` with its consequences.

## Workflow

Copy this checklist into your working notes and tick it:

```
- [ ] 1. Read the spec or part file and the latest decisions; note spec path + edit date at the top of the case file
- [ ] 2. Read enough code: which cases can be unit, existing tests, every entry point
- [ ] 3. Write ## Test strategy at the top of the case file
- [ ] 3b. Pick techniques per rule shape (table below)
- [ ] 4. Keep only necessary cases
- [ ] 5. Walk the ten often-missed sources; end the file with ## Case sources checked
- [ ] 6. Spec silent or contradictory → Q-n
- [ ] 7. Write case lines
- [ ] 8. Check coverage by hand until complete
- [ ] 9. Reply
```

1. Expectations come from ticket, spec, latest decision, never from the code: [Where expectations come from](reference.md#where-expectations-come-from).
2. Code only shows which cases can be unit, where they go, which entry points exist. `.codegraph/` → `codegraph_callers` on the rule's function, else grep its name.
3. **Test strategy**, first section of the case file, five lines: risk areas ranked high / medium / low with the reason (money, other shops' data, irreversible side effects, entry points the ticket does not mention rank high) · layer per area (unit, real app, code check) · regression scope: callers and modules touched outside the ACs (`codegraph_callers` or grep) · non-functional checks that apply ([Often-missed case sources](reference.md#often-missed-case-sources) item 10) · deliberately not tested, with the reason. High-risk areas get the deepest techniques; low-risk ones one case each.
3b. Techniques (ISTQB), applied only to the behaviour the ticket changes:

   | Rule shape | Technique |
   |---|---|
   | Input with ranges or formats | Equivalence partitions (valid **and** invalid), then boundaries on ordered ones: min, min±1, max, max±1 |
   | ≥2 conditions deciding one outcome | Decision table, one case per rule; an unanswered cell is a `Q-n` |
   | Entity with a lifecycle | State transitions incl. forbidden ones |
   | Several flags or settings combined | Pairwise; promote the risky pairs to their own case |
   | Everything, afterwards | Often-missed sources (step 5) |

   Invalid partitions are half the work: an AC with an error branch has ≥1 error case; an AC with shop data has a case where another shop cannot see it.
4. Every case passes [Necessary cases](reference.md#necessary-cases): name the code change that turns it red, and no other case goes red for exactly that change.
5. [Often-missed case sources](reference.md#often-missed-case-sources): one line per item in `## Case sources checked`: TCs chosen, or "not touched because …".
6. [Q-n questions](reference.md#q-n-questions). Every case whose expected rests on something the spec does not state (a boundary, a rounding rule, an input type) gets a `Q-n` and starts its expected cell with `[ASSUME-Qn]`; `## Spec gaps` says "none" only when no case assumes anything. A `## Spec review` already in `test.md`: reuse its `Q-n` numbers.
7. Case lines, below. Bug-fix tickets: [Bug-fix tickets](reference.md#bug-fix-tickets).
8. Coverage, below.
9. Reply with the absolute case file path, counts per run mode (`unit` / `real app` / `code check` / `existing`), which partitions, rules and transitions are covered, and the open `Q-n`.

Out-of-scope risk goes in an **Out of scope** section, never in cases.

## Case lines

Write `test-cases.md` in Run dir (part: `test-cases-<part>.md` from the part file; open the SRS only at the section the part file points to). One case per line, nothing else starts with `TC-n ·` or `| TC-n |`:

    TC-n · AC-nn · happy|edge|error|permission · steps · expected · unit | real app | code check | existing <path>::<test name>

- `TC-n` unique across the whole ticket, never reused (part 2 continues after part 1's last code); the dev names the test with exactly that code (`it('TC-3 …')`); `TC-3b` is not a code.
- `AC-nn` copied exactly from the spec (`AC-01` ≠ `AC-1`); no spec → drop it. Type is only the four words; new labels go in the expected cell.
- `existing <path>::<test name>` (path from repo root): the behaviour already has a test; the dev does not rewrite it.
- Placement: blank, or the module's existing test file; the dev chooses.
- Constant: expected = behaviour at the boundary with spec numbers ("the 20th mail of the day sends, the 21st is blocked `daily_capped`"); one `unit` case.
- Copy: expected = input → sentence pair; steps name the component or helper producing it.
- `code check`: I read code and diff during the check and record `path:line`.

## Coverage

By hand, after writing (replaces the old script):

```
grep -oE '^\s*[-*|]?\s*\**AC-[0-9]+' <spec or part> | grep -oE 'AC-[0-9]+' | sort -u > $TMPDIR/ac.txt
grep -E '^\s*[-|]?\s*TC-[0-9]+\s*[·|]' <case file> | grep -oE 'AC-[0-9]+' | sort -u > $TMPDIR/ac-in-cases.txt
comm -23 $TMPDIR/ac.txt $TMPDIR/ac-in-cases.txt   # ACs without a TC: must be empty or named
comm -13 $TMPDIR/ac.txt $TMPDIR/ac-in-cases.txt   # TCs pointing to an unknown AC: must be empty
grep -oE '^\s*[-|]?\s*TC-[0-9]+' <case file> | sort | uniq -d   # duplicate TC codes: must be empty
```

Struck-out ACs (`~~AC-12~~`) are not counted. An AC that cannot have a case is named in the reply with the reason. Delete the temp files after.

## Rebuild case mapping

Docs change while a part is coded: record drift in a **Docs drift** section at the end of the case file, do not remap per docs version. On "rebuild case mapping" with the new spec SHA-256: remap once per part; dropped cases move to `## No longer applicable` as `- Dropped per spec <date>: TC-n …`, codes never reused; rerun Coverage.

## Review spec

On "review spec" (before the spec gate, from the coordinator, the owner, or Momoi on owner-direct work): read the spec or part file only, write nothing in the repo. For each AC check it is **testable**:
- Expected is observable (returned value, written doc, shown sentence, sent request) with concrete numbers, not "works", "fast", "correct".
- Error branch and permission (another shop) are stated where the rule has them.
- Boundaries named for every numeric rule; every cell of a multi-condition rule decided.
- The often-missed sources the ticket touches (old data, every entry point, config change mid-flow, timezone, money) are covered or listed as out of scope.

Write `## Spec review · <dd/mm HH:MM>` directly under the title line of Run dir `test.md` (older sections below): one line per gap `AC-nn · gap · proposed wording or Q-n`, then new `Q-n` in the reference format. Reply with the path, the number of gaps and the `Q-n` that block grading. No `Run dir:` in the request: put the same section in the reply instead of `test.md`. Done when every AC has a line: `testable` or its gap.

