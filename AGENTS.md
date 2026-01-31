# Project Rules

## Overview

This project uses a structured DDD-to-UI workflow with strict gates.

## Workflow Commands

| Command | Purpose | Prerequisite |
|---------|---------|--------------|
| `/ddd-start` | Domain discovery and modeling | None |
| `/ddd-orca` | Map domain to UI architecture | `design/01-domain.md` exists |
| `/ddd-implement` | Generate implementation tasks | `design/02-orca.md` exists |

## Agents

- `@architect`: Domain modeling and UI architecture (read-only for src/)
- Default Build agent: Implementation only AFTER design phase complete

## Key Directories

- `design/`: Design documents (single source of truth)
- `src/domain/`: Domain layer (types, aggregates, events)
- `src/hooks/`: Application layer (commands, queries)
- `src/components/`: UI components
- `src/screens/`: Page-level components

## Rules

1. **Design First**: Never write to `src/` without consulting `design/02-orca.md`
2. **Use Skills**: Load `define-domain` or `map-orca` skills when doing design work
3. **Iterative**: Each gate requires user approval before proceeding
4. **Consistency**: Use terms from `design/01-domain.md` Ubiquitous Language
