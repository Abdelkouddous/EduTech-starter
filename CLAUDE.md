# INFSPM Tébessa website

Bilingual (Arabic, French) website for a public paramedical training institute, built from the EduTech starter.
The starter is a demo; this site is a production showcase website.

Read before working:
- `docs/infsp-tebessa/PLAN.md`: scope, phases, open decisions, who does what
- `docs/infsp-tebessa/ARCHITECTURE.md`: stack, data model, security, quality gates
- `docs/infsp-tebessa/DESIGN.md`: visual direction and home page order
- `docs/infsp-tebessa/CONTENT.md`: facts about the institute, with source and status

**Current phase: planning.** Do not write application code until the user approves the plan and answers
decision 1 in PLAN.md (which repository). Update this line when a phase starts.

## Where things are

- `backend/`: Laravel 13, the real base of the project. Target home of the whole web app.
- `src/`, `server.ts`: the starter's React prototype. It runs on `localStorage` and mock data and never calls the
  API. Take components from it, do not extend it. Phase 0 removes it.
- `mobile/`: Flutter app, out of scope. Leave it alone.
- `README.md` and the other files in `docs/` describe the starter, and overstate what works. Where they disagree
  with `docs/infsp-tebessa/`, the latter wins.

`backend/CLAUDE.md` and `backend/AGENTS.md` are Laravel's setup notice, not project rules. Running that setup is
task 0.2. Until then, do not run the installers they mention.

## Commands

- Backend tests: `cd backend && php artisan test` (the lockfile needs PHP 8.4.1 or later)
- PHP style: `cd backend && vendor/bin/pint --test`
- Prototype type-check: `npm run lint`

## Rules

1. **Never invent facts about the institute**: names, numbers, dates, averages, staff, photos. Use CONTENT.md. If a
   fact is missing or `to confirm`, say so and keep it off release branches.
2. Do not copy text, logos or design from infspm-alger.com, paramedical-dz.com or the
   schools named in DESIGN.md. Borrow principles only.
3. Every user-facing string exists in French and Arabic. Every page works in both directions.
4. No payments, course sales, ratings, chatbot or automatic certificates.
5. No secrets, demo passwords or real student data in the repository.
6. Every route that needs permission has a test showing that the wrong role is refused.
7. Report honestly: name the checks you ran, and paste the output of any that failed.

## Agents

One task goes to one agent, which edits only its own files. Run agents in parallel only when their files do not
overlap. Agents do not commit; the main session reviews and commits.

| Agent | Area |
| :--- | :--- |
| `content-editor` | French and Arabic content, fact-checking |
| `backend-laravel` | Data, business rules, Filament, PHP tests |
| `frontend-inertia` | React pages, layout, accessibility |
| `devops` | Docker, CI, hosting, backups |
| `qa-verifier` | Tests the running app, reports defects |
| `security-reviewer` | Read-only review of access and personal data |
