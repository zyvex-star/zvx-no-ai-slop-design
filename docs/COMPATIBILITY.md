# Compatibility and installation notes

This package separates the portable skill instructions from host-specific packaging.

## Portable core
`skills/no-ai-slop-design/SKILL.md` is the canonical instruction file. Reference documents are located beside it and should remain in the same folder so the agent can read them when needed.

## Claude Code
The repository includes `.claude-plugin/plugin.json`, a Claude Code plugin manifest. Plugin discovery and installation syntax can change; consult Anthropic's official Claude Code plugin documentation before publishing a marketplace entry.

## Codex
Copy the skill directory to a supported skills location. A common repository-local location is `.agents/skills/no-ai-slop-design/`. A user-global location may be `$CODEX_HOME/skills/no-ai-slop-design/`.

## OpenCode
Use a supported skills directory for the installed OpenCode version. Common project-local convention: `.opencode/skills/no-ai-slop-design/`. Check the current OpenCode docs for exact discovery behavior.

## Claude app and other chat apps
A chat application may not load a local skill directory automatically. Where local skill/plugin installation is unavailable, provide `SKILL.md` and its reference files as project context or upload them through the application's supported knowledge/skill feature.

## ZVX AI CLI
The package is structured so ZVX can distribute the canonical skill folder. ZVX AI CLI must implement skill discovery/loading and any `/skill install` command itself; this ZIP does not magically add CLI commands. Preserve the folder structure when importing the skill.
