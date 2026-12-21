---
name: audit-kickoff
description: Frame one audit engagement by interview (target, scope, access, authorization, audience, deliverables) and create its workspace, or copy an existing workspace. Run once at the start of every audit.
disable-model-invocation: true
---

# audit-kickoff

Version: 0.29.0 (audit skills, see CHANGELOG)

Write the **engagement file**, everything true for this audit only, then run
the audit. Template, workspace and capability matrix:
[engagement-template.md](engagement-template.md).

Output: `<workspace_root>/<engagement-slug>/00-engagement.md`

Asked to copy a workspace (to rerun steps under newer skills, for
instance): follow Copying a workspace instead of the process.

## Process

1. **Profile.** Read `~/.config/audit-skills/profile.md`; missing: stop, ask
   the auditor to run `/birdiz-audit:audit-setup`. Test what it lists: each
   tool's version command, `docker info` for Docker, one call for an MCP
   server or browser tool; for each tool run from an image, whether the
   pinned image is already on the machine (`docker image inspect`, no
   network) and, when it is not, one HEAD request on its manifest
   (registries such as Docker Hub count a manifest GET as a pull, so never
   `docker manifest inspect` or a pull here); for each fallback, that its
   pinned version exists without installing it (`npm view
   <pkg>@<version> version`, `pip index versions <pkg>`, the release's
   URL answering a HEAD). Nothing is downloaded before `machine_changes`
   is settled. One that does not answer is said now, with a
   question when the auditor can fix it ("Start Docker?"); still down, the
   fallback and what it costs go in the file before confirmation. Then
   list what earlier audits left (Caches of other audits).
2. **Detect** from the repository or URL at hand: languages, frameworks,
   infrastructure as code, frontend, commit to audit, remote host and its
   issue tracker (its visibility from its API, its labels, and the
   repository's conventions for tickets: an agent's guide to the tracker,
   a contributing guide, issue templates); for a running target, the
   commit and environment it serves, the image it runs (built from
   which commit), the command that starts it and a URL that answers when
   it is up (`start`, `health`). Restate them in one block for
   confirmation.
3. **Interview in rounds.** Each round asks the frontier: the open questions
   whose prerequisites are settled, at most three, numbered, each with a
   recommended answer ("1 ok, 2 b, 3 ok"), through the structured question
   tool when there is one. Ask only what detection left open. When the
   auditor reads the forge or cloud with their own login, settle the scope
   of `cloud_read` here. Always ask who uses the target today (`## Exposure`),
   since proposals and inventories depend on it, whether an axis has a
   focus or a lighter depth, the standing rules and `machine_changes`
   (Standing rules and machine).
4. **Settle authorization**, and where tickets go (Tickets).
5. **Plan the axes** from the capability matrix.
6. **Create the workspace** outside the audited repository, and the
   dedicated clone at the audited commit inside it, recorded as
   `working_copy`.
7. **Read the file back**; explicit confirmation is recorded as `confirmed:
   <YYYY-MM-DD>` and is the go-ahead for the whole plan. For a third-party
   owner, give the auditor the questions of each planned axis that has a
   `questions.md` (`infra-security`, `privacy`), to send now: answers take
   time, and the axes refine them as they run.

## Authorization

Active testing needs the target owner's authorization, in the file.

- **Auditor-owned target** (their project, a stack they run): ask "Do you, as
  owner of `<target>`, authorize active testing on `<hosts>`?". That answer,
  quoted verbatim with who, when and hosts inside `in_scope`, is the
  authorization, written by the agent; an earlier wish for active tests is not.
- **Third-party target**: only the owner's written authorization counts:
  document, date, signatory, scope. Without it, `testing: passive`.

Settle it before the axis plan: `active` with its record, or `passive` with
the auditor told what passive excludes. Confirmation waits until it is
settled.

### Execution

Whether the agent may run the project (`finding-format`, rules of
engagement, Execution). `none` unless the owner allows more; a third party's
target stays `none`, with no question. On an auditor-owned target, when an
axis in the plan would prove more by running it, ask "Do you, as owner of
`<target>`, allow the agent to run the project on this machine: its tests in
a throwaway copy (`disposable-copy`), or also the target itself on `<hosts>`
(`local-target`)?". The answer, quoted verbatim with who and when, goes in
`execution_by`. `local-target` needs `testing: active`.

## Tickets

One per fix, written by `tickets` (fields:
[engagement-template.md](engagement-template.md)). Local files by default.
The tracker only with permission, which, like the testing authorization,
is the owner's:

- **Auditor-owned tracker**: ask "Do you, as owner of `<tracker>`, allow
  the agent to create one issue per fix there?"; the answer, quoted
  verbatim with who and when, is the permission.
