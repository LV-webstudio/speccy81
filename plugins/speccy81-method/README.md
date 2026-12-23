# Speccy81 Method (basic edition)

A skill for Claude Code that guides a project from idea to launch in a fixed order: research in parts, a verified knowledge base for your AI assistant, audit, a design you approve before any code is written, field tests, and publication. It works in two modes: from scratch, or to diagnose and continue an existing project. This is the basic edition, meant for extensions and small projects of one to two days on a single machine.

## What it contains
- `skills/speccy81-method/SKILL.md`: the skill. Claude loads it when you ask to "apply the Speccy81 Method", "diagnose an existing project" or "prepare the launch".
- `skills/speccy81-method/GUIDE.md`: the method, step by step.
- `skills/speccy81-method/templates/`: Markdown templates (context sheet, gap checklist, design, canonical facts, field tests, idempotent memory, incident, accountability).

## What it runs, sends or downloads
Nothing. The plugin is Markdown only: no scripts, no hooks, no MCP servers, no network access, no commands. Claude reads the files and, only when you ask, writes the filled-in templates into your own project folder.

## Install
```
claude plugin marketplace add LV-webstudio/speccy81
claude plugin install speccy81-method@speccy81
```

## Languages
The same method exists in Spanish, Catalan, French, Italian, Portuguese, German, Dutch and Polish as separate plugins.

## Licence
Guide, skill and templates: Creative Commons Attribution 4.0 (CC BY 4.0). Code, if any: MIT. Suggested attribution: "Speccy81 Method · Shania Webstudio". The complete edition is not covered by these licences. See `LICENSE`.
