# OpenCode Audit Pack

This repository contains an OpenCode audit pack for reviewing OpenCode configuration quality, safety, and maintainability.

## Files in this pack

- `skills/opencode-audit/references/OPENCODE-AUDIT.md`: core rubric, checks, scoring, and remediation guidance.
- `command/audit.md`: slash command prompt template for running the audit.
- `skills/opencode-audit/SKILL.md`: reusable skill definition for audit workflows.
- `QUICK-START.md`: copy-paste quick start template.

## Install and use

Use this pack as source content, then copy files into OpenCode discovery locations.

### Command install

Project command path:

```bash
mkdir -p .opencode/commands
cp command/audit.md .opencode/commands/audit.md
```

Global command path:

```bash
mkdir -p ~/.config/opencode/commands
cp command/audit.md ~/.config/opencode/commands/audit.md
```

### Skill install

Project skill path:

```bash
mkdir -p .opencode/skills/opencode-audit
mkdir -p .opencode/skills/opencode-audit/references
cp skills/opencode-audit/SKILL.md .opencode/skills/opencode-audit/SKILL.md
cp skills/opencode-audit/references/OPENCODE-AUDIT.md .opencode/skills/opencode-audit/references/OPENCODE-AUDIT.md
```

Global skill path:

```bash
mkdir -p ~/.config/opencode/skills/opencode-audit
mkdir -p ~/.config/opencode/skills/opencode-audit/references
cp skills/opencode-audit/SKILL.md ~/.config/opencode/skills/opencode-audit/SKILL.md
cp skills/opencode-audit/references/OPENCODE-AUDIT.md ~/.config/opencode/skills/opencode-audit/references/OPENCODE-AUDIT.md
```

## Scope and intent

This pack audits OpenCode concerns:

- `AGENTS.md` rules quality and enforceability
- `opencode` config shape, model routing, and defaults
- permissions and command safety
- agent and command design quality
- skills, MCP servers, and plugin integration
- formatters, runtime quality gates, and operational checks

Use `skills/opencode-audit/references/OPENCODE-AUDIT.md` as the source of truth for scoring.
