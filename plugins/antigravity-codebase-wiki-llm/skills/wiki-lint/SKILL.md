---
name: wiki-lint
description: Run a read-only health check for staleness, drift, gaps, and unsupported claims. Use when the user says /wiki-lint, wiki lint, audit wiki, or check wiki health.
---

<!-- Generated from codebase/workflows/wiki-lint.md. Do not edit directly. -->

# /wiki-lint

Read-only health check for the repository-local wiki.

Requires the wiki maintainer skill. Respect `<wiki-root>/SCHEMA.md`.

## Step 0 - Resolve the wiki root

In these instructions, `<wiki-root>` is this repository's wiki directory,
relative to the repository root (`wiki` by default). Resolve it once, before
anything else, use the resolved value in every wiki path, and state it:
`Wiki root: <value>/`.

1. If your context contains a line `Codebase Wiki LLM: wiki_root: <value>`
   (added when the session started) and you have not created or changed the
   wiki root during this session, use `<value>`.
2. Otherwise, if `.wikidir` exists at the repository root, read that file
   directly: its first non-empty line is the folder name. Do not look for it
   with a file search: searches skip hidden and gitignored files.
3. Otherwise, if `wiki/SCHEMA.md` exists, `<wiki-root>` is `wiki`.
4. Otherwise the repository has no wiki yet.

The value must be a single directory name matching
`^\.?[A-Za-z0-9]([A-Za-z0-9._-]*[A-Za-z0-9_-])?$` (no trailing dot) and must
not be one of `.git`, `.github`, `.claude`, `.codex`, `.agents`, `.agent`,
`.gemini`, `.opencode`, `.obsidian`, `.vscode`, `node_modules`, `.wikidir`,
compared case-insensitively. If it breaks these rules or names a directory
that does not exist, stop and tell the user without guessing another location.

## Step 1 - Preconditions

- If Step 0 found no wiki, tell the user to run `/wiki-init` first.
- Prefer git over mtimes when available.

### Deterministic structural validation first

Before gathering semantic facts, locate `scripts/validate-wiki.py` inside the
installed wiki maintainer skill and run:

```sh
python3 <maintainer skill>/scripts/validate-wiki.py <wiki-root>
```

This optional check requires Python 3.10+ with its standard library only.
First check `python3 -c 'import sys; sys.exit(sys.version_info < (3, 10))'`.
If Python is missing or older, explicitly report "deterministic structural
validation skipped: Python 3.10+ unavailable" and continue the agent's
read-only review. Never install Python implicitly or claim this check passed
when it did not run.

Exit 0 means the documented structure passed, 1 means file/line findings,
and 2 means invocation/configuration failed. Include failures or findings in
the report and continue the read-only semantic checks; do not label an exit 2
as passing. The standalone script checks scalar frontmatter and indented
source lists, dates, confidence, repository-relative sources, standard inline
and reference Markdown link targets, the Core map, tracker IDs, continuity
sections and baton structure, and explicit green/black closure claims.
It ignores fenced examples and external links. It does not parse arbitrary
YAML or every Markdown extension, read private terms, verify human authority,
run evidence commands, or assess staleness and truth of claims.
Missing/unterminated frontmatter is one finding per page; links and continuity
checks still run. An unreadable Open tracker produces a single explicit
`references not checked` finding for dependent handoff IDs; check the baton
fields independently. Deferred adoption gaps keep exit 1 and are never a pass.

Lines starting with `upgrade:` say the wiki format is older than this plugin's format (SCHEMA `format_version` missing or lower, or a structure this version expects
is absent). They never change the exit code. Report them under `Format` and
suggest `/wiki-init --adopt <wiki-root>`; do not fix them during lint.

Lines starting with `info:` never change the exit code. Report the two
handoff ones (`No open work.` with open rows, baton task closed in the
tracker) under `Handoff` and suggest `/wiki-sync`.

## Step 2 - Gather facts

Read:

1. every wiki page frontmatter;
2. `<wiki-root>/SCHEMA.md`;
3. the `index` page;
4. current in-scope source/config/project files;
5. git status and recent commits;
6. root-level legacy docs listed by the schema;
7. SCHEMA `## Project profile` and `## Budgets`;
8. `.private-terms` (existence only, never its content), `.gitignore`,
   `git config core.hooksPath`, and the hooks folder
   `$(git rev-parse --git-path hooks)`;
