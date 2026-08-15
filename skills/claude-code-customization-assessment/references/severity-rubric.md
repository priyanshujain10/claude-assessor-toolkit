# Severity Rubric

Rate every finding on **severity**, and annotate **effort** and **impact** to support a
prioritized roadmap.

## Severity levels

| Level | Definition | Examples |
|-------|------------|----------|
| **Critical** | Breaks functionality, leaks secrets, or relies on a disabled/unavailable capability so the workflow cannot work as intended. | Secret committed in a file or `.mcp.json`; frontmatter fenced in ` ```markdown ` so the subagent/skill never loads; hard dependency on a feature disabled via managed `settings.json` policy. |
| **High** | Significant architecture, cost, or maintainability problem that materially degrades reliability or wastes tokens/credits. | Subagent-per-task sprawl; high-effort model used for deterministic ticket fetches; duplicated guardrails across many subagents. |
| **Medium** | Correctness or portability issue that causes intermittent failures or friction but has a clear workaround. | Brittle absolute paths; weak/missing `description`; bloated subagent files; overly permissive `settings.json` permissions. |
| **Low** | Style, consistency, or minor hygiene issue with limited functional impact. | Inconsistent naming; minor redundancy; missing optional metadata. |

## Effort (to remediate)

- **S** — minutes, mechanical (fix frontmatter, swap to relative path).
- **M** — hours, localized refactor (convert a subagent to a skill).
- **L** — days, structural (re-architect subagent-per-task into skill/CLAUDE.md-driven design).

## Impact (if fixed)

- **High / Medium / Low** — expected improvement in reliability, cost, or maintainability.

## Finding format (used in review.md)

```
### [SEVERITY] <short title>  (Effort: S/M/L · Impact: High/Med/Low)
- **Evidence:** <file path>#L<line> — <what was observed>
- **Why it matters:** <rationale, grounded in a cited official doc URL>
- **Recommendation:** <specific, actionable fix, with a corrected snippet where useful>
```

## Prioritization

Order the remediation roadmap by severity first, then by lowest effort / highest impact —
so the team gets the biggest reliability and cost wins fastest.
