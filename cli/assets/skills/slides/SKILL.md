---
name: slides
description: "Create strategic HTML presentations with Chart.js, design tokens, responsive layouts, copywriting formulas, and contextual slide strategies. ภาษาไทย: ใช้เมื่อผู้ใช้สั่งเป็นไทย เช่น \"ทำสไลด์\", \"ทำพรีเซนต์\", \"ทำ Pitch Deck\", \"ทำสไลด์นำเสนอ\", \"ทำสไลด์พร้อมกราฟ\""
argument-hint: "[topic] [slide-count]"
metadata:
  author: claudekit
  version: "1.0.0"
---

# Slides

Strategic HTML presentation design with data visualization.

## When to Use

- Marketing presentations and pitch decks
- Data-driven slides with Chart.js
- Strategic slide design with layout patterns
- Copywriting-optimized presentation content

## Subcommands

| Subcommand | Description | Reference |
|------------|-------------|-----------|
| `create` | Create strategic presentation slides | `references/create.md` |

## Script Paths

Script paths in this skill and its `references/` are relative to the directory that contains this SKILL.md, not to the project: `scripts/<file>` is this skill's own `scripts/` folder, and `../<skill>/scripts/<file>` is a sibling sub-skill installed alongside it. Build the full path from that directory (Claude Code reports it as the skill's base directory when the skill loads) and keep the working directory at the project root — the scripts read and write project files such as `docs/brand-guidelines.md`, `assets/design-tokens.json` or `src/` relative to it.

## References (Knowledge Base)

| Topic | File |
|-------|------|
| Layout Patterns | `references/layout-patterns.md` |
| HTML Template | `references/html-template.md` |
| Copywriting Formulas | `references/copywriting-formulas.md` |
| Slide Strategies | `references/slide-strategies.md` |

## Routing

1. Parse subcommand from `$ARGUMENTS` (first word)
2. Load corresponding `references/{subcommand}.md`
3. Execute with remaining arguments

## Thai (Kruoop TH fork)

When the user writes in Thai, asks for Thai output, or the interface will show Thai text, read [THAI.md](THAI.md) in this skill folder before producing output and follow its rules (Thai font fallbacks such as Noto Sans Thai / IBM Plex Sans Thai / Sarabun, `lang="th"`, line-height of at least 1.6, no `letter-spacing` on Thai text, and natural Thai copy). If THAI.md is missing, apply those rules anyway. Keep commands, code, file paths, skill names, token names, and style/palette names exactly as written above.
