# INFSPM Tébessa website

Bilingual (Arabic, French) information site for a public paramedical training institute. A production project.

Read before working, in `docs/infsp-tebessa/`: `PLAN.md` (phases, open decisions), `REQUIREMENTS.md` (v1.0.0 and
roadmap), `ARCHITECTURE.md` (stack,
data, security, gates), `DESIGN.md` (look), `CONTENT.md` (facts with source and status).

**Current phase: planning.** Do not write application code until the user approves the design and answers decision 3 in
PLAN.md (which repository). Update this line when a phase starts.

## Stack

Site (`web/`): Next.js 16, React 19, TypeScript 5, next-intl, Tailwind CSS 4, Radix UI.
API and back office (`api/`): Python 3.13, FastAPI, SQLAlchemy 2, Alembic, PostgreSQL, Starlette-Admin, uv.

This repository still holds the old EduTech starter (`backend/`, `src/`, `mobile/`, `server.ts`, its `README.md` and
the other files in `docs/`). **None of it belongs to this project.** Do not reuse, extend or fix it here, and ignore
the setup notices in `backend/CLAUDE.md` and `backend/AGENTS.md`.

## Rules

1. **v1.0.0 is information only.** No student accounts, courses, payments, public API or AI features. Later
   versions are in REQUIREMENTS.md: do not prepare for them beyond its section 3.
2. **Never invent facts about the institute**: names, numbers, dates, averages, staff, photos. Use CONTENT.md. If a fact
   is missing or `to confirm`, say so and keep it off releases.
3. Do not copy text, logos or design from other schools' sites. Borrow principles only.
4. Every public string exists in French and Arabic. Every page works in both directions.
5. No secrets, demo passwords or real personal data in the repository.
6. Every staff action has a test showing that the wrong role is refused.
7. Report honestly: name the checks you ran, and paste the output of any that failed.

## Agents

One task goes to one agent, which edits only its own files. Agents do not commit; the main session does.

| Agent | Area |
| :--- | :--- |
| `content-editor` | French and Arabic content, fact-checking |
| `backend-fastapi` | Data, rules, routes, back office, Python tests |
| `frontend-nextjs` | Next.js pages, styles, accessibility, screen design |
| `devops` | Docker, CI, hosting, backups |
| `qa-verifier` | Tests the running site, reports defects |
| `security-reviewer` | Read-only review of access and personal data |
