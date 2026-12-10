---
name: wiki-ingest
description: Deep-dive into a file, directory, feature, or topic and update the wiki. Use when the user says /wiki-ingest, wiki ingest, document this area in the wiki, or asks to add source knowledge to the codebase wiki.
---

<!-- Generated from codebase/workflows/wiki-ingest.md. Do not edit directly. -->

# /wiki-ingest [path]

Deliberate, focused update of the wiki based on a specific file, directory,
feature, or topic.

Argument:

- `[path]` can be a file path, directory, or topic.
- If omitted, ask what to ingest.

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
- If `<wiki-root>/SCHEMA.md` is missing, use defaults and warn the user.

## Step 2 - Resolve the target

- If the argument is an existing file or directory, use it.
- If it is a topic, search for relevant files, recent commits, tests, docs, and
  config. Ask only if ambiguous.
- If the `codebase-wiki` MCP server is connected, use `search_code` to locate
  relevant source files for a topic before broad grepping.
- Announce the resolved target before editing.

## Step 3 - Read evidence

Read the target and enough related files to understand it:

- directly relevant source files;
- imported/required files one level deep when needed;
- related tests;
- relevant config, migrations, CI, README, or project docs;
- existing wiki pages that mention the target.

Record key functions, types, flows, invariants, decisions, dependencies,
verification commands, and failure modes.

## Step 4 - Determine affected pages

Locate core pages through SCHEMA `## Core map`. If SCHEMA has no `## Core map` or no `format_version`, or the validator prints `upgrade:` lines, read the maintainer skill's `references/legacy-adoption.md` before continuing.

Consider:

- the `index`, `context`, `handoff`, `tracker`, `decisions`, `risks`,
  `troubleshooting` and `glossary` pages, and the `log`;
- the topic pages listed in SCHEMA `## Topics`;
- `modules/<area>.md`.

A new topic page must be listed in SCHEMA `## Topics`: add the row.

List affected pages to yourself before editing.

## Step 5 - Update pages

For each affected page:

1. Read the current page.
2. Make the minimum accurate edit.
3. Update frontmatter: `title`, `type`, `description`, `status`,
   `generated`, `sources`, `source_commit`, `confidence`. Take `type` from
   SCHEMA `## Page types`, else the folder default. Set `generated` only when
   the page's claims changed (maintainer `generated:` rule). Never ingest a file
   matched by SCHEMA `## Excluded paths` as a page.
4. Add supersession notes when correcting old claims.
5. Preserve and add relative links where useful.

Every claim follows SCHEMA `## Evidence`. Resolve template source placeholders
to concrete repository-relative paths using the confirmed wiki root and Core
map before writing new pages.

Record already approved decisions as `accepted` with who, where and when under
`## Approval`, without requesting permission again to document them. New
unresolved ideas remain `proposed`; never infer approval or invent reasons
or rejected alternatives.

For terminal tracker rows, use 🟢 only when every `Done when` criterion is
proven. Explicit human closure without proof is ⚫ with
`closed by <person> YYYY-MM-DD; not proven: <what>` in `Criteria met` and its
source in `Evidence`; otherwise the row stays Open.

If creating a module page, use the module quality bar from the maintainer skill.

If ingest changes project status, architecture decisions, active work, next
tasks, blockers, or verification commands, update:

- `tracker`;
- `context` when onboarding facts, commands, risks, invariants, or
  read-first files changed;
- `handoff` when the next coding task, plan, blocker, git state, or
  verification state changed.

Keep `handoff` task-oriented. Its baton table (marker `<!-- wiki:baton -->`)
must keep tracker IDs, start files, done criteria, and verification commands
for each next task. Its current work state cites `Tracker IDs`; activity
status remains in the tracker.

## Step 6 - Update index and log

Update `index` for any page added, removed, renamed, or materially retitled.
When the ingest creates the owner page of a topic, add its row to the
`<!-- wiki:owners -->` table; if the topic already has an owner page, update
that page instead of describing the topic again.

Append one entry to `log` in SCHEMA `## Log format`, author `agent`, recording
the target, pages created and updated, notable changes, and follow-up.

## Step 7 - Report

Tell the user:

- what was ingested;
- pages created and updated;
- important findings;
- follow-up recommendations.

## Guardrails

- Never modify source code.
- Never delete pages during ingest; flag redundancy for lint.
- If more than half the wiki needs rewriting, stop and recommend a deliberate
  reorganization.
- Keep confidence honest.
