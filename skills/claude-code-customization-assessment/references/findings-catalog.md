# Findings Catalog

A checklist of recurring issues in Claude Code customization implementations. For each,
confirm against the actual files (with line numbers) and current official docs before
reporting. Map each confirmed issue to a severity using the
[severity rubric](./severity-rubric.md).

## A. Architecture & Design

- **A1. Subagent-per-task sprawl.** A separate custom subagent built for nearly every task.
  Most should be **skills** (on-demand workflows) or standing rules in **`CLAUDE.md`**.
  Reserve subagents for genuine context isolation, a distinct persona, or role-based tool
  restriction.
- **A2. Swiss-army subagents.** A single subagent granted broad `tools` trying to do
  everything. Split by role or convert to skills.
- **A3. Wrong primitive.** Standing standards modeled as a slash command, one-off tasks
  modeled as a subagent, multi-step workflows crammed into a single `CLAUDE.md` paragraph
  instead of a skill. Match primitive to purpose.
- **A4. No shared foundation.** No repo-root `CLAUDE.md` establishing common standards, so
  every subagent/skill re-states them.
- **A5. MCP used where a script would do.** An MCP server stood up for a narrow,
  deterministic, single-repo task that a bundled skill script would serve more simply and
  with less operational overhead.

## B. Frontmatter & Format Correctness

- **B1. Fenced frontmatter.** Frontmatter wrapped in ` ```markdown ` … ` ``` ` instead of
  raw `---` YAML delimiters. Silently breaks parsing.
- **B2. Invalid YAML.** Unquoted values containing colons, tabs, bad indentation, unquoted
  glob/list strings. Causes silent load failures or partial parsing.
- **B3. Missing/weak `description`.** The discovery surface for subagents and skills.
  Without a keyword-rich `description`, they are never auto-selected by Claude.
- **B4. Name/folder mismatch.** Skill `name` doesn't match its folder; subagent `name`
  inconsistent with filename.
- **B5. Wrong or unknown fields.** Frontmatter keys not supported by the primitive
  (silently ignored rather than erroring — easy to miss).
- **B6. Missing subagent `name`.** Subagent frontmatter without a `name` field, or with one
  containing spaces/colons, breaking invocation/routing.

## C. Subagent Leanness

- **C1. Bloated subagent files.** Persona files stuffed with business logic, coding
  standards, and long procedures. Keep subagents thin: role + boundaries + workflow. Move
  standards to **`CLAUDE.md`**, procedures to **skills**.
- **C2. Embedded guardrails.** Safety/guardrail rules duplicated inside each subagent
  instead of centralized in `CLAUDE.md` and referenced by all.

## D. Integration & Cost Efficiency

- **D1. AI for deterministic work.** Using high-effort/premium models to fetch or
  manipulate data that a script + CLI/MCP can do deterministically (e.g. reading work
  items). Wastes tokens/credits and adds nondeterminism. Prefer a skill script or MCP tool
  call.
- **D2. Redundant integration subagents.** Multiple subagents wrapping the same external
  system (e.g. three ticket-lookup subagents). Consolidate into one skill, one MCP server,
  or a small set of scripts.
- **D3. Over-pinned high-effort models.** Pinning `opus`/`effort: xhigh` where a
  smaller/default model or `model: inherit` suffices; no sensible fallback.

## E. Portability & Maintainability

- **E1. Brittle absolute paths.** Hard-coded machine/user paths (e.g. `C:\Users\...`,
  `/home/<user>/...`) to skills/scripts instead of relative paths or `${CLAUDE_PLUGIN_ROOT}`.
- **E2. Logic duplication.** The same instructions/guardrails/steps copy-pasted across
  multiple subagent or skill files. Extract into a single shared `CLAUDE.md` section or
  skill and reference it.
- **E3. Orphaned references.** Links to files/scripts that don't exist or moved.

## F. Capability Fit (surface & policy constraints)

- **F1. Relies on disabled features.** Uses/recommends plugins, hooks, MCP, or specific
  tools disabled via managed/enterprise `settings.json` policy.
- **F2. Unavailable on target surface.** Depends on a feature not available on the team's
  surface (e.g. a CLI-only capability assumed inside a more restricted integration).
- **F3. Non-portable across the team's surfaces.** Setup assumes one surface (e.g. CLI)
  when the team also uses the VS Code extension or JetBrains plugin, without accounting for
  surface-specific differences.

## G. Security

- **G1. Secrets in files.** Tokens/API keys/PATs committed in customization files,
  `.mcp.json`, or `settings.json`.
- **G2. Over-broad tool grants.** Subagents given unrestricted `Bash`, `Write`/`Edit`, or
  wildcard MCP access when a narrower list would do.
- **G3. Overly permissive `settings.json` permissions.** Blanket allow rules or missing
  deny rules for destructive/network-capable tools.
- **G4. Prompt-injection exposure.** Subagents/skills/hooks that ingest untrusted content
  (web pages, issues, chat messages) and hold write/execute tools with no guardrails against
  treating that content as instructions.
- **G5. Unvetted hook commands.** Hooks that shell out to scripts with destructive or
  network-calling behavior without review, or that fire on overly broad event matchers.
