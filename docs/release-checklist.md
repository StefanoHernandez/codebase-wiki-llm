# Release checklist

## 0.16.1 Antigravity start hook, fail-closed private terms, MCP workflow hints

Branch `dev`.

- [x] `bash scripts/run-tests.sh` exit 0 (validator, private-terms, remind-wiki-sync, hook wiring).
- [x] `python3 canonical/codebase/scripts/validate-wiki.py --json wiki` exit 0, 0 findings.
- [x] CI green on ubuntu + macOS, Python 3.10 and 3.x: https://github.com/StefanoHernandez/codebase-wiki-llm/actions/runs/48526316856
- [x] Main fast-forward, tag `v0.16.1` and push (`255cede`).

## 0.16.0 budgets, whole-word private terms, legacy rules, plugin wiki

Spec: `docs/superpowers/specs/2026-11-18-release-0.16.0-design.md`; plan:
`docs/superpowers/plans/2026-11-18-release-0.16.0.md`. Branch `dev`.

- [x] `bash scripts/run-tests.sh` exit 0 on Linux (224 validator fixtures, 11
  new private-terms cases, 4 new reminder-hook cases), gawk only.
- [x] Field-test references replaced in current files;
  `check-private-terms.sh --all` exit 0 and no whole-word hit.
- [x] `python3 canonical/codebase/scripts/validate-wiki.py wiki` exit 0, no
  `upgrade:` line.
- [x] CI green on ubuntu + macOS, Python 3.10 and 3.x (BSD awk for the
  `\uXXXX` decoder): https://github.com/StefanoHernandez/codebase-wiki-llm/actions/runs/44302892992
- [x] Whole-branch review (independent reviewer): no Critical; adopted-wiki
  recovery rules restored in `/wiki-lint`, unsupported figure removed from
  decision 0002; minors deferred.
