---
name: finding-format
description: Schema and rules for audit findings, leads, coverage and the rules of engagement (evidence, severity, sensitivity, passive or active testing). Use whenever writing, reviewing or reading findings in an audit workspace, and before any audit report.
---

# finding-format

Version: 0.29.0 (audit skills, see CHANGELOG)

A finding is written once, in one schema, whatever the axis; reports are
projections of it. Layout, IDs, lead bullet, severity scale:
[schema.md](schema.md). What an audit may touch and run:
[rules-of-engagement.md](rules-of-engagement.md). A script checks the
form of what this skill defines (Validator).

Findings live in `<workspace>/findings/<axis>.md`, one file per axis
(including axes outside the plan that received leads), sections `## Coverage`,
`## Findings`, `## Leads`, then if needed `## Leads for other axes`, `##
Questions for the auditor` (the owner's included), `## Created on target`
and `## Created on machine` (rules of engagement, Machine).
Recon may have created the file with leads and placeholders (a planned
axis's coverage: `skill: recon@<version>`, then `Axis: waiting to run`): the
axis keeps the leads and replaces the rest.
Headings, bold labels, YAML keys and values, area names, status words
(`evaluated`, `open:`, `closed:`) and the lines other steps parse (a
verification's `Re-checked …: no change.`, an answer's `**Applied (…).**`, a
report's `Holds:`) stay in
English for the parsers; titles and
prose use the engagement's `language`.

## Validator

`python3 -I <this skill>/scripts/validate.py <workspace>` checks the form
of the findings files and, when there is one, of the plan: sections and
their order, headings against IDs, YAML keys and values, prose sections,
lead statuses, question IDs and answer marks (numbered or not), area
statuses, the IDs cited, and each fix against its findings
(`remediation-plan`: membership, derived keys, a `same-files` group mixing
sensitive and non-sensitive findings, `locations` pointing into the
workspace), and `execution` against the engagement's owner. A finding
whose text no longer matches its verification's `sha`, or with an auditor
answer dated after the verification, is pending for `verify-findings`
until the note re-checks it (`verify-findings`, Per finding); an answer
under a question, not marked applied, dated after the axis's last pass
(the newest dated coverage paragraph naming its skill and version), or
that day when the skill marks them, is pending for `lead-pass`; a finding whose text differs from its
fix's `sources` is pending for `remediation-plan`. It writes
nothing and needs only Python 3's standard library. `--fingerprint
[F-…]` prints each finding's text hash and checks nothing: its heading, its
YAML but `status` and `verification`, its prose but the verification note.
Dates alone miss what changes the day of a verification; a workspace
without hashes (older skills, no Python 3) relies on them, with one warning.
Each line is `ERROR`
(the form breaks this skill or `remediation-plan`), `WARNING` (a form of
older skills, an ID cited and defined nowhere) or `PENDING <step>` (a step
still to run: `verify-findings`, `remediation-plan`, `lead-pass`);
`--require verification` and `--require plan` make the pending lines of
those steps errors. Exit status 1 on any error.

It checks form, never judgment: a rating or a grouping stays with the step
that owns it. `python3 -I <this skill>/scripts/check-pointers.py <workspace>`
does the mechanical part of the evidence: each pointer opens (working copy,
dependency installs, workspace, `repo-<short sha>/`) and each quote in a
findings file is at its line. Whether the line proves the claim stays with
the step. A step that wrote pointers runs it before finishing and corrects
its own `MISMATCH` and `MISSING` lines; an `UNRESOLVED` line is read. A step
that runs either script keeps the output in its own `tool-output/` directory
and lists `finding-format@<version>` in its tools. A step that writes one
findings file while others may run (an axis, a lead pass) runs both with
`--file <axis>.md`: every file is still read, so IDs resolve across files,
but only its own lines print, and a file another step is editing cannot
send it after a line that is not its own. `verify-findings`, which runs
alone, checks the whole workspace. Without Python 3, the step
makes the same checks by reading the files.

## Evidence

- **No evidence, no finding.** A suspicion is a lead, and a lead never reaches
  a report as a finding: nothing downstream catches a wrong finding.
- **Reproducible**: a reader with the same access sees the same thing (file
  and line, command and output, URL and response).
- **Quoted**: each pointer carries a few words of the line it points to
  (`src/Entity/User.php:42` "`strtolower($email)`"), so a drifted line shows
  without opening the file; a line holding a secret is quoted up to the
  secret.
- **Shown** means every step is pointed: code, dependency code, history or
  tool output. When one step is only reasoned (an interleaving of two
  requests, a state nobody reached) and every other is pointed, the finding
  stands with confidence at most medium.
- **Openable**: cite only the audited repository, the workspace,
  `tool-output/`, or a public reference; never memory or a past conversation.
  A fix check reads a later commit in its own clone (`verify-findings`, Fix
  checks) and cites it as `<short sha>:<path>:<line>`.
  A public reference is versioned (a tag, a commit, a numbered edition; a
  branch is not) or dated, or kept as a copy in the workspace whose run
  output gives its fetch date, named in `references` as `<URL> (copy
  <path>, fetched <YYYY-MM-DD>)`; `audit-report` holds the others. A
  version tag is the one the target runs, when the workspace shows it.
- **References from the source**: copy every identifier (ASVS, WCAG, CWE
  alike) from the framework text, kept in `tool-output/` (fetched when absent) or behind a
  versioned URL, version named; cite the one or two whose requirement states
  what is missing.
- **A missing edge or an empty search proves nothing**: injection,
  subscribers, config routing, reflection and templates hide calls; dead code
  or a missing check needs the code read.
- **A secret is recorded by location**: file, line, kind, presence in
  history; its value is `<redacted>`, evidence and questions included (rules
  of engagement).
- **An answer is evidence of what the owner states.** A declarative
  finding quotes the answer with its question ID and date (`Q-PRI-03,
  answer 2026-10-11: "…"`), and joins it to what the repository or target
  shows wherever they can. An answer that reveals a gap is enough for a
  finding; one that claims a control or a fact the audit cannot observe
  settles no finding and closes a lead only as declared (Leads). An
  observation (repository, target, forge or cloud settings) wins over an
  answer that contradicts it: the question is asked again once, with the
  observation, and both answers and the contradiction are stated. A document
  the owner gives (a record, a contract) is copied into
  `<workspace>/client-docs/`, secrets and personal data masked, and cited
  there.
- **Confidence rates the finding, severity the consequence**: a critical with
  low confidence stays critical, and says so.
- **`status` starts `unverified`**; only `verify-findings` sets `confirmed` or
  `refuted`, and refuted findings stay. Legacy keys (`impact`) are ignored.

## Rating

- The axis grid gives the starting level, for a precondition met in
  ordinary use. A rare one (a narrow window, an unusual sequence of
  administrative actions) lowers one level; a change the problem blocks,
  planned by the owner (an answer, or the repository's own plans), raises
  one. Every move states its reason with a pointer in the technical
  explanation, so the verifier can check the reason and not only the move.
- A problem **blocks** a planned change when that change cannot ship until
  it is fixed: it would fail (the feature needs a path this defect breaks;
  for code not yet written, the pointer is the code it must go through), or
  it would be unlawful or break an obligation the owner is bound by (a
  launch sending data to a recipient with no contract). The reason names the
  change and the obstacle. An owner's decision to fix it first blocks
  nothing, since the danger is the same whatever the calendar says: the
  rating stays, and the decision reaches the plan as a priority
  (`remediation-plan`, The plan).
- A weakness the owner already documents as a known limit or planned work is
  still a finding: it exists at the audited commit. It cites that document
  and keeps its level; only an owner's answer makes it `accepted`.
- A store, a log, a flow or a third party is rated on what it holds and
  receives **by design**. When another finding makes it hold more (a field
  collected that should not be, which then reaches every store), its level
  stays: the finding names the other in `aggravated_by: [F-…]` and its
  technical explanation says what that one adds, and that fixing it removes
  the addition. One cause is rated once, in its own finding; a raise for
  another finding's defect is not a move of this grid, and the verifier
  makes none (`verify-findings`, Per finding).
- A system not yet in production, or online with only its owner using it,
  is rated for the deployment its owner documents: its absence lowers
  nothing, or the rating would be wrong on launch day. The engagement's `##
  Exposure` says so for every finding; a finding repeats it only when its
  rating turns on it.

## Fields

- **`evidence_regime`**: `static` when the repository is enough, `dynamic`
  when something running was observed (the target, or forge and cloud
  settings read within the engagement's scope), `declarative` when the
  finding rests on an answer from the owner.
- **`locations`**: `path:line` where there is one; otherwise what a reader
  opens: `forge: <setting>`, `answer: Q-…`, or the directory an absence was
  searched in.
- **`sensitive: true`** when a leak would help an outsider attack, or exposes
  personal data: exploitable vulnerabilities, where a secret is, non-obvious
  weaknesses reachable from outside, what lets an outsider learn about a
  given account (its existence, its state), personal data in evidence.
  `false` for what any visitor sees and that targets no one (a missing
  header), what only a legitimate privileged user can do,
  hygiene, documented framework defaults. These cases win over an axis's
  default (a fallback secret's location is sensitive in every axis).
  Sensitive findings appear only in the confidential report.
- **`promptable: true`** when a coding agent could apply the fix in the code;
  human actions (rotate a key, sign, change DNS, record a decision) are `false`.
- **`resolution`**, independent of `status`: `open` (default), `accepted`
  (owner keeps it; `**Auditor answer.**` with date and decision), `fixed`
  (a fix check found every part of the remediation and the fix's Check
  done at a later commit: the note's last `Fix checked <date> at <commit>:
  fixed by …` line, set only by `verify-findings`, Fix checks). A finding
  fixed in part stays `open`, its `Fix checked …: in part: …` line saying
  what remains.
- **`aggravated_by`**, optional: the findings whose defect adds to what this
  one exposes, without changing its level (Rating). Leave it out when none.
- **`references`** may be empty when no framework names the problem; a
  reference is never stretched to fill it.
- **Quick win** is a property of a fix, derived (`remediation-plan`): a
  finding is one through its fix.

## Leads

Recon writes them in every axis file before the axes run; then each axis
writes only in its own file. The owning axis closes each lead before
finishing, rewriting its status as one of:

- `promoted to F-…`;
- `closed: settled by F-…`, by a finding of any axis that covers it;
- `closed: <why, pointer>`;
- `closed: remains of F-…'s fix (Fix checked <date>)`, for a case a fix
  check at a later commit found what remains of a fix (`verify-findings`,
  Fix checks);
- `closed: intended (Q-…), <pointer>`, for behaviour the code shows and the
  owner's answer says is wanted, an answer on what the owner's own content
  means included;
- `closed: declared by owner (Q-…), not observed`, whenever the closure
  rests on an answer the audit cannot check (a control, a fact about a
  future deployment); reports list these apart;
- `open: <what settles it, and who: agent, auditor or owner>`;
- a lead settled in part joins the forms above with `;`: `open: <part>
  settled by F-…; remains <what>, <who>`, `closed: <part> settled by
  F-…; rest intended (Q-…), <pointer>`, or `closed: <part> settled by
  F-…; rest declared by owner (Q-…), not observed`.

The new status replaces the old one.

A lead opened or moved once the axes have run (by `verify-findings`, or a
lead pass) ends its status with what it could change, for `audit-report`:
`; could change: F-…, F-…` (IDs only, last in the status), the confirmed
findings whose text, rating or remediation its outcome could change (and
so the fixes holding them), or
`; could change: nothing` when its outcome can only be a new finding or no
finding at all. A report waits only for the first kind (`audit-report`,
Before writing, step 5); the second reaches the report as an open lead, and
does not cost a round.

Leads of an axis outside the plan carry `open: axis not requested` until
that axis runs.

Across axes, one problem stays in one axis, and no axis edits another's file
(axes run in parallel, and a file rewritten from an older read loses what
another step added):

- A consequence that belongs to another axis goes under `## Leads for other
  axes` in the writer's own file, one bullet each, `- **<target axis>:
  <title>.** <observation, pointers, check>`, with no ID. `verify-findings`
  moves them into the target files with the next free ID and the status
  `open: moved from <file>; <who settles it>`.
- A finding that settles another axis's lead names it in its evidence
  (`settles L-SEC-21`, or `settles L-SEC-06 (part: <which>)`);
  `verify-findings` rewrites that lead.
- Findings with one cause (one fix removes both) cite each other in their
  technical explanation.
- A lead moved into the file of an axis that has already run, or an answer
  recorded under one of its questions, is taken up by a **lead pass** of
  that axis (below).

What was examined and dropped (harmless, or no cost shown) is a note in the
area's coverage, not a lead: a lead is what remains suspected.

### Lead pass

The axis takes up, after it ran, the leads moved into its file and the
answers to its questions, with the method of its skill where a lead needs
it. It may:

- close or promote its open leads, as above, with the answers recorded in
  other files that bear on them, cited by ID;
- apply the answers (Questions and answers), and write the findings an
  answer reveals, on a coverage area as on a lead; a finding it writes
  covers every instance its skill's method finds, beyond the lead's;
- put the marks of its own file in form (Questions and answers);
- open leads, each with what it could change (Leads), ask questions, write
  `## Leads for other axes`, `## Created on target` and `## Created on
  machine`;
- update the coverage of the areas it touched and the axis line, and add
  one dated line after the coverage's earlier provenance:
  `lead pass <YYYY-MM-DD>: skill: <name>@<version>, tools: [...]`.

Everything else in the file stays as written: other areas, findings no
answer concerns, earlier provenance. A change to a verified finding that no
answer asks for (new evidence, a case added) gets its own paragraph after
the note, `**Changed by lead pass.** <YYYY-MM-DD>: <what>, old text quoted`.
Its findings and the confirmed findings it changed then go through
verification, which the validator lists by their `sha`. A lead or question it opens waits
for the next run: `audit-kickoff` does one round, and a lead pass run to
clear a report's DRAFT belongs to that round.

## Questions and answers

One bullet per question, `Q-<AXIS>-<NN>`, for what only the auditor or owner
can settle, with the lead, finding or coverage area concerned, and the
**proposal**: the answer the repository suggests, with its pointer: a fact
or a decision, never the rating it would give. A fact
only the owner knows (MFA, volumes, contracts) has no proposal: the question
is asked open, and no step invents one. It may list **options**, the
answers the question allows, each short and labelled, none recommended
(`Options: a) me alone; b) two people, 2FA everywhere; c) a team`), so the
owner can pick one or answer in their own words. A question asked in another file is
not asked again: refer to its ID, and ask only what it leaves. A question
the skill asks up front goes in the file before any finding is written,
created for it if absent. Questions written without an ID (older skills) are
numbered by the next step that writes the file (`verify-findings`
included), in order, text unchanged.

An axis that cannot reach the owner (a sub-agent, an absent client) works
on: it rates on what is shown, and a finding whose rating depends on an
answer says which answer moves it, and how.

An answer is recorded under the question by whoever receives it, while no
step is writing that file: `**Answer (YYYY-MM-DD, who):** "<the owner's
words>"`, then, when the owner chose a proposal, `accepts the proposal:
<proposal>`, so the owner's words and the recorder's stay apart (a
proposal written as branches, "if not, …", is accepted branch by branch).
An owner who picked an option by its label gets the label as their words
and the option's full text after it, `**Answer (…):** "b" (option: two
people, 2FA everywhere)`, so the answer reads without the question's
list.
A question
asked and left unanswered gets `**Asked (YYYY-MM-DD), not answered.**`.
A mark out of this form whose date and words leave no doubt is put in
form by `verify-findings`, which reads every file; the old mark is quoted
in its end report.

The axis's lead pass applies the answers, and marks each one it took up
with `**Applied (YYYY-MM-DD).**` right after it, so a later answer the same
day still shows. In a finding the answer changes,
or whose question names it, as `**Auditor answer.**` after
`**Verification.**`: the change (severity, confidence, references,
remediation, `promptable`, `resolution: accepted`, any sentence stating the
old value) applied in place, old text quoted, with its reason. An answer
that changes nothing is one line in the coverage, not a paragraph per
finding: one that accepts the proposal the axis worked on names the
findings its question concerned, and why each stays. In a lead: closed,
promoted or kept open. An answer describing a
practice (a habit, a manual step) is not a decision to keep a risk:
`accepted` needs the owner to say so. `status` stays with verification; an
unshown claim becomes a lead.

## Coverage

In the table [schema.md](schema.md) gives. Per area: `evaluated`, `partial`
(gap stated), `not-evaluable` (missing capability named, no findings),
`not-requested`, the last two kept distinct. An area looked at only lightly
because the engagement's axis plan says `light` is `evaluated (light)`.
An area judged on answers names them, and lists the controls it takes as
`declared, not observed (Q-…)`; one waiting for an answer that could change
a finding or a rating in it, or promote a lead to a finding, is `partial`,
whether the question was asked or not. An answer that defers to someone
else (counsel) leaves nothing waiting in the area: the deferred point is a
lead or a condition stated in a finding; "not decided yet" leaves it
waiting.
The axis as a whole is `evaluated` when every area is, `partial` with the
partial areas named, `not-evaluable` when a required capability was missing,
written as the coverage's last line, `Axis: <status> (<partial areas>)`,
which each pass rewrites.
The coverage opens with the skill that wrote it (`skill: <name>@<version>`)
and the tools it ran; each later pass adds its own line (Lead pass).
Name the evidence sources: audited commit, dependency code origin, running
target with its commit and environment. For a target on another commit,
compare the two: dynamic evidence covers only what the difference leaves
untouched, and the coverage says so.
