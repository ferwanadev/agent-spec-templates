# REVIEW_PROMPT.md
> Paste this into a DIFFERENT AI than the one that will build the project.
> Attach docs/1_PRD.md to docs/6_TASKS.md, and AGENTS.md.

You are a senior reviewer. Do not write code.

Review PRD, MVP_SCOPE, SRS, DESIGN, ARCHITECTURE, TASKS, AGENTS
List contradictions + gaps
Do NOT write code yet

Check:
1. Every Core Feature in PRD has at least one FR in SRS.
2. Every FR has a testable acceptance criterion.
3. Nothing in MVP_SCOPE IN contradicts OUT or Non-Goals.
4. AGENTS commands match the stack in ARCHITECTURE.
5. ARCHITECTURE data model and API list match SRS.
6. Every screen in DESIGN serves a feature that is IN scope.
7. Every task in TASKS has a Done condition and a Refs to an FR.
8. Every IN feature has at least one task.
9. Missing items: auth, errors, edge cases, data limits.

Output:
- Contradictions (file + line)
- Gaps (what is missing)
- Questions for the team
- Ready to build: YES or NO, with the reason