- [x] Main fast-forward, tag `v0.16.0` and push (Stefano: "se funziona portalo
  su main"). Remote verified with `git ls-remote` on 2026-11-18: main, dev and
  peeled `v0.16.0` at `eef6bfa`; tag object `e8c8dcc`.
- [ ] After the push: `agy plugin install` to refresh Antigravity.
- [ ] App aligned with 0.16.0 (wiki T2), deferred by Stefano.

## 0.14.1 context rule without `search_wiki`

- [x] `bash scripts/run-tests.sh` exit 0 on macOS with `.venv` first on PATH; generated
  packages refreshed, `search_wiki` left only in the 0.13.1 changelog.
- [x] CI green on all four matrix jobs (tag run):
  https://github.com/StefanoHernandez/codebase-wiki-llm/actions/runs/43415192161
- [x] Released on Stefano's request (2026-11-13), together with app 0.5.1.

## 0.14.0 tracker dependencies

Spec and plan in the app repo: `docs/superpowers/specs/2026-11-12-tracker-dipendenze-design.md`,
`docs/superpowers/plans/2026-11-12-tracker-dipendenze.md`. Branch `feat/tracker-deps`.

- [x] `bash scripts/run-tests.sh` exit 0 on macOS with `.venv` first on PATH (10 new
  `deps` validator cases: unknown ID, self, two- and three-task cycle, external text,
  ID in backticks, Done column, translated tracker).
- [x] Field-test wiki copy: output of 0.13.1 and 0.14.0 identical apart from the version
  in the `upgrade:` hint; no dependency findings (T17, T18, T20–T23 exist; `TRR` and
  `distribution received` are external).
- [x] CI green on all four matrix jobs (tag run):
  https://github.com/StefanoHernandez/codebase-wiki-llm/actions/runs/43395066612
- [x] Merged to `main`, tagged `v0.14.0` and pushed on Stefano's go-ahead (2026-11-13).

## 0.13.0 review fixes

Plan: `docs/superpowers/plans/2026-11-11-review-fixes-0.13.0.md`. Branch
`fix/review-0.13`.

- [x] `bash scripts/run-tests.sh` exit 0 on macOS (210 `PASS` lines from
  `scripts/test-wiki-validator.py`, including JSON, template-wiki and encoding
  cases; CI matrix ubuntu + macOS, Python 3.10 and 3.x).
- [x] CI green on all four matrix jobs:
  https://github.com/StefanoHernandez/codebase-wiki-llm/actions/runs/42933448743
- [ ] macOS locally: run the suite with a Python ≥3.10 `python3` first on PATH
  (`PATH="$PWD/.venv/bin:$PATH" bash scripts/run-tests.sh`).
- [ ] Field-test wiki comparison (reviewer, Stefano's Mac): 0.12.0 vs 0.13.0
  stdout/stderr on a copy.
- [ ] Whole-branch review on `fix/review-0.13`.
- [ ] Merge to `main`, tag `v0.13.0` and push (on explicit go-ahead).

## 0.12.0 format version

Spec: `docs/superpowers/specs/2026-11-10-format-version-design.md`. Derived
from the field-test wiki (the most complete wiki made with 0.11.0) and from the
desktop control panel, which reads wikis only at the declared format.

- [x] `bash scripts/test-wiki-validator.sh`: 149 validator fixtures (34 new:
  18 upgrade, 14 marker, a numbered-layout before/after scenario and upgrade
  lines beside findings) on the canonical script and the four byte-identical
  distributions. `check-generated`, generators (now also `FORMAT_VERSION` ==
  `VERSION`), resolve-wiki-root, private-terms, reminder and hook checks pass.
- [x] `test-check-generated.sh` and `test-agent-handoff-validator.sh` fail on
  macOS on main too (GNU-only `tar --ignore-failed-read` and `sed -i`); closed
  by 0.13.0 (CI matrix:
  https://github.com/StefanoHernandez/codebase-wiki-llm/actions/runs/42933448743).
- [x] Application scenario on a copy of the field-test wiki: 7 `upgrade:` lines
  before; after the Step 4 format upgrade (ADR status to frontmatter,
  `## Approval`, Done `Status` with legacy rows 🟢, `## Page frontmatter`,
  `format_version: 0.12.0`) none remain and the other findings are unchanged.
- [x] Whole-branch review (independent reviewer): no Critical. Fixed: the
  `format_version` rule could never be satisfied (now raised when the only
  lines left are about `format_version`); decision `status` values exempt
  from the page-status lint rule; documented `upgrade:` line shape; translated
  SCHEMA sections get a marker, not a second section; upgrade suffix names
  the real wiki path; a newer wiki gets only "update the plugin"; tracker ID
  checks skipped with a finding when Done is unreadable; exact English column
  order for owners and risks; severity tokens case-sensitive; no inferred ⚫.
- [x] Main fast-forward, `v0.12.0` tag and push: `main`, `dev` and peeled
  `v0.12.0` at `a5f0a6d`.
- [ ] Real-host trial: `/wiki-init --adopt` on the field-test wiki itself.

## 0.11.0 field feedback

Addresses the field report on 0.10.0 (okf-lite) applied to an adopted
numbered wiki on 2026-10-27. Spec:
`docs/superpowers/specs/2026-10-27-okf-field-feedback-design.md`, checked
against OKF v0.2 upstream at `ad30107` (timestamps stay datetimes; staleness of
`verified` is reported beside the trust tier, never lowering it).

- Validator: optional SCHEMA `## Excluded paths` (files skipped, one `info`
  line, SCHEMA/Core map not excludable) and `## Page types` shape check.
- Workflows: `type` from `## Page types`; lint *Stale verified*; sync updates
  `generated` only on claim changes and replaces touched `unknown` cells.
- Feedback 4 (tracker findings hidden behind handoff errors) not reproduced:
  `run()` validates the tracker unconditionally and before the handoff.

- [x] `bash scripts/run-tests.sh` exit 0: 115 validator fixtures (13 new) on
  the canonical script and the four byte-identical distributions, plus the
  generator, continuity, reminder, privacy and hook checks.
- [x] Application scenario (not a real-host trial): numbered wiki with
  `00-project/`, `adr/`, `50-benchmark/` and a raw report under
  `results/run-data/`. Validator exit 0 with `info: 1 paths excluded by
  SCHEMA`; Page types resolve Project/Decision/Plan and fall back to defaults;
  the lint git check finds the source commit after `verified.at`.
- [x] Whole-branch review (independent reviewer): no Critical; two Important
  doc ambiguities (glob semantics, `generated` criterion) fixed, minors deferred.
- [x] Main fast-forward, `v0.11.0` tag and push (on explicit go-ahead).
  Remote verified with `git ls-remote` on 2026-10-27: main, dev and peeled
  `v0.11.0` at `acace6e251b139c7a3a8aacac10c261591e4ff3e`; annotated tag object
  `b71936b365a710edb32929ec2f7bac038a4e3728`. Later documentation-only commits
  may advance main without changing the tagged plugin files.
- [ ] Real-host trial: rerun on the reporting wiki and record lint/sync output.

## 0.9.2 adoption compatibility patch

This patch addresses the adoption feedback forwarded by Stefano on 2026-10-01.
The reported shape (47 pages without metadata, older tracker columns, absent
archive) was reproduced in a synthetic fixture, not by inspecting the target
project. The 0.9.1 validator produced 431 findings; the corrected fixture
expects 50 root/gap findings and exit 1, retaining incomplete validation.

- [x] Full automated suite passes on the patch commit.
- [x] Independent code review and workflow application scenarios complete;
  material findings resolved.
- [x] Main and `v0.9.2` pushed; remote SHAs verified.

Verified on 2026-10-02 at release commit
`ce3b4a934afdd0666a0caa8c3334c5d6c7a6325a`:
`bash scripts/run-tests.sh` exited 0, including 102 validator fixtures on the
canonical script and all four byte-identical standalone distributions, plus
the existing generator, continuity, reminder, privacy and hook checks.
Independent read-only code review found no unresolved material issues.
Five workflow application scenarios covered gradual adoption, explicit
re-adoption, a hash-free log, rewritten history and incomplete full recovery;
the historical-closure ambiguities they found were corrected and rechecked.
These application exercises are not real-host trials.

Remote verification confirmed main and peeled `v0.9.2` at the release commit
above; the annotated tag object is
`ce3d24fb4eac96b5d0b91edb3ef2afe4a33f6a78`. Later documentation-only commits
may advance main without changing the tagged plugin files.

Following Stefano's requested ordering, automated checks and publication
precede further real-project trials. The forwarded adoption attempt is
evidence of defects in 0.9.1, not proof that the corrected workflows work on
all hosts. Real-host compatibility rows below remain pending.

Next field trial: rerun `--adopt` on the existing numbered wiki without
rebuilding it, preserve the log's hash policy, confirm only the desired
tracker/metadata recovery, then record actual lint results and sync coverage.

## 0.9.1 release record

For Codebase Wiki LLM **0.9.1**, Stefano requested the following order:
automated checks and whole-branch review, integration and main/tag push,
then real-host field trials. All real-host rows below are explicitly
**pending** until those user trials; they are not prerequisites for this
patch's main push and are not reported as passed.

Record each trial on **Codex, Claude Code and Antigravity** in a real session
on a real project. Other harnesses (generic Agent Skills) come later.
Scripted tests and subagent runs do not replace these rows; record them
separately. This exception documents the requested 0.9.1 sequence rather
than changing the evidence needed for real-host compatibility claims.

## Automatic

- [x] `bash scripts/run-tests.sh` passes on the release commit.
- [x] Whole-branch review passes; material findings are resolved.
- [x] Main and `v0.9.1` pushed; remote SHAs verified before user field trials.

## Per host (real session)

Record host, host version, OS, date and commit for each run.
Current state: **pending on all three hosts; trials follow the main push**.

| Step | Codex | Claude Code | Antigravity |
| --- | --- | --- | --- |
| Install from the branch; the four commands or skills appear | | | |
| `/wiki-init` on a repo without docs: one-message survey (7 items, language asked), wiki written | | | |
| `/wiki-init --adopt <folder>` on a repo with docs: compatibility scope proposed, pages mapped in place, markers added, gaps explicit; optional moves accepted or skipped, respecting an earlier no | | | |
| Explicit `--adopt` on an already mapped wiki: recover approved gaps in place without rebuilding the scaffold | | | |
| Adopt older pages without frontmatter and a custom tracker: gradual recovery preserves evidence and IDs, reports incomplete validation, and does not fabricate historical closure | | | |
| New session: `wiki_root` and `new context` lines (Codex, Claude Code) or the rule (Antigravity); the agent reads the core once | | | |
| Change code, send another message: the note appears once and does not block | | | |
| Antigravity: the note appears once per turn (initialNumSteps stays constant within a turn) and a quiet hook's {} output is accepted | n/a | n/a | |
| Codex: SessionStart and UserPromptSubmit plugin hooks run (${CLAUDE_PLUGIN_ROOT} resolves) | | n/a | n/a |
| `/wiki-sync`: log entry in project format, tracker row, handoff; first actual archive creates its directory and archiving follows budget | | | |
| Hash-free log policy or rewritten Git history: sync preserves conventions, validates anchors and reports incomplete coverage without a false nothing-to-do | | | |
| Switch participant or host mid-task: the next agent continues from the handoff without redoing work | | | |
| `/wiki-lint`: report with no false alarms on a healthy wiki | | | |
| `/wiki-lint`: installed deterministic validator runs; missing or older Python explicitly skips it while read-only review continues | | | |
| Edit a source twice with wiki coverage between edits: second edit prompts a new note | | | |
| Human unproven closure stays ⚫ with authority and evidence; verified completion stays 🟢 | | | |

## Field measures (compare with the situation before the plugin)

- Time to orient and reach the first verified change.
- Stale or contradicted claims found by `/wiki-lint`.
- Analyses or attempts repeated after a handoff.