- **Third-party tracker**: the owner's written permission (document, date,
  signatory). Without it, `destination: local`.

With the tracker, propose which existing labels a ticket takes, and when
(from the conventions: a triage label, a scope label), for the auditor to
accept or correct; `tickets` creates none. A label the conventions name
that the tracker lacks is said when proposing. "Waits for nothing" means
no fix and no decision. A tracker anyone can read takes
no sensitive fix: say so when settling it.

## Standing rules and machine

**Standing rules** are what binds every step of this audit beyond the
skills: a tool forbidden ("no Docker"), a store off limits, a writing
convention, a host not to touch. Gather them from what the agent reads
about the auditor (memory files, `CLAUDE.md` and `AGENTS.md`, the profile)
and from the interview, and propose them as one list, each with its
source; the auditor accepts it or names the lines to change. They go in
`## Standing rules`, which every step reads with the rest of the file,
the verifier included: they are facts about the environment, not about
the findings. A rule that contradicts a skill is said now, and the stricter
one holds.

**`machine_changes`** says whether steps may leave anything on the
auditor's machine outside the workspace (rules of engagement, Machine).
Propose `listed`: images, tool installs and caches allowed, each listed by
the step that made it, and removed at the end on one yes. Propose `none`
when a standing rule forbids what the axes would pull ("no Docker"), and
say what it costs: the tools of the plan that are neither on PATH nor
installable inside the workspace, and what they would have covered.

## Caches of other audits

An audit that stopped early never reached its cleanup, and one from before
0.12.0 kept its databases in `tool-output/`. When an audit starts, list
what they left under `workspace_root`:

```bash
for w in <workspace_root>/*/; do
  [ -f "${w}00-engagement.md" ] || continue
  find "$w" -maxdepth 1 -type d -name cache -exec du -sh {} +
  [ -d "${w}tool-output" ] && find "${w}tool-output" -type d -name '*trivy-cache' -prune -exec du -sh {} +
done
```

One line each: the path, its size, the date it last changed, what it holds
(its first-level entries). A workspace whose `00-engagement.md`,
`findings/` or `tool-output/` changed in the last seven days may be an audit
still running: its line says so, and the recommended answer keeps it. Ask
once which to remove; nothing found, nothing asked. Remove exactly the
directories the auditor names, and say what was freed. A step that needs a
removed database later downloads a current one (`verify-findings`,
Vulnerability database).

Only these directories are ever on the list: never another workspace's
findings, reports, tickets, or anything else in its `tool-output/`.

## Copying a workspace

The copy goes in a new directory under `workspace_root`; the original is
only read.

1. **Copy without the caches**: they hold databases, installs, throwaway
   copies and credentials, all made again by the step that needs them.

   ```bash
   rsync -a --exclude='/cache/' --exclude='/tool-output/**trivy-cache/' <original>/ <copy>/
   find <copy> -name 'trivy*.db'   # prints nothing
   ```

2. **Working copy.** Set `working_copy` to the clone inside the copy, the
   path alone on its line (the validator reads the whole line). When the
   original's clone was elsewhere, make one in the copy. Either way it is
   clean and at `commit`. A path into another workspace on the map's
   `dependencies:` line becomes the copy's too, once the install is there.
3. **Scripts.** Find every script of the copy, and every configuration file
   one loads, whose paths lead to another workspace. Search for all of
   them, not only the original: a copy of a copy still names the first one.

   ```bash
   names=$(for w in <workspace_root>/*/; do [ -f "${w}00-engagement.md" ] && basename "$w"; done |
     grep -vxF '<copy name>' | paste -sd'|' -)
   grep -rnIE "(/<last part of workspace_root>|\.\.)/($names)([^A-Za-z0-9._-]|\$)" <copy>/tool-output --exclude-dir=node_modules \
     --include='*.sh' --include='*.py' --include='*.js' --include='*.mjs' --include='*.php' \
     --include='*.json' --include='*.y*ml' --include='*.toml' --include='*.neon' --include='Dockerfile*'
   ```

   It covers absolute, `~`, `$HOME` and `../` paths, and leaves alone a
   repository of the same name elsewhere; a workspace deleted since shows
   only as another path under `workspace_root`, so look for those too. Point
   each path at the copy, matching the whole directory name (`acme` also
   begins `acme-v2`), then search again. The original is named nowhere. An
   earlier workspace stays only where changing it would make the script
   wrong: one that compares two workspaces, or quotes the auditor. Raw
   outputs, findings and notes keep the paths they were written with: they
   say what ran then.
