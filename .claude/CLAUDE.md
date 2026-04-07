# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Everchanging Resume** is an AI-agent-based resume tailoring system. Given a job description, it analyzes the required changes and updates the resume on a dedicated git branch, then exports it in the desired format.

## Architecture

The system is a sequential multi-agent pipeline:

1. **JD Analysis Agent** — receives a job description, identifies key skills/changes needed relative to the base resume
2. **Resume Update Agent** — applies identified changes on a new git branch named `role/company-name`
3. **Export Skill** — converts the updated resume to the required output format (PDF, DOCX, etc.)

### Git branching convention
Each tailored resume lives on its own branch: `role/company-name` (e.g., `swe/google`, `pm/stripe`). The `main` branch holds the canonical base resume.

### Notable files
- `.gitignore` — pre-configured for LaTeX/PDF build artifacts, indicating the resume source format will likely be LaTeX

## Development Status

This project is in the planning/bootstrapping phase — no build system or dependencies are defined yet. When adding implementation:
- Choose the runtime (Python is natural for Claude agent SDK workflows)
- Create the package manifest (`requirements.txt` / `pyproject.toml` or `package.json`) and update this file with build/run/test commands
- Use the [Claude Agent SDK](https://docs.anthropic.com/en/docs/claude-code/sdk) for the agent implementations
