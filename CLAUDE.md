# CLAUDE.md - AI Assistant Guide

## Repository Overview

This is a **git-practice** repository used for learning and practicing Git workflows. It contains YAML data files representing sports teams with their staff and members.

## Codebase Structure

```
git-practice/
├── tigers.yaml      # Team: Tigers
├── leopards.yaml    # Team: Leopards
├── panthers.yaml    # Team: Panthers
├── jaguars.yaml     # Team: Jaguars
├── pumas.yaml       # Team: Pumas
└── CLAUDE.md        # This file
```

All data files are YAML and follow a consistent schema (see below).

## Data Format

Each team file is a YAML document with the following fields:

```yaml
team: <TeamName>        # Required. The team name.
manager: <Name>         # Required. The team manager.
coach: <Name>           # Optional. Not all teams have a coach.
members:                # Required. List of team members.
- <Name>
- <Name>
```

### Current Teams

| File            | Team     | Manager   | Coach   | Members |
|-----------------|----------|-----------|---------|---------|
| tigers.yaml     | Tigers   | Brenda    | Ruth    | 6       |
| leopards.yaml   | Leopards | Nora      | Melissa | 6       |
| panthers.yaml   | Panthers | Sebastian | Raymond | 4       |
| jaguars.yaml    | Jaguars  | Stanley   | —       | 3       |
| pumas.yaml      | Pumas    | Jude      | —       | 3       |

## Git Conventions

- **Default branch**: `main` (remote) / `master` (local)
- **Commit messages**: Short, imperative descriptions (e.g., "Add Coach Grace to Tigers", "Edit Panthers")
- **Branching**: Feature branches are used for changes and merged back (e.g., `add-coach`, `conflict`, `to-merge`)
- Merge commits are used (no rebase workflow)

## Development Workflow

1. Create or check out a feature branch
2. Edit the relevant YAML team file(s)
3. Commit with a clear, descriptive message
4. Merge back into the main branch

## Key Conventions for AI Assistants

- **File format**: All team data is plain YAML — no JSON, no TOML, no other formats
- **Schema consistency**: Follow the existing field order: `team`, `manager`, `coach` (if present), `members`
- **Trailing newline**: Team files end with a trailing newline after the last member
- **No quotes**: String values are unquoted unless special characters require it
- **Blank lines**: Fields are separated by blank lines for readability
- **Members list**: Use YAML block sequence style (`- Name`), one member per line
