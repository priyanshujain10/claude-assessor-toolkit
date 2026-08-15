# Claude Code Customization Review

> AI Solutions Architect assessment of the team's Claude Code agentic-workflow implementation.
> Replace every `<…>` placeholder. Delete guidance lines before finalizing.

- **Assessed scope:** `<folder / repo>`
- **Assessor:** Claude Code Customization Assessor
- **Date:** `<YYYY-MM-DD>`
- **Primary surface(s):** `<CLI / VS Code extension / JetBrains plugin / desktop / web / mixed>`
- **Constraints:** `<e.g. plugins, hooks, or MCP disabled via managed settings; repos on Azure DevOps>`
- **Focus lenses:** `<architecture / cost / correctness / portability / security>`

---

## 1. Executive Summary

`<3–6 sentences: overall maturity, the single biggest risk, the highest-value change, and
the recommended architectural direction. State the number of findings by severity.>`

| Severity | Count |
|----------|------:|
| Critical | `<n>` |
| High | `<n>` |
| Medium | `<n>` |
| Low | `<n>` |

## 2. Confirmed Context & Capability Baseline

`<What was confirmed with the assessor and verified against official docs. List each
capability claim with its cited doc URL. Note which features are disabled via managed
settings or unavailable on the team's surface(s), since these bound what "good" looks like.>`

- Capability baseline verified against: `<doc URLs>`
- Disabled/unavailable (excluded from recommendations): `<…>`

## 3. Inventory

| File | Type | Purpose | Model pinned | Tools | Lines | Notes |
|------|------|---------|--------------|-------|------:|-------|
| `<path>` | CLAUDE.md/agent/skill/command/hook/MCP | `<…>` | `<…>` | `<…>` | `<n>` | `<…>` |

## 4. Findings

> Grouped by severity, highest first. Each finding cites file + line, explains why it
> matters (with a cited doc), and gives a concrete recommendation.

### Critical

#### [Critical] `<short title>`  (Effort: S/M/L · Impact: High/Med/Low)
- **Evidence:** `<file>#L<line>` — `<what was observed>`
- **Why it matters:** `<rationale grounded in cited official doc URL>`
- **Recommendation:** `<specific fix; include a corrected snippet where useful>`

### High

#### [High] `<short title>`  (Effort: … · Impact: …)
- **Evidence:** `<file>#L<line>`
- **Why it matters:** `<…>`
- **Recommendation:** `<…>`

### Medium

#### [Medium] `<short title>`  (Effort: … · Impact: …)
- **Evidence:** `<file>#L<line>`
- **Why it matters:** `<…>`
- **Recommendation:** `<…>`

### Low

#### [Low] `<short title>`  (Effort: … · Impact: …)
- **Evidence:** `<file>#L<line>`
- **Why it matters:** `<…>`
- **Recommendation:** `<…>`

## 5. Recommended Target Architecture

`<Describe the "to-be" design: a lean set of subagents for genuine context isolation, a
repo-root CLAUDE.md for shared standards, skills for repeatable multi-step workflows,
slash commands for one-off parameterized tasks, hooks for lifecycle automation, and MCP
servers or deterministic scripts for external-system integration instead of high-effort
model calls. A simple before/after diagram helps.>`

```
<optional before → after sketch>
```

## 6. Remediation Roadmap

> Ordered by severity, then lowest effort / highest impact.

| # | Finding | Severity | Effort | Impact | Owner | Action |
|--:|---------|----------|--------|--------|-------|--------|
| 1 | `<…>` | Critical | S | High | `<…>` | `<…>` |
| 2 | `<…>` | High | M | High | `<…>` | `<…>` |

## 7. Appendix — Validator Output

`<Paste the raw output of scripts/validate_customizations.py for traceability.>`