9. file sizes from `wc -c`.

Skip files matched by SCHEMA `## Excluded paths`; report their count once as
`info`.

Do targeted source reads only where needed to verify claims.

## Step 3 - Checks

Find pages by Core map role (`index`, `log`, `log-archive`, `tracker`,
`decisions`, `risks`, `context`, `handoff`, `troubleshooting`, `glossary`) or
from the topic pages listed in SCHEMA `## Topics`.

Find checked sections by their `<!-- wiki:<id> -->` marker, or by the English
template heading in pages without markers. Flag a `context`, `handoff` or
`tracker` section found by neither, naming the marker to add.

If SCHEMA has no `## Core map` or no `format_version`, or the validator prints `upgrade:` lines, read the maintainer skill's `references/legacy-adoption.md` before continuing.

In an adopted wiki (also one already at the current format), rules added in
0.9.0 for code state on log entries and `## Approval` on decisions apply to
content written after the wiki adopted them. Summarize those older omissions
once as counts (for example `12 log entries without code state`), respecting
the Decisions exception below and the local log policy. Required metadata,
readable tracker layouts and completion proof are not exempted from
validation. Missing legacy criteria remain recovery gaps; normalizing columns
or adding metadata does not make old outcomes newly verified. Group gaps
without duplicating deterministic findings.

### Core map

Flag roles pointing to missing files and broken relative links. A SCHEMA
without `## Core map` is a v1 wiki (see the legacy file above). A Core map
row `activity (v1)` left by a v1 adopt is part of the log until merged:
suggest merging it.
An absent `log-archive` directory is a valid reservation until first use;
flag unsafe paths, files or dangling symlinks blocking its creation instead.

### Staleness

For each page, validate its `source_commit` as a resolvable commit and ancestor
of HEAD before using a revision range (the checks in `/wiki-sync` Step 2).
For usable baselines, read `git diff <resolved-commit>..HEAD -- <source>` for
its listed sources and judge the impact: flag the page when a change can affect what it
says (an interface, contract, command, config key or described behavior) and
name the affected claims; ignore cosmetic changes. Also flag:

- listed sources that are missing;
- confidence `low`;
- as signals to check, not verdicts: five or more commits touching listed
  sources since `source_commit`, or `generated.at` (falling back to legacy `updated`) older than schema policy.

Stale verified (warning): for each `verified` entry, with `commit`, it is
stale when `git log <commit>..HEAD -- <sources>` is non-empty; without, when
`git log --since=<at> -- <sources>` is non-empty. An unresolvable commit or an
`at` that is not a datetime is `info`: freshness undetermined. A page counts
as stale verified when every entry giving its trust tier is stale (for
human-reviewed, every `human:` entry); one fresh entry of that tier clears it.
Name the actor and the changed sources. Never change the tier and never edit
`verified`.

Missing metadata or an unavailable baseline means staleness is not
established. Report that gap, inspect current sources where useful, and do
not treat an invalid Git range as no changes. A metadata edit date is not a
verification date for old claims.

### Drift

Flag claims contradicted by code, tests, configs, CI, or current project docs. If the
`codebase-wiki` MCP server is connected, call `check_symbol_drift` (and
`search_code` when needed) as an additional signal for symbols cited in wiki
pages that moved or disappeared from their listed `sources:`.

### Orphans

Flag pages not linked from `index` or another useful page. Ignore `index`,
`SCHEMA.md`, `log`, `log-archive`, and an `activity (v1)` row.

### Gaps

Flag important source areas, public interfaces, tests, config, operations,
project state, or handoff context that should be documented but is not.

### Engineering quality

Flag module pages missing important sections such as invariants, safe-change
guidance, verification, related tests, or failure modes when evidence exists.

Flag `context` when it lacks a project snapshot, main areas, non-negotiable
rules, setup/test/lint/build commands when evidence exists, files to read
first, or links to important pages.

### Evidence

