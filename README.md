# Agent Spec Templates

5 files to prepare before any AI coding agent (Antigravity, Cursor, Claude Code) builds your project.
This method is called Spec-Driven Development.

## The 5 files

| # | File | What it holds |
|---|------|---------------|
| 1 | [PRD.md](PRD.md) | What the product is, who it is for, and why |
| 2 | [SRS.md](SRS.md) | Every requirement with an acceptance criterion |
| 3 | [MVP_SCOPE.md](MVP_SCOPE.md) | What is in version 1, and what is out |
| 4 | [AGENTS.md](AGENTS.md) | Rules for the agent: stack, commands, what it must never do |
| 5 | [REVIEW_PROMPT.md](REVIEW_PROMPT.md) | A prompt for a second AI to review files 1 to 4 before any code |

A filled example (Study Room Booking) is in [example/](example/).

## How to use

1. Copy the 5 files to the root of your project.
2. Fill PRD.md, then SRS.md, then MVP_SCOPE.md, then AGENTS.md.
3. Paste REVIEW_PROMPT.md into a different AI than your builder, with files 1 to 4 attached. Fix what it finds.
4. Start the agent only when the review says: Ready to build: YES.

These files do not prevent every bug. They help the agent build the right thing from the start and reduce rework. You still need code review and tests.

## بالعربي

5 ملفات بتجهزها قبل ما تخلي أي AI Agent يبني مشروعك.
عبّي الأربعة الأولى بالترتيب، وبعدين خلي AI ثاني يراجعها بملف REVIEW_PROMPT.md قبل أول سطر كود.

---
By Mohammed Ferwana, [@dev_hammoud](https://instagram.com/dev_hammoud)
