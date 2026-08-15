# Official Documentation — Ground Facts Here

Claude Code capabilities and file formats change frequently. **Fetch these at assessment
time** with `WebFetch`/`WebSearch` and cite the specific URL for any capability claim in
the report. Do not rely on memory for what is or isn't supported.

## Primary references (always check)

- **Docs map** (canonical index of every doc page — start here if unsure a page still
  exists at the URL below): https://code.claude.com/docs/en/claude_code_docs_map.md
- **Overview**: https://code.claude.com/docs/en/overview.md
- **CLI reference** (flags, `claude` command usage): https://code.claude.com/docs/en/cli-reference.md
- **Settings reference** (`settings.json`, precedence, managed policy):
  https://code.claude.com/docs/en/settings.md
- **Permissions** (tool allow/deny rules): https://code.claude.com/docs/en/permissions.md

## Per-primitive references

| Primitive | Docs |
|-----------|------|
| Project memory (`CLAUDE.md`) | https://code.claude.com/docs/en/memory.md |
| Subagents | https://code.claude.com/docs/en/sub-agents.md |
| Skills | https://code.claude.com/docs/en/skills.md |
| Slash commands | https://code.claude.com/docs/en/commands.md |
| Hooks (concept/guide) | https://code.claude.com/docs/en/hooks-guide.md |
| Hooks (full reference) | https://code.claude.com/docs/en/hooks.md |
| MCP servers | https://code.claude.com/docs/en/mcp.md |
| MCP quickstart | https://code.claude.com/docs/en/mcp-quickstart.md |
| Output styles | https://code.claude.com/docs/en/output-styles.md |
| Plugins (manifest, `plugin.json`) | https://code.claude.com/docs/en/plugins-reference.md |
| Plugin marketplaces (`marketplace.json`) | https://code.claude.com/docs/en/plugin-marketplaces.md |
| Discovering / installing plugins | https://code.claude.com/docs/en/discover-plugins.md |

## How to use these

1. Confirm the team's surface(s) (CLI, VS Code extension, JetBrains plugin, desktop app,
   web, Agent SDK), then check the relevant doc page for surface-specific caveats — some
   features (e.g. hooks, certain MCP transports) behave differently or are unavailable on
   some surfaces.
2. Cross-check any managed/enterprise-disabled features (e.g. plugins, hooks, MCP, specific
   `Bash`/network tools, specific models) via the settings/permissions docs — a finding that
   recommends or relies on a disabled feature is invalid.
3. When you assert "X is/isn't supported" or "the correct frontmatter field is Y", cite the
   exact doc URL you verified it against in the report. If a URL 404s, use the docs map to
   find the current slug rather than guessing.

## Reference: correct file formats (verify against docs above)

- **Project memory** `CLAUDE.md` (repo root; nested `CLAUDE.md` in subdirectories also
  loaded) — plain Markdown, no required frontmatter.
- **Subagent** `.claude/agents/*.md` (project), `~/.claude/agents/*.md` (user), or
  `agents/*.md` (plugin) — frontmatter: `name`, `description` (both required), `tools`,
  `model`, `disallowedTools`, `permissionMode`, `color`, `effort`, `skills`, `mcpServers`
  (plugins ignore `hooks`/`mcpServers` frontmatter for security — those must go through the
  plugin manifest instead).
- **Skill** `.claude/skills/<name>/SKILL.md` (project), `~/.claude/skills/<name>/SKILL.md`
  (user), or `skills/<name>/SKILL.md` (plugin) — frontmatter: `name`, `description`
  (required, keyword-rich — the discovery surface), `allowed-tools` (optional restriction).
  Plugin skills are namespaced `<plugin-name>:<skill-name>`.
- **Slash command** `.claude/commands/*.md` (project) or `commands/*.md` (plugin) —
  frontmatter: `description`, `argument-hint`, `allowed-tools`, `model`.
- **Hooks** configured in `settings.json` (`hooks` key) or a plugin's `hooks/hooks.json`
  (merges with other hook configs).
- **MCP servers** configured in `.mcp.json` (project) or a plugin's declared `mcpServers`
  path (merges with other server configs).
- **Plugin manifest** `.claude-plugin/plugin.json` — `name` required; `description`,
  `version`, `author`, `license`, `keywords`, plus optional overrides (`commands`, `agents`,
  `skills`, `hooks`, `mcpServers`, `outputStyles`) when the plugin doesn't use the default
  directory layout.
- **Marketplace manifest** `.claude-plugin/marketplace.json` — `name`, `owner`, `plugins`
  array; each plugin entry's `source` is a relative path, `owner/repo`, a git URL, or a
  `{source, url, ...}` object (e.g. `git-subdir`, `npm`, `archive`, `command`).

Frontmatter must be raw YAML between `---` markers — **never** wrapped in a
` ```markdown ` / ` ``` ` code fence.