Apply SCHEMA `## Evidence` and `## Log format` by claim type. Flag verifications with no command,
no date or no code state in the project's permitted representation, command output with no command,
descriptions with no precise source, `accepted` decisions with no recorded
approval (respect the legacy exception under Decisions), risks with no stated
assumption, and example output placed next to
real output. A `⚠️ NOT VERIFIED` without a reason is a finding too.

### Verified facts

Flag `Verified Facts` rows whose evidence sources changed after the
verification date (`git log --since=<date> -- <source>`) and are not marked
`⚠️ TO RE-VERIFY`; list the rows marked `⚠️ TO RE-VERIFY` as work to re-check.

### Single status

Flag status icons outside `tracker` (except pages that declare another
meaning at the top), IDs cited but missing from `tracker`, duplicated IDs,
and IDs reused for a different task.

Flag Open rows without status, evidence, or next verification.

Flag Open rows without `Done when`, Done rows without `Criteria met` or
evidence, and Done rows without Status (legacy rows: see the legacy file).

Flag 🟢 rows with unproven criteria, including an explicit unproven human
closure; 🟢 always means all criteria are proven. Flag ⚫ rows without
`closed by <person> YYYY-MM-DD; not proven: <what>` in `Criteria met` or
without evidence of the explicit human closure. A closed-but-unproven claim
never supplies verification proof.
Preserve unresolved historical terminal rows for human resolution; do not
silently reopen or relabel them during adoption or unrelated sync. Their
missing evidence still prevents declaring a fully validated wiki.

Flag Proposals with an ID or a status icon, and external issue or PR state
copied as status. IDs cited elsewhere are references, not duplicate
definitions; each ID is defined only once across Open and Done.

### Decisions

Flag decision files whose `status` is not `proposed`, `accepted`, `rejected`
or `superseded by NNNN`; `accepted` decisions without an `## Approval` naming
who, where and when (a decision accepted before this rule may read `Approval
not recorded.`); and reasons stated with no source (they should read
`Reasons not recorded.`), and rejected alternatives stated without evidence
(they should read `Alternatives not recorded.`). A new agent idea stays
`proposed`; an already approved choice may be recorded directly as `accepted`
with its authority, without another request to document it.

### Handoff

Flag `handoff` when five or more commits happened since it last changed.

Flag `handoff` when it lacks current work state, last completed step, a
baton for the next agent, prioritized next tasks, blockers and risks,
commands already run with results, work not to redo, or (when git is
available) branch, last commit, and worktree state. Flag baton tasks lacking
tracker IDs, start files, done criteria, a verification command or
`Not verified - <reason>`, or notes when blocked or risky.

Flag activity status duplicated in the handoff; current work state should
refer to `Tracker IDs`. Preserve Git state and evidence-backed next steps.

Flag claims about project state, git state, completed work, verification, or
sources that are not supported by source files, command results, git data, or
linked pages.

A baton holding `No open work.` with no task rows is valid; flag it only when
the tracker has open rows.
When Open IDs cannot be read, report that tracker references could not be
checked; do not turn each baton reference into an allegedly nonexistent task.

### Budget

