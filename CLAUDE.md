# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Frontmatters is a CLI tool for managing YAML frontmatter in markdown files. It provides AI-powered description generation via OpenRouter, directory tree visualization with frontmatter metadata, and multi-agent organizational analysis using the Agno framework.

## Common Commands

```bash
# Install dependencies
uv sync

# Run tests
uv run python -m pytest

# Run single test file
uv run python -m pytest tests/test_add_description.py

# Type checking
uv run mypy frontmatters

# Linting
uv run ruff check frontmatters

# Format code
uv run black frontmatters
```

## CLI Usage

```bash
# Add AI-generated descriptions to markdown files
python -m frontmatters description add ./path/to/file.md
python -m frontmatters description add ./docs/ --depth 5 --force

# List files missing descriptions
python -m frontmatters description missing ./docs/

# Display directory tree with frontmatter
python -m frontmatters tree show ./docs/ --json --depth 3

# Filter files by frontmatter criteria
python -m frontmatters filter show --tag prompt --tag agent
python -m frontmatters filter show --in category=ai,system

# Organizational analysis (requires OPENROUTER_API_KEY)
python -m frontmatters organize analyze tree.json --agents
```

## Architecture

### Entry Points

Three entry points defined in `pyproject.toml`:
- `frontmatters` - Standard CLI (`frontmatters/main.py`)
- `frontmatters-hybrid` - Dual CLI/MCP server mode (`frontmatters/hybrid.py`)
- `frontmatters-mcp` - MCP server only (`frontmatters/mcp_server.py`)

### Core Components

**`frontmatters/core/processor.py`** - `FrontmatterProcessor` class handles all frontmatter operations (read, write, update). Includes custom `Post` class and format detection for YAML/JSON/TOML frontmatter.

**`frontmatters/commands/`** - Typer-based CLI subcommands:
- `add_description.py` - AI description generation via OpenRouter API
- `tree.py` - Directory tree with frontmatter visualization
- `filter.py` - Query files by frontmatter fields/tags
- `organize.py` - Organizational analysis (heuristic and multi-agent)

**`frontmatters/agents/organizational_workflow.py`** - Agno-based multi-agent system with six specialized agents (ContentAnalyzer, Categorizer, Tagger, RelationshipMapper, DataScienceOptimizer, OrganizationalStrategist) orchestrated via Agno Workflow.

**`frontmatters/mcp_server.py`** - FastMCP server exposing `tree_show_json` and `list_markdown_files` tools for external consumption.

### Key Dependencies

- **Agno** (`agno>=2.0.0`) - Multi-agent AI framework for organizational analysis
- **Typer** - CLI framework with automatic help generation
- **FastMCP** - MCP server implementation
- **OpenRouter** - AI model access for description generation

### Environment Variables

- `OPENROUTER_API_KEY` - Required for AI features (description generation, multi-agent analysis)
- `FRONTMATTERS_MODE=mcp` - Run in MCP server mode (alternative to `--mcp-server` flag)

### Directory Skip Patterns

The codebase consistently skips: `.git`, `node_modules`, `__pycache__`, `.venv`, `build`, `dist`, and other common non-content directories. This logic is duplicated in `add_description.py` and `filter.py`.
