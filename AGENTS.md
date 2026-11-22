# AGENTS.md
> Rules for any AI coding agent working in this repo.
> Read by Antigravity, Cursor, and Claude Code (Claude Code reads it when the repo has no CLAUDE.md).

## Read first
- docs/1_PRD.md, docs/2_MVP_SCOPE.md, docs/3_SRS.md, docs/4_DESIGN.md, docs/5_ARCHITECTURE.md. Build only what is IN scope.
- Work through docs/6_TASKS.md in order.

## Stack
- <language + version, framework, database>

## Commands
- Install: <...>
- Run: <...>
- Test: <...>

## Never
- Edit or print .env or any secret
- Skip or delete tests to make them pass
- Add a dependency without asking
- Build features marked OUT or LATER

## Always
- Small commits, one feature each
- Ask before any change that is not in docs/3_SRS.md
