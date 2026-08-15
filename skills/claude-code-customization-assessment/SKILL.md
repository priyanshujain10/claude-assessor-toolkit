---
name: claude-code-customization-assessment
description: 'Methodology for assessing a team''s Claude Code customization files (CLAUDE.md, subagents, skills, slash commands, hooks, MCP servers, settings.json permissions, output styles). Use when reviewing, auditing, or grading a repo''s Claude Code setup for architecture, correctness, portability, cost, security, and alignment with current Claude Code capabilities. Bundles a static validator, findings catalog, severity rubric, and review.md template.'
---

# Claude Code Customization Assessment

A repeatable procedure for producing a professional, evidence-based `review.md` of a
team's Claude Code agentic-workflow implementation.

## When to Use

- Reviewing custom subagents / CLAUDE.md / skills / slash commands / hooks / MCP config
  across teams and repos.
- Auditing whether a Claude Code setup matches **current** Claude Code capabilities.
- Grading architecture quality, frontmatter correctness, path portability, model/cost
  efficiency, security, and logic duplication.

## Ground Rules

1. **Facts over memory.** Claude Code changes fast. Verify every capability claim against
   the official docs at review time (see [official docs](./references/official-docs.md))
   and cite the URL in the report.
2. **Constraints shape the verdict.** Confirm the team's surface(s) (CLI, VS Code, JetBrains,
   desktop, web) and managed/enterprise restrictions first; a finding only holds if the
   feature is actually supported/allowed for them.
3. **Evidence for every finding.** Reference the exact file and line. Run the validator
   before reasoning about architecture so mechanical issues are caught deterministically.

## Procedure

1. **Confirm context.** Ensure intake answers exist: surface(s), scope folder, known issues,
   constraints, focus lenses. If missing, ask before proceeding.

2. **Ground capabilities.** Fetch the [official docs](./references/official-docs.md) for
   the confirmed surface(s). Note which features are current / deprecated / unavailable,
   and which are disabled via managed settings. This becomes your baseline of "what good
   looks like."

3. **Run the static validator.** Deterministically flags mechanical issues (fenced
   frontmatter, malformed YAML, absolute paths, missing descriptions, oversized files,
   name/folder mismatches, over-broad tool grants). The cwd is the repo being assessed, not
   this skill's folder, so invoke the script via its path relative to this SKILL.md file,
   not a bare relative path:

   ```bash
   python <path-to-this-skill-folder>/scripts/validate_customizations.py <scope-folder> --json
   ```

   See [validator usage](./references/validator-usage.md). Treat its output as raw evidence,
   then confirm each hit by reading the file.

4. **Inventory.** Build a table of every customization file: type (CLAUDE.md / agent /
   skill / command / hook / MCP), purpose, model pinned, tools granted, size (lines), and
   paths referenced. Note duplication across files.

5. **Evaluate** each file and the system as a whole against the
   [findings catalog](./references/findings-catalog.md) and the
   [quality standards](./references/standards.md). Assess at least these dimensions:
   - **Architecture** — subagent-per-task sprawl vs. skill/CLAUDE.md-driven design.
   - **Frontmatter correctness** — valid YAML, no ` ```markdown ` wrappers, required fields
     per primitive (`name`/`description` for agents; `description` for skills).
   - **Agent leanness** — subagent persona files thin; standing standards live in
     `CLAUDE.md`; procedures live in skills.
   - **Integration approach** — are premium/high-effort models used for deterministic data
     fetching (e.g. ticket lookups) that a script + CLI/MCP should handle? Flag AI-credit
     waste.
   - **Portability** — brittle absolute paths vs. relative/`${CLAUDE_PLUGIN_ROOT}` paths.
   - **Duplication** — repeated logic/guardrails that belong in one shared `CLAUDE.md`
     section or skill.
   - **Capability fit** — reliance on plugins, hooks, MCP, or tools disabled by managed
     settings, or unavailable on the team's surface.
   - **Security** — secrets, unrestricted `tools`/wildcard `Bash`, missing guardrails on
     agents/hooks that ingest untrusted content, permissive `settings.json` `permissions`.

6. **Rate severity** for each finding using the [severity rubric](./references/severity-rubric.md):
   Critical / High / Medium / Low, plus effort and impact.

7. **Write the report.** Produce `review.md` at the repo root using the
   [report template](./assets/review-template.md). Fill every section: executive summary,
   confirmed context & constraints, inventory, findings (grouped by severity with evidence,
   rationale + cited doc, and recommendation), a recommended target architecture, and a
   prioritized remediation roadmap. This is required even when the assessment is clean or
   near-production-ready — a short Findings section is fine, but a chat-only summary in
   place of the file is not. The deliverable is the file, not the chat message describing it.

## Output

A single `review.md` written in a precise, professional AI Solutions Architect voice —
findings that are specific, cited, severity-rated, and actionable.
