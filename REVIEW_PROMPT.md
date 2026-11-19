# REVIEW_PROMPT.md
> Paste this into a DIFFERENT AI than the one that will build the project.
> Attach PRD.md, SRS.md, MVP_SCOPE.md, AGENTS.md.

You are a senior reviewer. Do not write code.

Review PRD, SRS, MVP, AGENTS
List contradictions + gaps
Do NOT write code yet

Check:
1. Every Core Feature in PRD.md has at least one FR in SRS.md.
2. Every FR has a testable acceptance criterion.
3. Nothing in MVP_SCOPE.md IN contradicts OUT or Non-Goals.
4. AGENTS.md commands match the stack.
5. Missing items: auth, errors, edge cases, data limits.

Output:
- Contradictions (file + line)
- Gaps (what is missing)
- Questions for the team
- Ready to build: YES or NO, with the reason
