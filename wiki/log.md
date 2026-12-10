---
title: Log
generated: { by: antigravity/unknown, at: 2026-12-10T10:43:00Z }
sources:
  - wiki/SCHEMA.md
  - CHANGELOG.md
source_commit: 255cede
confidence: high
---
# Log

## 2026-11-18 · Plugin wiki created; field-test references removed; 0.16.0 changes · agent
- What: created this wiki with the plugin's own `/wiki-init` (new wiki, Sensitive data yes); replaced field-test project references with generic wording in current files; added `=term` whole-word private terms, `\uXXXX` decoding in the reminder hook, and `references/legacy-adoption.md`.
- Evidence: `bash scripts/run-tests.sh` → exit 0 @94f5dc0; `sh canonical/codebase/scripts/check-private-terms.sh --all` → exit 0 @94f5dc0
- IDs: T1

## 2026-11-18 · 0.16.0 whole-branch review fixes · agent
- What: independent review found no critical issue; recovery rules for content older than an adoption moved back to `/wiki-lint` (they apply to adopted wikis already at the current format, where the legacy trigger does not fire); decision 0002 lost an unsupported line count; CHANGELOG corrected. Stefano asked to bring 0.16.0 to `main` if CI passes.
- Evidence: `bash scripts/run-tests.sh` → exit 0 @22e3c85; `python3 canonical/codebase/scripts/validate-wiki.py wiki` → passed @22e3c85
- IDs: T1

## 2026-11-18 · 0.16.0 published · agent
- What: CI green on ubuntu and macOS; `main` fast-forwarded to `dev`, annotated tag `v0.16.0` pushed, as Stefano asked. T1 closed 🟢.
- Evidence: CI run 44302892992 → success on 4 jobs; `git ls-remote origin` → main, dev, `v0.16.0^{}` at `eef6bfa`
- IDs: T1, T2

## 2026-11-18 · Desktop app aligned, 0.7.7 published · agent
- What: the app takes whole-word private terms, the 0.16.0 validator and the 30/100/30 KB budget fallbacks; its field-test references are gone. App 0.7.7 published as latest, as Stefano asked. T2 closed 🟢.
- Evidence: app CI run 44315200732 → test and three builds success; `latest.json` lists darwin-aarch64, windows-x86_64, linux-x86_64; app `main` pushed at `710a24c`
- IDs: T2

## 2026-12-10 · Wiki sync for hooks, private-terms hardening, and MCP hints · agent
- What: synced `architecture.md`, `work-tracker.md`, and `handoff.md` with `851a8e3` (`remind-wiki-sync.sh` Antigravity `wiki_root` output, `check-private-terms.sh` symlink/unreadable/non-ASCII/`--all` hardening, and `codebase-wiki` MCP hints in `wiki-ingest.md` and `wiki-lint.md`).
- Evidence: `bash scripts/run-tests.sh` → exit 0 (`private-terms tests passed`, `remind-wiki-sync tests passed`, `hook wiring tests passed`) @851a8e3
- IDs: none

## 2026-12-10 · Release 0.16.1 · agent
- What: released `0.16.1` (`v0.16.1`) with Antigravity `wiki_root` turn-1 output (using POSIX `awk` for macOS BSD compatibility), fail-closed/Unicode/untracked `check-private-terms.sh`, and MCP hints in `/wiki-ingest` and `/wiki-lint`; moved `test-private-terms.sh` exit check after cases (a)-(d).
- Evidence: CI run 48526316856 → 4/4 matrix jobs success (ubuntu & macOS, Python 3.10 & 3.x) @255cede; `git ls-remote origin` → `main`, `dev`, `v0.16.1^{}` at `255cede`
- IDs: none
