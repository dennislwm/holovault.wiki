# holovault autonomous loop

## Bash discipline (read first, above everything else)

ONE command per Bash call. No `cd`, `&&`, `||`, `;`, pipe, `$(...)`, or
`2>/dev/null` -- any of them makes the call prompt however ordinary the
programs are, and `2>/dev/null` additionally hides the error explaining the
failure. Crossing into the sibling repo changes nothing: use
`git -C /Users/dennislwm/fx-git-pull/16holovault` and absolute paths, never
`cd`. NEVER edit with `sed -i` -- use the Edit tool; a blind in-place regex
rewrites every match with no diff. Name the dependency-source path literally
rather than deriving it with command substitution. Test command is
`make -C /Users/dennislwm/fx-git-pull/16holovault test`, which invokes
`flutter test` -- `make`'s own `-C <path>` flag is the non-`cd` way to run
it against the sibling repo, the same reasoning as `git -C`. Test runner is
`flutter test` (via the `flutter_test` package) -- unlike pipenv/pytest,
there is no module-path flag to worry about.

## Setup

Idempotent working-branch bootstrap on `../16holovault` (the CODE repo).
Automated edits stay off `main` until a human merges. Do NOT branch this
wiki -- every write here is a reviewed artifact, and config must live on the
default branch anyway.

Bootstrap: if no `loop-work` branch exists on `../16holovault`, create one
(`git -C /Users/dennislwm/fx-git-pull/16holovault checkout -b loop-work`).
If it exists, check it out.

