# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

DeepLearning.AI course repository on **Skills for Claude** - a 7-lesson curriculum teaching how to build, design, and implement AI agent skills across Claude platforms (Claude.ai, Claude Desktop, Claude API, Claude Code, Claude Agent SDK).

**Course Materials Link:** https://github.com/https-deeplearning-ai/sc-agent-skills-files

## Lesson Structure

| Lesson | Focus | Type |
|--------|-------|------|
| L1-partI/II | Why Agent Skills, skill basics | Tutorial + skill example |
| L2 | Creating Your First Skill | Reading material |
| L3 | Pre-Built Skills + MCP | Brand guidelines, BigQuery integration |
| L4 | Advanced Skill Patterns | Time-series analysis, practice Q generation |
| L5 | Designing Skill Architecture | Jupyter notebook + skills |
| L6 | Skills with Claude Code | **Production Python CLI project** |
| L7 | Multi-Agent Systems | **Claude Agent SDK application** |

## L6: Task CLI (Primary Code Project)

### Commands

```bash
cd L6
uv sync                        # Install dependencies
uv run task <command>          # Run CLI during development
uv run pytest                  # Run all tests
pytest tests/test_add.py       # Single test file
```

### Architecture

```
src/task/
├── main.py           # Entry point
├── commands/         # add.py, list.py, done.py
├── models.py         # Task dataclass, Priority enum
├── storage.py        # JSON persistence (~/.task/tasks.json)
├── display.py        # Rich output formatting
└── constants.py      # Exit codes (0=success, 1=error, 2=invalid)
```

**Flow:** `main.py` → `commands/__init__.py` → command file → storage/display

### Skills Location

Skills in `L6/.claude/skills/`:
- `adding-cli-command/` - Templates for adding CLI commands
- `reviewing-cli-command/` - Review checklist
- `generating-cli-tests/` - Test generation patterns

## L7: Multi-Agent System

### Commands

```bash
cd L7
uv sync
cp .env.example .env           # Add ANTHROPIC_API_KEY (required), NOTION_TOKEN (optional)
uv run python agent.py         # Run interactive agent
```

### Architecture

- **Main Agent:** Sonnet model with system prompt
- **3 Subagents (Haiku):** docs_researcher, repo_analyzer, web_researcher
- **MCP Servers:** Optional Notion integration
- **Prompts:** Stored in `prompts/` directory

## Skills Standard

Skills use SKILL.md with YAML frontmatter:

```yaml
---
name: skill-name
description: What the skill does and when to use it
---
# Skill instructions and templates...
```

Located in `.claude/skills/` directories within lesson folders.

## Environment Variables

| Variable | Used In | Required |
|----------|---------|----------|
| `ANTHROPIC_API_KEY` | L7 | Yes |
| `NOTION_TOKEN` | L7 (MCP server) | No |