Measure with `wc -c`. Thresholds come from SCHEMA `## Budgets`; the
core read is the agent entry file (CLAUDE.md/AGENTS.md if present), `SCHEMA.md`, `index`, `context`, `handoff`, `tracker`, `risks`, `troubleshooting`, `glossary` and the last 10 `log` entries;
a closed phase is judged
from the project division in SCHEMA `## Project profile`. Flag any page over the single-page budget; the
core read over its budget (list each file's size); `log` over its
budget or holding entries of a closed phase. Suggest the page split; for the log, say that the next `/wiki-sync` archives it.

### Confidentiality

Read `Sensitive data` from SCHEMA `## Project profile`. When it is `no`, skip
this section silently. When it is `yes`:

- run the maintainer skill's `scripts/check-private-terms.sh --all` and
  report its `file:line` and `file name:` output (never print the terms);
- flag a missing `.private-terms`;
- flag local-only paths that `git check-ignore -q` does not ignore;
- check the pre-commit hook. Let `H=$(git rev-parse --git-path hooks)`.
  If `git config core.hooksPath` is set, report "hook manager in use: verify
  the call line is configured" instead of installed or missing. Otherwise the
  hook is installed only when EITHER `$H/pre-commit` is the forbidden-terms
  script (`grep -q "private-terms" "$H/pre-commit"` and it contains the usage
  string `check-private-terms.sh [--staged|--all]`), OR
  `$H/check-private-terms.sh` exists AND
  `grep -q check-private-terms.sh "$H/pre-commit"` succeeds. Flag everything
  else (no hook, e.g. a fresh clone; an unrelated pre-commit without the call
  line; the script present but never called). Do not install it: print the
  exact commands in the report. With no pre-commit hook:
  `cp <maintainer skill>/scripts/check-private-terms.sh "$(git rev-parse --git-path hooks)/pre-commit"`
  and `chmod +x "$(git rev-parse --git-path hooks)/pre-commit"`. With an
  existing one: copy the script to
  `"$(git rev-parse --git-path hooks)/check-private-terms.sh"`, `chmod +x` it,
  and add `sh "$(git rev-parse --git-path hooks)/check-private-terms.sh" || exit 1`
  to the hook. `/wiki-init` offers the same as "install/repair the
  forbidden-terms hook only".

### Contradictions

Flag disagreements across topic pages, `decisions`, `risks`, `context`,
`tracker`, and source evidence.

Flag divergences between current behavior and a human requirement that
`risks` does not record (maintainer skill `## Conflicts`).

### Legacy docs

For root-level legacy docs, propose retirement only when content is absorbed.
Never delete.

### Frontmatter hygiene

Flag frontmatter issues:

- missing `type` or `description`: warning for new pages, `info` for legacy pages that predate OKF-lite schema;
- `type` differing from SCHEMA `## Page types` or the folder default: `info`
  (an explicit per-page override is legal);
- invalid `status`: error if present and not one of `draft`, `stable`, `deprecated`; decision records use `proposed`, `accepted`, `rejected`, `superseded by NNNN` instead;
- invalid `generated.by`: warning if not in actor format (`<host>/<model>`, `human:<id>`, or `process:<id>`);
- deprecated link target: warning if a `deprecated` page is linked by an active `stable` page;
- general hygiene: missing mandatory fields (`title`, `sources`, `confidence`), invalid timestamps, invalid confidence level (`low|medium|high`), or missing source files.
Sources name concrete repository-relative files or directories, including
resolved Core map paths; SCHEMA is configuration and need not list sources.
Group adopted pages without frontmatter by count and paths, one root finding
per page; do not repeat missing-field/date/confidence checks for absent
metadata or count the deterministic finding twice. Sources are supporting
evidence, not a mechanical copy of every link in old prose. Report gradual
recovery as incomplete validation, including when structural adoption succeeded.

## Step 4 - Report

Compute derived trust tiers:
- `unverified`: pages without `verified`;
- `machine-confirmed`: pages verified only by non-human verifiers (`process:<id>`, etc.);
- `human-reviewed`: pages with at least one `human:<id>` verifier.

Produce a concise markdown report:

```markdown
# Wiki Lint Report - YYYY-MM-DD

## Summary
<N> issues across <M> pages.
- Core map: <n>
- Stale: <n>
- Drift: <n>
- Orphans: <n>
- Gaps: <n>
- Engineering quality: <n>
- Evidence: <n>
- Verified facts: <n>
- Single status: <n>
- Decisions: <n>
- Handoff: <n>
- Budget: <n>
- Confidentiality: <n>
- Contradictions: <n>
- Legacy: <n>
- Frontmatter: <n>
- Format: <n upgrade lines> (format_version <value or missing>)
- Trust: unverified <n>, machine-confirmed <n>, human-reviewed <n> (stale verified <n>)

| Scope | File | Size | Limit |
| --- | --- | --- | --- |
| ... | ... | ... | ... |

## Findings
...

## Suggested follow-ups
...
```

## Step 5 - Read-only by default

Do not edit the wiki during lint. If the user explicitly asks to save the
report, write it under `<wiki-root>/lint-reports/` and append to the `log` page.

## Guardrails

- Do not modify source files.
- Do not delete or move legacy docs.
- If there are zero issues, say so plainly.
