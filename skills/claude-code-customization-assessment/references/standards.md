# Claude Code Customization Standards

The guardrails and quality standards the assessor applies. This reference is part of the
`claude-code-customization-assessment` skill (methodology). Keep individual subagent files
lean and let them reference these standards rather than restating them.

## Grounding & Evidence

- **Never assert a capability from memory.** Verify against the current official docs and
  cite the URL. Claude Code features change frequently.
- **Respect the team's surface(s) and managed constraints.** A recommendation that relies
  on a disabled or unsupported feature is invalid.
- **Every finding needs evidence** — the exact file and line.

## Architecture

- Prefer a **skill/CLAUDE.md-driven** design over a **subagent-per-task** design. Build a
  custom subagent only for genuine context isolation, a distinct persona, or role-based
  tool restriction.
- Establish shared standards once in the repo-root `CLAUDE.md`; do not repeat them in every
  subagent or skill.
- Match the primitive to the purpose: always-on standards → **`CLAUDE.md`**; one-off
  parameterized task → **slash command**; repeatable multi-step workflow with bundled
  assets/scripts → **skill**; isolated/role-restricted persona or context boundary →
  **subagent**; external tool/data access → **MCP server**; lifecycle automation
  (formatting, logging, blocking an action) → **hook**.

## Subagent Leanness

- Subagent files stay thin: **role + boundaries + short workflow**. No embedded business
  logic, coding standards, or long procedures.
- Put business logic, coding standards, and guardrails in **`CLAUDE.md`**; put procedures
  and bundled assets in **skills**. Reference them from the subagent.
- Grant the **minimal `tools` set** the role needs. Avoid unrestricted `Bash`, wildcard MCP
  tool grants, or `Write`/`Edit` when read-only suffices. Prefer explicit tool lists over
  omitting `tools` (which inherits everything).

## Frontmatter Correctness

- Frontmatter is **raw YAML between `---` markers** — never wrapped in a ` ```markdown `
  code fence.
- Quote values containing colons; use spaces, not tabs; keep valid indentation.
- Subagents need both `name` and a **keyword-rich `description`**; skills need a
  keyword-rich `description` (the discovery surface Claude uses to auto-select the skill).
- Skill `name` should match its folder; use only supported frontmatter fields per primitive
  (unknown/misspelled keys are silently ignored, not errors — check carefully).

## Cost Efficiency

- **Do not use premium/high-effort models for deterministic work** (e.g. fetching work
  items or tickets from Azure DevOps, Jira, GitHub Issues). Use scripts + CLIs/REST APIs or
  an MCP server instead — pick the tool matching the team's actual platform.
- Consolidate multiple integration subagents wrapping the same external system into one
  skill, one MCP server, or a small set of scripts.
- Don't over-pin high-effort models (`opus`, `effort: xhigh`) where a smaller/default model
  suffices; prefer `model: inherit` unless the role has a specific reason to pin.

## Portability & Maintainability

- Use **relative paths** from the file, or `${CLAUDE_PLUGIN_ROOT}` inside plugin files —
  never hard-coded absolute or machine-specific paths.
- Extract duplicated logic/guardrails into a single shared `CLAUDE.md` section or skill and
  reference it; do not copy-paste across subagent files.
- Keep references valid; avoid orphaned links to files/scripts that don't exist.

## Security

- No secrets/tokens/API keys in customization or script files, `.mcp.json`, or `settings.json`.
- Least-privilege `tools` grants on subagents; scope hook matchers narrowly; add guardrails
  for subagents/skills that ingest untrusted content (web pages, issue text, chat messages)
  and hold write/execute tools (prompt-injection risk).
- Avoid overly permissive `settings.json` `permissions` (e.g. blanket `Bash` allow, wildcard
  MCP server trust) — scope to what the workflow actually needs.
- Hooks that run shell commands on tool events should be reviewed like any other executable
  code — no unvetted network calls or destructive commands triggered automatically.
