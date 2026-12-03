# Agent Skills

A small collection of agent skills I use with Claude Code and other compatible AI coding agents.

## Skills

| Skill | Description |
|---|---|
| [conventional-commits](skills/conventional-commits) | Git commit assistant following the Conventional Commits spec. Groups changes by scope and shows the plan before committing. |
| [implemention](skills/implemention) | Behavioral guidelines for disciplined coding: surface assumptions, keep solutions minimal, make surgical changes. |
| [nestjs-engineering](skills/nestjs-engineering) | Project-aware NestJS engineering. Inspects the codebase first, preserves its architecture, and covers auth, databases, security, testing and production. |

## Usage

Copy a skill folder from `skills/` into your agent's skills directory (e.g. `.claude/skills/`). Each skill is a folder with a `SKILL.md`, plus optional `references/`.

