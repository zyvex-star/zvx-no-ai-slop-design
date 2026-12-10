# ZVX — No AI Slop Design

A portable UI/UX and frontend design skill for AI agents.

**Version:** 0.1.0  
**License:** MIT  
**Maintainer:** ZVX

The skill helps agents create distinctive, usable, accessible, responsive interfaces while avoiding generic AI-generated layouts, weak typography, poor mobile UX, decorative-only interactions, and careless implementation.

## Package contents

```text
no-ai-slop-design/
├── .claude-plugin/
│   └── plugin.json
├── skills/
│   └── no-ai-slop-design/
│       ├── SKILL.md
│       └── references/
│           ├── accessibility.md
│           ├── anti-patterns.md
│           ├── design-review.md
│           ├── responsive-design.md
│           └── typography.md
├── docs/
│   └── COMPATIBILITY.md
├── LICENSE
└── README.md
```

## Claude Code plugin

This repository includes a Claude Code plugin manifest at `.claude-plugin/plugin.json`. The skill itself lives under `skills/no-ai-slop-design/`.

For local testing from Claude Code, use the plugin directory/repository with Claude Code's supported plugin installation workflow. Follow Anthropic's current documentation for marketplace registration and installation.

## Other agents

The skill uses the open Agent Skills folder convention (`SKILL.md` plus optional references). Support and discovery behavior vary by agent.

- **Codex:** place the `no-ai-slop-design` skill folder in a supported skills directory, such as `$CODEX_HOME/skills/` or the repository's `.agents/skills/` directory, depending on your workflow.
- **OpenCode:** place the skill folder in a supported `.opencode/skills/` or global skills directory, following the OpenCode version's documentation.
- **Claude Code:** use this repository as a Claude Code plugin; the included plugin manifest points to `./skills/`.
- **Other agents:** use their documented Agent Skills-compatible directory or import mechanism. Do not assume every chat application automatically scans local folders.

## Use

Ask the agent to use `no-ai-slop-design` when creating, reviewing, or redesigning a UI. Example:

> Use the no-ai-slop-design skill. Inspect the existing project first, then improve the mobile navigation and typography without breaking current functionality.

## Design philosophy

Quality over trends. Purpose over decoration. Usability over screenshots.

## Important

This skill provides design and engineering guidance, not a guarantee of WCAG conformance or production readiness. Test the actual application and report what was and was not verified.
