# OpenCode Audit Quick Start

## 1) Install command and skill

```bash
mkdir -p .opencode/commands
cp command/audit.md .opencode/commands/audit.md

mkdir -p .opencode/skills/opencode-audit
cp skills/opencode-audit/SKILL.md .opencode/skills/opencode-audit/SKILL.md

mkdir -p .opencode/skills/opencode-audit/references
cp skills/opencode-audit/references/OPENCODE-AUDIT.md .opencode/skills/opencode-audit/references/OPENCODE-AUDIT.md
```

## 2) Run the audit

In OpenCode TUI:

```text
/audit
```

Optional focused run:

```text
/audit permissions and mcp hardening
```

## 3) Verify discovery coverage

```bash
ls -la .opencode
ls -la ~/.config/opencode
```

## 4) Apply top fixes first

Start with:

1. Permission posture (`permission.bash`, `permission.edit`, `permission.webfetch`)
2. Agent boundaries and tool scope
3. Command and skill frontmatter correctness
4. MCP/plugin cleanup
5. Formatter/runtime checks

## 5) Re-run and track progress

After each batch of fixes, rerun `/audit` and track score movement toward A-range.
