# Case design reference

Contents: [Where expectations come from](#where-expectations-come-from) · [Q-n questions](#q-n-questions) · [Necessary cases](#necessary-cases) · [Often-missed case sources](#often-missed-case-sources) · [Bug-fix tickets](#bug-fix-tickets)

## Where expectations come from

**When:** writing the expected cell (pass 1); reading assertions (pass 2).

- Trust: latest dated decision (deciding ticket comment, owner's decision) > Momoi's spec > ticket description. Spec contradicts a newer decision → follow the decision, record `DOCS DRIFT` for Momoi; never edit the spec.
- Parts the spec marks "unchanged": expected = current behavior on `master`, written `as master @<commit>`.
- New parts the spec does not cover: never take the code's current behavior as expected (the test would confirm the bug); write a `Q-n`.
- Indirect paths: UI locks the direct path (greyed field, disabled button) but another action changes the same data.
- Top of the case file: spec version used (path, edit date). Docs change during coding: SKILL **Rebuild case mapping**.

## Q-n questions

Section `## Spec gaps (questions)` in the case file. Before asking, recheck the latest spec version; drop questions it already answers.

    ### Q-n · <short name> · blocks grading | needs decision | minor
    - Scenario: <situation with concrete numbers: time, session count, price, plan name>
    - Spec says: "<verbatim quote>" (AC-n or section), or: silent
    - Current code [code]: <path:line @commit>, only when the ticket changes existing behavior
    - Question: <one sentence, answer a / b>
    - Consequence: a → <which TCs keep their expected> · b → <what line the spec adds, which TCs change expected>
    - Currently assuming: <a or b> → TC-x, TC-y carry [ASSUME-Qn]

- `blocks grading`: related TCs cannot be graded PASS/FAIL until decided.
- Pick test data whose result does not depend on the open question when possible. Otherwise the TC starts its expected cell with `[ASSUME-Qn]` and pins only what the spec says ("out-of-range values are not saved; the UI clamping or showing an error are both acceptable").
- Pass 2 grades `[ASSUME-Qn]` TCs under the assumption, noting `PENDING DECISION · Q-n`. Q-n decided differently → `TC-n wrong: …` (check-grading).

## Necessary cases

**When:** pass 1, before writing a case. No case cap, but every case becomes test code: keep only cases passing all three:

1. You can write "if the code does X, this case goes red", and no other case in the file goes red for exactly X. Two cases red for the same bug: merge, keep the clearer expected, move the other's input to steps.
2. X is within the behavior the ticket changes, or old behavior the AC says to keep.
3. Expected is observable (returned value, written doc, shown sentence, sent request), not how the code does it (mock call count, internal data type, function name).

Do not split:
- Fields of a payload or record: one "payload has all fields" case, fields listed in expected.
- Input combinations of one rule: one case, inputs listed in steps. Split only when an input takes a different branch.
- Constants, copy, layout, Polaris props: behavior at the boundary (SKILL **Case lines**), `real app` or `code check`.
- Behavior an existing test already checks: `existing`.

Still keep: an AC with an error branch has ≥1 error case (agents miss error branches most). An AC with shop data has a case where another shop cannot see it.

## Often-missed case sources

**When:** pass 1, looking for cases. Ordered roughly by bugs that slipped. Item touches the changed behavior → write a case through [Necessary cases](#necessary-cases); real-app-only items go in **Needs real-app run**. Places to look, not new types: the type column stays the four words.

1. **Old data.** Pre-ticket records lack the new field; older shops not migrated. Expected: no crash, not dropped from queries (`where('x', '==', false)` skips docs without `x`), no wrong default (`?? false` turns the feature off until re-Saved). Spec silent on migration/backfill → `Q-n`. Unit: fixture without the field.
2. **Every entry point.** `.codegraph/` → `codegraph_callers` on the rule's function; else grep its name. One case per entry point. Example: storefront widget, standalone page, admin create/edit, reschedule, order webhook, public API, cron. Several blocking layers (widget → backend → Shopify Function): a later layer's case must get past the earlier ones.
3. **Swallowed errors.** One "dependency throws" case per dependency (database, analytics store, third-party API, file storage, mail): right error code, no `success: true`, no "valid empty" ("No courses found"). Hunt `catch(() => null | [] | {})`, scope-widening `|| fallback`, guards skipping themselves when the DB read fails.
4. **Two-way guards.** Each block gets a pair: must-block case + nearest valid case that must pass (same data, one factor changed). Mutation catches a removed guard, not an over-blocking one.
5. **Config changes mid-flow.** Merchant turns a feature off, changes price or mode, sets a service Inactive or deletes it while the customer has the widget open, cart items, or is at checkout. A→B and B→A. Expected: blocked with the right reason sentence, displayed price = checkout price, no orphan orders.
6. **Copies follow the original** (product metafield, BigQuery, slim copy, snapshot). Each write path (Save, cron, webhook, delete): every copy reads back correctly. Writer and reader share the key: field name, id type (number or `gid://`).
7. **Write integrity.** Overwrite vs merge: unsent fields kept, second Save without reload, two tabs. Side effects (money, mail, sessions, counters) exactly once on redelivery, double click, concurrent writers. Irreversible ones (cancel booking, send mail, refund) never before a step that can still fail.
8. **Timezone.** Shop tz ≠ browser tz; UTC− browser (`new Date('YYYY-MM-DD')` parses as UTC, falls back a day); date ranges crossing a year with yearly repeat; DST days; near midnight. Unit runs with `TZ=America/New_York` or fake timers. `Date.now()` is an instant, no tz drift.
9. **Money.** Fractional prices (12.50, 19.99, three decimals), non-even division (50/3), × party size, price 0, market currency ≠ shop currency. Same number everywhere: widget, checkout, cancel modal, export, mail. Read the format function before claiming a wrong unit (some convert).

10. **Non-functional**, per change type: webhook or job → responds within 5 s, heavy work queued (measure in unit with fake timers or count awaited calls); Firestore read or query → reads per request and the index it needs; storefront widget → bundle size change, Horizon and Dawn themes, mobile width; any UI → keyboard reach and labels (a11y); copy → all locales. Each applicable one is a case, `code check` or `real app`.

Secondary, only when the ticket is about exactly that:
- Repeats and duplicates: Save twice without reload, duplicate webhooks, same order processed twice.
- There and back: off then on, remove then add again (even before Save) returns exactly to the initial state.
- Last element and back to zero: delete the last product or branch, use up N sessions; often an entirely different branch.
- Flag combinations: each flag touching the flow gets both states. Flags jointly computing price get a combination table; pick the risky cells.
- "Change detection" features: no change, or an unrelated change, reports nothing.
- Customer-callable endpoints (clientApi, App Proxy): another shop's `shopId` or none, quantity 0, negative, string, unknown fields → 4xx or server forces the value; unknown fields not saved.
- Copy: all six locales and `origin.json`, assert the right meaning ("not empty, no raw key" stays green on a wrong translation).
- Fixtures: record in steps the values that decide the branch (capacity 1 or more, by day or by hour, hold length).

Technique per rule shape: SKILL step 3.

## Bug-fix tickets

- `TC-1` = exactly the reproduction steps in `## Verify bug` of `test.md`, expected = the bug's expected; every same-pattern spot in `## Root cause` of `dev.md` gets its own TC (pass 0 and the dev's root cause).
- The original bug usually needs three cases:
  1. Correct: the bug case is now correct; its test must be red on base (check-grading base-red).
  2. Negative: the nearest valid case is not blocked by mistake.
  3. Edge or error, the riskiest of: side effect happens exactly once; variants not hit by the bug keep their behavior; for a "mismatch" bug, the other direction (what was correct stays correct).
- The rule's old guard still blocks: usually already tested → `existing <path>::<test name>`; if not, add a case for it.