**Drift check, every Setup.** `git -C /Users/dennislwm/fx-git-pull/16holovault
merge-base --is-ancestor main loop-work` -- if this fails (non-zero exit),
`main` has moved since `loop-work` branched (e.g. a commit landed directly on
`main`, outside `land loop`'s merge flow). PRINT one line naming the drift
and STOP the tick before dispatch; do not auto-merge -- resolving a
divergence a human introduced out-of-band is a human call, and merging over
it silently removes the only signal it happened.

**Cron self-heal, checked every Setup, not just once.** `CronCreate`
jobs are session-only -- they do not survive a session exit, so "arm it once
at `create loop` time" cannot mean "arm it once, ever": every new session
starts with zero cron jobs by construction, whatever a prior session
armed. Call `CronList` here, every time Setup runs. If the Cadence section's
cron job (recurring, cadence+60s) is not present, create it now, exactly
as specified in the Cadence section below -- do not wait for a tick to
notice it's missing, and do not skip this because a tick ran recently
(recency of `last_tick` says nothing about whether THIS session's cron
survived). A job that must be remembered into existence each session is not
reliable on its own.

A one-shot tick (`loop once`, see the wiki's CLAUDE.md) skips this
self-heal and arms no job.

## Discover source (answers "what should discover READ to find a decision
candidate?")

holovault has no operating code yet -- no users, no production friction to
observe. Demand instead comes from a comparable, actively-evolving sibling
project working the exact same problem domain (TCG CSV/JSON import and
browsing): `../13pyholofoil.wiki`.

**UI/UX reference, checked when the candidate touches UI.** When a
candidate names a new or changed widget, screen, or layout (the same
test this wiki's own Mockup check already uses), also check the Shiny
app (https://getshiny.io) and reference/shiny/ -- see
agents/holovault-lesson-discovery.md section d for the full mechanism.
Missing/no relevant material for this specific screen -- not a
blocker, proceed without it; this is a supplementary source, never
required.

**Ad-hoc inbox, checked first.** Before reading anything else, check
`.claude/loop-inbox.md`. Missing or empty -- fall through to PRIMARY below,
same as normal. This is a human drop box for an ephemeral idea, instruction,
specific candidate, or research note meant to live for exactly one tick --
not a queue, not a log; the file holds at most one pending note at a time.
Always truncate the file to empty (never delete it) immediately after
reading it, so a second tick can never consume it again -- this applies to
both content shapes below.

Non-empty content is one of two shapes, distinguished by a `RESEARCH:`
prefix on its first line (same bare `word:` marker convention this wiki
already uses for `loop: take` and `blocked:`):

- **No `RESEARCH:` prefix -- a finished candidate.** Content IS this tick's
  decision candidate, verbatim; skip the discovery subagent entirely,
  proceed straight to step 2 (Propose).
- **`RESEARCH:` prefix -- a brief, not a finished candidate.** The rest of
  the file is a research brief. Dispatch the discovery subagent
  (`holovault-lesson-discovery`) exactly as in step 1, EXCEPT substitute
  this brief for step 1's own source-priority derivation -- the agent's
  full rubric still applies unchanged (eligibility gate, evidence
  provenance). A NOTHING verdict from the agent ends the tick the same as
  any other discover NOTHING -- it is not silently retried or treated as a
  fallback to the finished-candidate path.

Everything past the inbox check -- primary source, reframe rule, eligibility
gate, fallback source, health check -- is owned by the dedicated subagent,
`agents/holovault-lesson-discovery.md`. See step 1 below for the dispatch.
Kept here only once, not duplicated: this avoids the two copies drifting
apart the way loop.md and an inline `Agent()` description would have.

In one sentence: primary source is `../13pyholofoil.wiki/Decisions.md` +
`decisions/*.md`, reframed (Python/SQLite mechanics stripped, underlying
problem kept) into a holovault-shaped candidate; fallback is
`../20playradar.wiki` for the dry season when pyholofoil itself yields
nothing new. Full ownership of both lives in the subagent file, not here.

## Each iteration -- 0. BEFORE dispatch

Print any decision record still in the Proposed state: title, considered
options, the trade-off. Printing is not a unit of work and never consumes
the tick.

## 0. Dispatch, exactly one, in order

a. any Approved decision record -> implement it, lowest number first;
   else any Rejected decision record carrying `loop: take` (and not also
   marked `blocked:`) -> re-run GATE A on it, lowest number first (not
   implement -- GATE A hasn't passed yet). Gets a FRESH "revise once"
   budget, independent of whatever GATE A history the record already
   carries -- the prior Rejected verdict is history, not a debt this
   attempt inherits. If this fresh GATE A run also lands on Reject, the
   tick MUST append `blocked: <reason>` immediately (mirroring rung (b)'s
   existing `blocked:` convention below) so dispatch never re-selects it
   again next tick;
b. else any Open LOOP-SURFACED requirement (an ADR-derived REQ, a confirmed
   defect recorded as a REQ, or any other REQ this loop itself produced)
   -> fix it, LAZIEST first (fewest lines and files, not oldest), skipping
   any marked `blocked:`. Loop-surfaced means its Notes carry a recorded
   GATE A Pass verdict and, for an ADR-derived REQ filed after GATE R
   existed, a GATE R Pass. A pre-loop backlog REQ -- one a human added directly
   via `add req`, never gated -- is NEVER loop-surfaced, whatever evidence
   it carries: provenance, not evidence quality, is what bars it, or any
   backlog item becomes eligible simply by being annotated later. The
   operator hands one over with an explicit `loop: take` marker in its
   Notes -- that marker and nothing else. `loop: take` ALWAYS means "this
   content is already fixed and ready to re-grade," never "please figure
   out what's wrong" -- the human (or agent acting on the human's behalf)
   must make the record correct BEFORE adding the marker, not after. This
   applies identically to `loop: take` on a Rejected ADR (rung (a) above)
   and on a REQ (this rung). The marker is never removed once dispatched,
   REQ or ADR alike -- it stays as a permanent record that a human
   explicitly authorized the work, the same way `GATE A: Pass` notes are
   never deleted;
c. else -> discover new work, UNLESS a decision record is already parked
   awaiting the human gate. Never manufacture a second decision while the
   first awaits a call. Parked record and nothing at (b)? Self-stop naming
   the record. "Parked awaiting the human gate" means the record has never
   been answered -- a Proposed record carrying a `Held: <reason>` line HAS
   been answered (the human chose to keep it Proposed on purpose, e.g. right
   decision, wrong timing) and does NOT block discover; only an
   unanswered Proposed record does.

## 1. Discover

Check `.claude/loop-inbox.md` first (see Discover source above for the two
content shapes). No `RESEARCH:` prefix -- that content is the candidate for
this tick, skip straight to step 2 with it, skip the rest of this step.
`RESEARCH:` prefix -- dispatch the discovery subagent below using the
brief instead of its own source-priority derivation, still skipping that
derivation immediately below. Otherwise (empty inbox):

Run this wiki's `triage` command to get current REQ status. Any REQ triage
flags as a Deferred trigger having fired: flip its status to Open in
`Requirements.md` directly, same tick, no gate -- this is a fact correction
(the certainty test in GATE A already covers why: a trigger that has
already fired means the requirement is live now, not a future contingency),
not new work dispatch, so it applies regardless of loop-surfaced vs.
backlog provenance.

Because this step is open-ended research and synthesis, dispatch it to the
dedicated subagent:

> Agent(subagent_type: `holovault-lesson-discovery`, model: sonnet, effort:
> high) with a prompt carrying the current `triage` output verbatim.

That agent's own rubric reads `../13pyholofoil.wiki`'s decision history,
reframes a real pyholofoil ADR into a holovault-shaped problem, falls back
to the radar when pyholofoil is dry, applies its eligibility gate, and
returns either a CANDIDATE (with EVIDENCE/LOCAL/SOURCE/DEFECTS) or NOTHING.
Discover's PRIMARY output is that CANDIDATE, carried verbatim into step 2.

Any DEFECTS the agent returned are SECONDARY -- gated and recorded, but they
do NOT consume the tick.

For defects, FIRST check whether this wiki already defines read-only
diagnostic commands (`check flutter`) that report proposed fixes without
applying them. If it does, THAT is the defect gate -- reuse it, write no
separate gate.

Otherwise put EVERY defect through a DEFECT GATE of three objective checks:
the cited file:line trace verifies against the code; nothing sanctions the
behaviour or forbids the obvious fix; not already covered.

Either way: CONFIRMED -> record it. DISCARD/unverified -> record it as
Rejected WITH the reason; never delete. REFRAME -> correct the framing, then
record.

STATE THE EXIT. The tick ends at steps 2-4 or step 7 -- NEVER on a recorded
defect.

If the agent returns NOTHING: report why (from its NOTHING line) and end the
tick here -- do not manufacture a candidate.

The agent's own eligibility gate already checks `decisions/` for overlap
with an existing ADR -- no need to repeat that check here.

## 2. Propose

A decision record, status Proposed, >= 2 considered options, evidence URLs
the human can check. Carry the discovery agent's EVIDENCE block VERBATIM
into the drivers -- url plus its shape, one per line.

**Mocks for UI-bearing options.** Before this record reaches GATE A, every
considered option that introduces new or changed UI (names a widget,
screen, or layout) needs a saved mock file in this project's mock
directory -- a status-quo/no-op option needs none. If one is missing,
dispatch a mock-building subagent: give it the option's own text plus any
existing files in the mock directory as style/convention reference, and
have it produce one self-contained mock file in the same convention. Bar
to hit: a layout reference showing the actual structure the option
proposes, not a polished design deliverable.

When citing the mock in the record's References, link both the raw
repo-relative path and a rendered-preview URL. A GitHub-wiki-hosted raw
file serves as `text/plain` with `nosniff` -- deliberate on GitHub's part
to stop raw content executing as a page, so a browser shows source text,
not the rendered mock. Wrap the raw URL with
`https://htmlpreview.github.io/?<raw-url>` so the
link actually renders. Keep the raw link too, not instead of it: it is the
authoritative citation (the actual committed git blob, same principle as
every other evidence citation in this record), while the rendered link is
only a convenience for a human reviewing at GATE B -- `htmlpreview.github.io`
is a third-party service this project doesn't control, so it is never the
only pointer to what is actually in the repo.

## 3. GATE A (automated, ponytail + pyholofoil-precedent evidence weighting)

Dispatched to the verifier subagent (`agents/holovault-verifier.md`,
`model: sonnet`, `effort: default`). Applies ponytail's rubric, weighing
a candidate whose Decision Drivers cite a specific `13pyholofoil.wiki` ADR
by URL as more strongly evidenced than one that does not -- per the
Discover source section above.

The full rubric -- ADR.md's Anti-Practices list, Definition of Done, and
the mechanism-scope check for class-level title claims -- lives in
`agents/holovault-verifier.md` itself, not duplicated here.

Verdict vocabulary is exactly one of: **Reject / Revise / Pass**. Never use
"CONFIRMED" or "PLAUSIBLE" for a verdict -- "CONFIRMED" collides with the
unrelated sense of confirming a defect claim is true, and a machine-read
tick could act on the wrong meaning.

Before ringing any candidate Deferred (in step 2/Propose, before it ever
reaches GATE A), apply a certainty test: is the stated trigger a genuine
contingency that may never occur, or is it the system's normal, guaranteed
operating mode? A "trigger" that has already fired, or that is the only
path the system has for a routine action, means the requirement is live
NOW -- status Open, not Deferred. GATE A re-checks this test on every
Deferred candidate it grades, not just on request.

Reject -> set status Rejected, append findings VERBATIM under a
`## Gate A Findings` heading, keep it registered, STOP. Revise -> revise
once. Pass -> proceed.

On Reject, also PRINT the record's title and the Gate A findings before
stopping -- matching GATE B's print-on-park behavior, so a Rejected outcome
is visible at tick end, not only on a later read of `decisions/`.

**Invariants line.** Before any other check, GATE A reads `Implementation.md`'s
Invariants section (once it exists) and states one line, always, exactly
like the `Permission prompts:` line already required of it: `Invariants:
none broken` or `Invariants: supersedes ADR-NN -- <invariant name>`. Two
states only, not three -- a proposed mechanism that breaks an invariant
WITHOUT naming and arguing it is not a distinct state, it is an ordinary
Reject with the reason in findings, same as any other unaddressed
contradiction with existing prior art. The `supersedes` state exists only
for the case current mechanisms cannot already express: the ADR explicitly
names the invariant, argues why it should change, and proposes a real
alternative -- this is not a defect, it proceeds through GATE A/GATE B
normally, and on GATE B Accept, the ADR that originally established the
invariant flips to `Superseded` (see GATE B below) and `Implementation.md`'s
entry is updated to match. Before `Implementation.md` exists, this line
reads `Invariants: none broken` unconditionally -- there is nothing yet to
violate.

## 4. GATE B (human)

Accept / edit / defer / reject / hold / no answer. PRINT the record's title,
its considered options and the trade-off, offer the GATE B comparison
checklist below, then park it and continue. Do NOT branch on whether a
human is present.

- Accept -> status Approved. Before Implement, file ONE REQ now if none
  exists yet for this ADR (status Open, description mirroring the
  accepted option, Notes citing this ADR by number and the accepted
  option's mock file path, if one exists) -- same tick, no
  separate gate, since an ADR-derived REQ does not get its own GATE B
  (only ADRs do). Implement (step 5) always operates on this REQ, never
  the ADR text directly. If GATE A's Invariants line was `supersedes
  ADR-NN -- <name>`, ALSO flip ADR-NN's status to `Superseded` and update
  `Implementation.md`'s invariant entry to match the new mechanism, same
  tick, no separate gate -- the human's Accept on this record IS the
  decision to supersede the old one, not a second question. Then run GATE R
  (4a) on the filed REQ, same tick, before Implement.
- Edit -> apply the changes; re-run GATE A; pass -> Approved.
- Defer -> add a `Deferred.md` entry with an "Add when" trigger and erase
  the ADR; the deferral entry is the record.
- Reject -> status Rejected, ADR kept as the decision record.
- Hold -> stays Proposed, but add a `Held: <reason>` line to the ADR. This
  is for "right decision, wrong timing" -- agrees with the mechanism but
  isn't ready for it to implement yet, and neither Accept (implements
  immediately) nor Reject (declines the decision outright, no revisit path
  per ADR.md's methodology) nor Defer (needs a real Deferred.md trigger,
  not just "not yet") fits. A held record does NOT block dispatch rung (c)
  -- see Dispatch above -- so it can sit indefinitely without halting
  discovery of other work. Answer Accept later (removing the `Held:` line)
  when ready to implement.
- No answer -> stays Proposed, no `Held:` line; DOES block rung (c) until
  answered.

### GATE B comparison checklist

Every record, right after the print above, one line: "Want the full option
comparison (persistence / user friendliness / reliability / idempotency /
risks / dependencies / future-proofing / maintainability / costs /
benefits / performance / UI-reactivity / public issues research / library
maturity / active maintenance / official-package status) before
deciding?" Yes -> score each option on each axis with the `jev` skill's
`score` shape, one call per option per axis (call cost is not a constraint),
and record the result in the ADR as an "Option comparison" table: axis, one
score per option, confidence per option. State is built only from the ADR
text and code facts already verified in Decision Drivers; level descriptions
state a concrete situation, never evidence for an option. Skip an axis that
does not apply (say which) rather than scoring it. Under the table: the
unweighted mean per option, and a caveats line naming every score with
confidence under 0.2. The scores are advice; GATE B's Accept stays human,
and the mean is never a verdict. Print the table to the human with
`i-have-adhd` formatting (table, one-line read, next action). Otherwise ->
skip, no wasted research. Additive list -- append axes, never remove one already asked
for.

Commit Approved, Rejected, AND Held records.

## 4a. GATE R (automated, REQ against its ADR option and mock)

Runs in the same tick as GATE B's Accept, right after the REQ is filed and
before Implement. Dispatched to the verifier subagent
(`agents/holovault-verifier.md`). Grades the REQ's text only, never code:
GATE A grades the ADR, GATE C grades the diff, and until now nothing graded
the REQ that sits between them.

Verdict vocabulary is the same as GATE A: exactly one of **Reject / Revise /
Pass**. The verifier states three lines, always:

- `Option: <accepted option> -- mirrored` / `Option: -- drops <element>`.
  Every behavior the accepted option's Decision Outcome names appears in the
  REQ description.
- `Mock cited: <path>` / `Mock cited: none, option has no UI` / `Mock cited:
  missing`. A UI-bearing accepted option's REQ Notes must cite its mock path.
  BLOCKING if missing.
- `Mock elements: covered` / `Mock elements: <element> not in REQ`. The
  verifier lists every visible element in the mock itself (do not rely on a
  "New:" note; most mocks have none) and checks each appears in the REQ
  description or is stated as out of scope with a reason. BLOCKING if not.

Revise -> the tick edits the REQ once and re-runs GATE R. Reject -> append
the findings VERBATIM to the REQ's Notes under `GATE R:`, mark the REQ
`blocked: <reason>`, leave the ADR `Approved`, PRINT the findings, STOP.
Pass -> append `GATE R: Pass` to the REQ's Notes and proceed to Implement.

## 5. Implement

On the `loop-work` branch in `../16holovault`. Implement the REQ that
GATE B's Accept branch filed for this ADR.

**If the Approved mechanism turns out not to actually work** (a real blocker
discovered only once implementation starts), do NOT silently pivot to a
different mechanism and re-run GATE A under the same `Approved` status.
That status means GATE B already blessed THIS mechanism specifically; a
substituted one hasn't been confirmed by anyone. Two correct paths, pick
based on whether a human is actively directing the pivot in this
conversation right now: (a) no human present or steering it -- follow
GATE C's own Reject shape early: leave the ADR `Approved`, STOP, surface
the blocker as a finding, let a human decide later; (b) a human IS actively
directing the pivot (asked for it, chose the replacement mechanism) -- edit
the ADR with the new mechanism, then run a FRESH, EXPLICIT GATE B round on
the pivoted mechanism specifically (print title/options/trade-off again,
get an explicit answer) before treating it as settled -- the original
Accept doesn't carry over to a materially different mechanism just because
GATE A re-passed on it.

## 6. GATE C (automated)

Dispatched to the verifier subagent (`model: sonnet`, `effort: default`):
ponytail + `make -C /Users/dennislwm/fx-git-pull/16holovault test` +
`check flutter` + idempotency: any diff that
writes persistent state must include a test proving a second run on the
same input doesn't corrupt or duplicate data. Missing this is a blocking
finding, not informational. If this diff introduces a new operator-facing
manual/usage step (a one-time setup action or a repeatable "how do I use
this" instruction), confirm `README.md` documents it -- same severity as a
missing idempotency test, not informational. Reject -> leave the ADR
Approved, STOP, surface findings. Revise -> fix, then re-run GATE C; up to
twice per tick, shared with in-place Coverage fixes. Pass -> flip the ADR
to Accepted and update `Decisions.md`.

**Code ladder.** The work step climbs these rungs before writing code (not
tests); the verifier grades every diff that adds or changes code against
them, in order:

1. Does this need to exist? A speculative need is skipped.
2. Already in this codebase? Reuse it. A near-duplicate is extended with a
   parameter, never copied. The Duplication check below grades this rung.
3. The standard library does it? Use it.
4. A native platform feature covers it? Use it.
5. An already-installed dependency solves it? Use it; never add one for
   what a few lines can do.
6. Can it be one line? One line.
7. Only then, the minimum code that works. A class is justified only when
   it owns state or a lifecycle; anything else stays a function.

A finding is non-blocking. One more mandatory stated line from the verifier:
`Code ladder: pass` / `Code ladder: n/a -- no code in diff` / `Code ladder:
finding -- <rung>, <site>`.

**Test ladder.** Tests live in `../16holovault/test/` and run through
`make test`. The work step climbs these rungs before writing a test; the
verifier grades every test the diff adds or changes against them, in order:

0. Why does this test need to exist? (1) New path: `make coverage` with and
   without the test; does it hit lines or branches in `lib/` no other test
   hits? (2) Distinct claim: the verifier states the test's one claim and
   runs the `why` check on it: one question against the nearest test calling
   the same function or screen symbol, answered by reading both. The tick
   passes the answer and test source to Jev row T (strictly above 0.6);
   without Jev the `why` answer decides. Passes on either. Neither is a
   non-blocking finding recommending review. Idempotency and rung 2/3 tests
   are exempt.
1. Test only the project's own logic, as a pure function: arguments in, result
   out. No mocks, stubs, fakes or monkeypatching. If the logic is tangled with
   I/O or widget state, split the pure part out first. A project that must stub
   a third party records the reason as a `Conventions.md` row. A widget test
   is allowed only to prove the wiring of an already pure-tested function into
   the UI, never the logic itself.
2. Persistent state (`shared_preferences`, the drift database): use a real
   store in a temp location. A write that fails keeps the old state, a corrupt
   value raises and is left as it was, and running the same input twice changes
   nothing.
3. A threshold: test the decision function above, at and below it.
4. Third parties (packages, platform APIs) are never tested and never faked.
   Test how the project's code treats a missing or odd field, as plain input.
   A human runs one real on-device run to confirm wiring.
5. Never loosen an existing test's assertion to get green. When a change
   makes an existing test fail, fix the code, or tighten the test's finder to
   the thing it was written to check. The verifier compares the diff's
   changed assertions against their parents; a weaker one (`findsOneWidget`
   to `findsWidgets`, a dropped `expect`, a wider matcher) is blocking.
6. Reuse before writing. Before adding a helper, fixture or setUp/tearDown
   block, grep `test/` for the same name or shape. A second copy is a
   non-blocking finding; the fix is to move the first to the shared helper
   file and extend it with a parameter. A class is justified only when it
   owns state or a lifecycle; anything else stays a top-level function.
7. A test the diff adds or changes must not depend on the content of a
   config the operator may edit (its entries, their types or values, or
   anything derived from them); it takes what it needs from the same source
   the code reads, or from a fixture config in the shared test helper file,
   so an allowed edit breaks no test. A test that supplies its own entries
   as input is exempt. If no entry of a needed kind exists, the test skips
   with a visible message, never a silent pass. The verifier lists the
   committed config files the code reads, greps the changed tests for the
   entries they declare, and reads each hit.

A violation of rung 1, 2, 3, 4, 5 or 7 is blocking, same severity as a missing
idempotency test. One more mandatory stated line from the verifier, same shape
as `Invariants:`: `Test ladder: pass` / `Test ladder: n/a -- no test in diff` /
`Test ladder: VIOLATION -- <rung>, <test>`. One more mandatory line for each
test the diff adds, non-blocking: `Test why: <test> -- claim: <claim>, nearest
<file: test>, distinct|overlaps|unverified`; the tick appends `Jev: <p>`. One
more mandatory non-blocking line, always: `Test reuse: none` / `Test reuse:
repeats <file: name>`.

**Invariants check.** One more mandatory stated line from the verifier,
same shape as `Permission prompts:`, three outcomes: `Invariants: no
change` / `Invariants: new invariant found -- <name>` / `Invariants:
VIOLATION -- <name>, <how>`. No change and new-invariant-found are both
non-blocking; VIOLATION is blocking, same severity as a missing
idempotency test. Scoped to this diff only -- an untouched mechanism with
no invariant entry isn't a finding unless this diff touches it. The
verifier only REPORTS a new invariant, per its own "never implements or
fixes" boundary -- on `new invariant found`, the TICK (not the verifier)
writes it to `Implementation.md` immediately (creating the file's
Invariants section the first time this fires, per this wiki's own
wiki-artifact-placement rule), same tick, same turn, before GATE C's
report is considered done. Also PRINT the new invariant's name and
one-line description at tick end, same as GATE A's Reject and GATE B's
park-and-continue already print their outcomes.

**Coverage check.** One more mandatory stated line: `Coverage: complete`
/ `Coverage: gap found -- <description>`. Reads the originating ADR's
Considered Options and Consequences, not just this REQ's own text, and
checks whether the just-implemented diff leaves a named site or behavior
uncovered. A gap that is filed, not fixed, does not invalidate the current
REQ's own Pass. On `gap found`, the TICK (not the verifier) fixes it in
place when ANY ONE holds: (1) it is a mismatch against this REQ's own text
or its cited mock; (2) the tick has confirmed from the code or data that it
is real; (3) the fix stays in files this diff already touched. A fix is a
Revise: GATE C re-runs on the new diff. When none holds, when the gap still
stands after the revise budget, or when it needs operator input, file the
new REQ immediately (status Open, Notes citing both the ADR and this REQ),
same tick, no extra gate. State the outcome: `Coverage: gap found -- fixed
in place (test N)` or `-- filed REQ-NNN`. Also PRINT any new REQ's number
and one-line description, and any in-place fix, at tick end, same as the
Invariants check's own new-invariant print.

**Duplication check.** One more mandatory stated line, same shape as
`Coverage`: `Duplication: none found` / `Duplication: repeats <location>
-- <reason>`. Non-blocking. Flags a diff that repeats a shape already
implemented anywhere else in the codebase instead of reusing/extracting
it -- search scope is the whole repository, not just the diff -- see
`agents/holovault-verifier.md` for the full grep-verification
requirement and its stated limits.

## 7. Fix a defect

Reached only from dispatch (b). Apply the DECISION TEST first: if a second
plausible approach can be named, STOP -- it is a decision, not a defect.
Then write a test that FAILS against current code, make the smallest change
that turns it green, and run GATE C.

EVERY exit from step 7 that does not close the item must mark it
`blocked: <reason>`, and dispatch skips anything so marked.

## State

`.claude/loop-state.json`, GITIGNORED, progress events only. Anything that
must survive belongs in a requirement, a decision record, or a commit
message.

## Cadence

Wake every 1200 seconds (20 min). `/loop wake` (or plain `wake`) in this
conversation resumes the loop immediately, ahead of schedule. This is the
one place the cadence value is stated; everything below refers back to it
rather than restating the number.

Sole wake mechanism is a recurring `CronCreate` job, armed once
(`recurring: true`, cadence seconds) at `create loop` time or the first
tick if none exists yet -- never re-armed or cancelled by tick logic. This
literal prompt:

> Read `.claude/loop-state.json`'s `last_tick` field. If it is more recent
> than cadence seconds ago, a tick already began this period -- no-op,
> stop (the next firing picks up any real work). Otherwise, run this
> wiki's `.claude/loop.md` tasks now.

At the START of every tick, before dispatch: write the current timestamp
to `.claude/loop-state.json`'s `last_tick` field -- this is what the next
firing compares against.

At the END of every tick, on every exit path (work finished, Setup drift
stop, self-stop, a NOTHING verdict, a GATE Reject, an escalation stop), write
the current timestamp to `.claude/loop-state.json`'s `last_tick_end`. A tick is
in flight when `last_tick` is set and `last_tick_end` is null, absent or
earlier than it. `land loop` reads this pair; the cron firing's no-op check
still reads `last_tick` alone.

No primary/fallback split, no re-arming -- one recurring job is the whole
mechanism. `CronCreate`'s recurring jobs auto-expire after 7 days -- re-arm
once if that's ever hit.

**`/loop` dynamic-pacing collision.** If this tick is running under the
generic `/loop` skill's dynamic-pacing wrapper (a `ScheduleWakeup`-based
invocation, not a cron firing), Setup's cron self-heal still applies --
confirm or create the job above. Once it's confirmed armed, do NOT also
call `ScheduleWakeup` at tick end: that arms a second wake mechanism this
section already rules out. Let the wrapper's own dynamic loop end
silently; the cron job above is what wakes the next tick.

## Boundaries

Work only on `loop-work` in `../16holovault`; NEVER push to any remote --
this rule has NO permission-system backstop (see this wiki's
`.claude/settings.json`; the deny entry for it was deliberately left
narrow so `land loop`, a human-triggered command, could push `main`
itself), so this prose is the only thing enforcing it during an autonomous
tick. Merging and pushing are human actions via this wiki's `land loop`
command, never something a tick does on its own initiative. Also escalate
production writes, secret reads, and external network calls beyond reading
`../13pyholofoil.wiki` and the `20playradar.wiki` fallback.
