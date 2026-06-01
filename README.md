# shiplog-widget

[![Claude Skill](https://img.shields.io/badge/Claude-Skill-blueviolet)](https://docs.anthropic.com)
[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green)](CHANGELOG.md)

**Visual session recap for Claude. See everything you built before the chat closes.**

![shiplog-widget surfaces](shiplog-surfaces.png)

## Install

```bash
cp -r shiplog-widget ~/.claude/skills/
```

## Cross-Surface Architecture

| Surface | Device | Log Mode | Render Mode |
|---------|--------|----------|-------------|
| Cowork | Desktop | Writes to shiplog.json | Inline widget via show_widget |
| Dispatch | Desktop | Writes to shiplog.json | Inline widget via show_widget |
| Dispatch | Mobile | Writes to shiplog.json | PNG image attachment (PIL/Pillow) |
| Claude Code | Desktop | Writes to shiplog.json | Formatted terminal table (box-drawing) |
| Claude.ai chat | Any | Writes to shiplog.json | Markdown table or HTML artifact |

## How It Works

**Log mode** runs quietly during your session. Every time Claude creates a file, pushes a repo, builds a skill, or produces an artifact, it appends an entry to `~/Documents/Claude/Projects/shiplog.json`. You never have to ask — it just records.

**Render mode** fires when you say "what did we ship?" or when the session winds down. It reads the JSON and renders an inline dashboard with counts, status badges, and GitHub repos grouped at the top.

The JSON file is the single source of truth. It persists across sessions and surfaces, so a Monday Dispatch session and a Thursday Cowork build both contribute to the same log.

## Widget Features

- Metric cards showing shipped count and GitHub push count
- GitHub repos grouped at the top with status badges
- All deliverables listed with type-specific icons
- Items waiting on you flagged separately
- Auto light/dark mode via CSS variables
- Adaptive rendering — asks once if you're on mobile or desktop, then remembers

## Trigger Phrases

The skill responds to: "what did we build", "session summary", "shiplog", "deliverables", "what did we ship", "status", "wrap up", and similar end-of-session language.

## File Structure

```
shiplog-widget/
├── SKILL.md                # Skill definition (log mode + render mode)
├── references/
│   └── ...                 # Rendering templates and schemas
├── evals/
│   └── evals.json          # Test cases
├── shiplog-surfaces.png    # Cross-surface preview
├── README.md
├── LICENSE
└── CHANGELOG.md
```

## Credits

Built by [grAIce AI Studios](https://github.com/grAIcetech). MIT License.
