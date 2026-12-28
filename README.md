# Agent Spec Templates

7 files to prepare before any AI coding agent (Antigravity, Cursor, Codex, Claude Code) builds your project.
This method is called Spec-Driven Development.

## The 7 files

| # | File | What it holds |
|---|------|---------------|
| 1 | [docs/1_PRD.md](docs/1_PRD.md) | What the product is, who it is for, and why |
| 2 | [docs/2_MVP_SCOPE.md](docs/2_MVP_SCOPE.md) | What is in version 1, and what is out |
| 3 | [docs/3_SRS.md](docs/3_SRS.md) | Every requirement with an acceptance criterion |
| 4 | [docs/4_DESIGN.md](docs/4_DESIGN.md) | Colors, fonts, components, and screens |
| 5 | [docs/5_ARCHITECTURE.md](docs/5_ARCHITECTURE.md) | Stack, folders, data model, and API list |
| 6 | [docs/6_TASKS.md](docs/6_TASKS.md) | Small ordered tasks, each with a Done condition |
| 7 | [AGENTS.md](AGENTS.md) | Rules for the agent: where to read, commands, what it must never do |

Plus one tool: [REVIEW_PROMPT.md](REVIEW_PROMPT.md), a prompt for a second AI to review all 7 files before any code.

A filled example (Study Room Booking) is in [example/](example/).

## How to use

1. Copy the docs/ folder and AGENTS.md to the root of your project.
2. Fill the files in order, 1 to 6, then AGENTS.md.
3. Paste REVIEW_PROMPT.md into a different AI than your builder, with the 7 files attached. Fix what it finds.
4. Start the agent only when the review says: Ready to build: YES. Then let it work through docs/6_TASKS.md one task at a time.

Where each agent reads AGENTS.md:
- Antigravity: AGENTS.md or GEMINI.md
- Cursor: AGENTS.md or .cursor/rules
- Codex and Gemini CLI: AGENTS.md
- Claude Code: create CLAUDE.md with one line: @AGENTS.md

These files do not prevent every bug. They help the agent build the right thing from the start and reduce rework. You still need code review and tests.

## بالعربي

7 ملفات بتجهزها قبل ما تخلي أي AI Agent يبني مشروعك.
عبّي الملفات من 1 لـ 6 بالترتيب، وبعدين AGENTS.md، وبعدين خلي AI ثاني يراجعها بملف REVIEW_PROMPT.md قبل أول سطر كود.

---
By Mohammed Ferwana, [@dev_hammoud](https://instagram.com/dev_hammoud)

Mohammed Ferwana, Backend Engineer

https://ferwanadev.vercel.app