4. **Record it**: the amendment is the `copied_from` line under
   `working_copy`, with the original's path, the date, the auditor's request
   quoted, how many scripts changed and which still name an earlier
   workspace. A copy of a copy adds its line above the earlier one.
   `skills_version` stays, as for any step already run (Amendment).

What the copied files list as created on the machine belongs to the
original: the copy's cleanup lists only what was made since `copied_from`.

## Amendment

Tickets settled after confirmation are an amendment, recorded the same
way. An axis added after confirmation is an amendment: the auditor's
request, quoted with its date, under the axis plan, and the axis row added
with its status. Give its `questions.md` as at confirmation. So is a change
of scope, tools or `execution`: the request quoted with its date beside the
field changed, and a step already run takes it up in its next pass, its
coverage saying what it did not see. The steps already run
keep their versions; the new ones record theirs.

## After confirmation

Run in order, without asking again:

1. `recon`, unless a map exists for the audited commit;
2. each axis `evaluated` or `partial`, in plan order, each in its own sub-agent
   when available; before the axes that need the running target, its health
   check, then which commit it serves and which image runs it (rules of
   engagement): a target down is started again or asked for, never assumed;
3. `verify-findings` in a context that wrote no finding (no sub-agents: tell
   the auditor to open a new session, and stop), asked in these words and
   nothing else, with no finding, severity, conclusion or file of remarks:
   "Run `verify-findings` (`<its path>`) on the workspace `<path>`, working
   copy `<path>`. Environment: `<tools available, what cannot be reached>`.";
   in revision mode, adding "in revision mode, for items `<n, n>` of the
   report in `<run folder>`.";
4. **answers** to the questions under `## Questions for the auditor`
   across the findings files:
   - *sort*: keep the questions whose answer could change a finding, a
     rating or an area's status, each with that effect in a few words; the
     others stay in the files, unasked;
   - *with a proposal*: one list per theme (production, personal data,
     intent...), each question in one line with its proposal; the owner
     accepts a list at once, or names the lines to change;
   - *without a proposal*, and the lines changed: asked one by one, as in
     the interview;
   - an answer an observation contradicts is asked again once, with the
     observation.

   The auditor, and the owner when present in the session (an
   auditor-owned target), answer now; questions for an absent owner go to
   the auditor as one list to send, the run continues without them, and a
   later session resumes here once answers are recorded. Each answer is
   recorded under its question (`finding-format`, Questions and answers);
5. a **lead pass** of each axis that received leads from verification or
   answers to its questions (`finding-format`, Lead pass), then
   `verify-findings` again on its new findings and on the confirmed
   findings it changed; one round only: leads and questions opened by
   either stay open, and reach the report as such, each lead saying what
   it could change (`finding-format`, Leads), so only one that could
   change a confirmed finding can hold the report;
6. `remediation-plan`;
7. copy into `tools` the `name@version` each step listed in its output,
   and into `skills_by_step` the skill version each step recorded (report
   and tickets runs included, from their headers and kept lines), dating
   the copy; a step that listed none is attributed the version it ran
   under, from `skills_version`, and said so. `audit-report` makes this
   copy itself when it finds it out of date;
8. `audit-report`; if it leaves a deliverable in DRAFT, one round: the step
   its list names for each item (`verify-findings` in revision mode, a lead
   pass, `remediation-plan` scoped to the fixes named, this skill for the
   engagement file), then `audit-report` again, which is final with what
   still blocks as reservations (`audit-report`, Before writing, step 6);
9. `tickets`, for the fixes it finds ready; it asks once before creating
   anything in a tracker, and routes a fix held by its plan check to
   `remediation-plan`;
10. **cleanup**: one list of what the steps left on the machine (every `##
    Created on machine` section and `created-on-machine.md` file), with
    `<workspace>/cache/` and its size, each file in it holding a
    credential, and a target a step started that still runs; each line
    with its removal command. Ask once: remove all, or all but the lines
    the auditor names. Run the removals accepted, then say what stays.
    The workspace's findings, `tool-output/`, reports and tickets are never
    on the list. An audit that stops before this step has its cache listed
    when the next one starts (Caches of other audits).

Stop only for a **blocker**: an active step on an unauthorized host; a
required capability missing or unreachable (a target down that no step
may start again); a contradiction with the file
(wrong commit, unclear scope). A missing accelerator (graph tool, scanner,
sub-agents) takes the skill's fallback, recorded (`method:`, `tools`), with
one line on what it costs; the auditor can rerun the step once it is back.
Steps communicate through files, so a new session can resume from the
workspace.

End by reporting what was produced, what was skipped and why, findings per
axis and severity, what was created on the target, what the cleanup
removed from the machine and what stays, the tickets created and
those kept local or waiting, and every question still unanswered across the
findings files, asked or not.
