# Claude Code Customization Assessor — Plugin

A **Claude Code plugin** for **assessing how teams implement Claude Code customizations**
— `CLAUDE.md`, subagents, skills, slash commands, hooks, MCP servers, and `settings.json`
permissions — across different projects, and producing a professional, evidence-based
`review.md`.

The toolkit always **grounds its facts on the current, officially published capabilities**
of Claude Code, and adapts to each team's surface(s) (CLI, VS Code extension, JetBrains
plugin, desktop, web) and managed/enterprise constraints through a short dynamic interview.

This folder is packaged as a [Claude Code plugin](https://code.claude.com/docs/en/plugins-reference.md)
and doubles as its own plugin marketplace.

## Plugin contents

| Component | Path | Role |
|-----------|------|------|
| Custom subagent | [agents/claude-code-customization-assessor.md](agents/claude-code-customization-assessor.md) | Lean AI Solutions Architect persona that runs the assessment. |
| Methodology skill | [skills/claude-code-customization-assessment/SKILL.md](skills/claude-code-customization-assessment/SKILL.md) | Step-by-step procedure + bundled standards, catalog, rubric, validator, and template. |
| Plugin manifest | [.claude-plugin/plugin.json](.claude-plugin/plugin.json) | Declares the plugin. |
| Marketplace manifest | [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json) | Makes this folder installable as a marketplace. |

Skill assets:
- [references/official-docs.md](skills/claude-code-customization-assessment/references/official-docs.md) — doc URLs to ground facts.
- [references/standards.md](skills/claude-code-customization-assessment/references/standards.md) — quality standards & guardrails.
- [references/findings-catalog.md](skills/claude-code-customization-assessment/references/findings-catalog.md) — recurring issues checklist.
- [references/severity-rubric.md](skills/claude-code-customization-assessment/references/severity-rubric.md) — severity / effort / impact scoring.
- [references/validator-usage.md](skills/claude-code-customization-assessment/references/validator-usage.md) — how to run the validator.
- [scripts/validate_customizations.py](skills/claude-code-customization-assessment/scripts/validate_customizations.py) — deterministic static checks.
- [assets/review-template.md](skills/claude-code-customization-assessment/assets/review-template.md) — the `review.md` structure.

## Install the plugin

### Option A — add as a marketplace, then install

From within Claude Code:

```
/plugin marketplace add priyanshujain10/assessor-toolkit
/plugin install claude-code-customization-assessor@claude-code-assessor-marketplace
```

Or point at this subfolder directly if adding from a local clone:

```
/plugin marketplace add ./claude-code-plugin
/plugin install claude-code-customization-assessor@claude-code-assessor-marketplace
```

Or non-interactively:

```bash
claude plugin install claude-code-customization-assessor@claude-code-assessor-marketplace --scope project
```

### Option B — manage plugins interactively

Run `/plugin` inside Claude Code to open the Discover/Installed/Marketplaces UI and install
from there.

## Use it

After installing, either:
- Ask Claude to use the **claude-code-customization-assessor** subagent, or
- Run the skill directly: `/claude-code-customization-assessor:claude-code-customization-assessment`.

Answer the 4–5 dynamic questions (surface, scope, known issues, constraints, focus). The
subagent grounds facts against official docs, runs the validator, inventories the files,
and writes `review.md`.

Run the validator directly anytime:

```bash
python skills/claude-code-customization-assessment/scripts/validate_customizations.py .
```

### Example

A team's repo has a `.claude/agents/` folder with 10 single-purpose subagents (one per
recurring chore) plus a thin `CLAUDE.md`, no skills, and a `settings.json` that blanket-allows
`Bash`. Answering the intake questions (CLI + VS Code extension, `.claude`, no known issues,
no managed restrictions, focus on architecture and security) produces a `review.md` flagging
subagent-per-task sprawl as **High** severity, recommending consolidation into 2–3 skills
plus shared standards in `CLAUDE.md`, and calling out the blanket `Bash` allow rule as a
**Medium** security finding — each with the exact file/line and a cited doc link.

## Consume without plugins (vendored)

To vendor the customizations into a repo's `.claude` folder instead of installing the
plugin, run:

```bash
python scripts/install-into-repo.py /path/to/target-repo
```

This copies the `agents/` and `skills/` components into `<target>/.claude/`. The plugin
remains the single source of truth.

## Known limitations

- The bundled validator ([validate_customizations.py](skills/claude-code-customization-assessment/scripts/validate_customizations.py))
  uses a minimal, intentionally conservative YAML parser for frontmatter — it catches
  common mechanical issues but is not a full YAML/JSON-Schema validator.
- The subagent does not execute or simulate the team's Claude Code subagents/skills/hooks;
  it performs a static, evidence-based review of the customization files themselves.
- Capability claims depend on the official docs being reachable at review time
  (`WebFetch`/`WebSearch`); if fetching fails, the subagent should say so rather than rely
  on memory.
- The toolkit assumes a Git-based repo with `.claude`/`CLAUDE.md`/`.claude-plugin` as input;
  it does not assess customizations distributed only as compiled/packaged artifacts.

## Design principles

This toolkit practices what it assesses: a **lean subagent**, a **skill** for the
multi-step methodology with standards folded in as a reference, **relative paths**
throughout, and a **deterministic Python validator** for mechanical checks instead of
spending tokens on them.

## License

MIT — see the repo root [LICENSE](../LICENSE).
