# INFSPM Tébessa: project plan

**Status: draft for approval. No application code has been changed.**

Companion files: [ARCHITECTURE.md](ARCHITECTURE.md) (how it is built),
[DESIGN.md](DESIGN.md) (how it looks) and [CONTENT.md](CONTENT.md) (facts, sources, gaps).

## 1. Goal

The EduTech starter is a demo. **This is a production project: the institute's showcase website.**

A bilingual Arabic and French website for the paramedical training institute in Tébessa that:

1. gives candidates correct information on programmes, admission and wilayas served;
2. lets staff publish announcements and documents without a developer;
3. looks on a par with leading nursing schools (see DESIGN.md);
4. can later give students and teachers a private area.

**Reference.** infspm-alger.com gives us the page structure only: it still shows placeholder text. We
aim for a finished site, in two languages, with a real back office.

## 2. Scope

| First release (phases 0 to 2) | Phase 3 | Later, if asked |
| :--- | :--- | :--- |
| Public pages in FR and AR | Student accounts by import | Mobile app |
| Staff back office | Announcements, timetables and files by promotion | Newsletter, SMS |
| Documents, news, events | Teacher publishing | Online pre-registration |
| Contact form | | Video courses, quizzes |

**Out of scope:** payments, coupons, invoices, consultations, course ratings, the AI chatbot and
automatic certificates. The starter has them; a public institute does not need them.

## 3. Decisions needed

| # | Question | Recommendation | Blocks |
| :-- | :--- | :--- | :--- |
| 1 | Where does the site live? | **A new repository created from this branch**, so the starter stays reusable. Phase 0 deletes a lot of it | Phase 0 |
| 2 | Is there written approval to publish in the institute's name? The project is confirmed as production; approval is not yet documented | Get it in writing. Until then: private prototype, marked "maquette", hidden from search engines | Any public release |
| 3 | Is the first release public site plus back office only? | Yes. It needs no student data, so it can go live sooner | Phase 1 |
| 4 | Where will it be hosted, and can the host run Node? | A server in Algeria with root access | Phase 2 |
| 5 | Who approves content, in both languages? | One named person at the institute | Phase 2 |

## 4. Phases

### Phase 0: foundation

| Task | Agent |
| :--- | :--- |
| 0.1 Create the repository (decision 1). Require PHP 8.4 in `composer.json` | main session |
| 0.2 Run the pending Laravel Boost setup that `backend/CLAUDE.md` asks for | `backend-laravel` |
| 0.3 Remove the commerce, consultation, review and certificate code with its routes, tables and tests | `backend-laravel` |
| 0.4 Install Inertia, Fortify and Filament; set up roles; drop `users.role` | `backend-laravel` |
| 0.5 Design home, programme and news pages from DESIGN.md. **You approve before 0.6** | `frontend-inertia` |
| 0.6 React entry point in `backend/resources/js`: FR/AR layout, design tokens, base components | `frontend-inertia` |
| 0.7 Delete root `src/`, `server.ts` and the Node server once 0.6 has taken what it needs | `frontend-inertia` |
| 0.8 Working Docker setup with MariaDB, and GitHub Actions running every gate | `devops` |

**Done when** a fresh clone starts with one command, `/fr` and `/ar` render from the server in the right
direction, an admin can sign in at `/admin`, and CI is green.

### Phase 1: public site and back office

| Task | Agent |
| :--- | :--- |
| 1.1 Tables, models, policies and factories for programmes, posts, documents, pages, contact messages | `backend-laravel` |
| 1.2 Filament screens for `admin` and `editor`, with French and Arabic fields | `backend-laravel` |
| 1.3 First content files, each fact carrying its source and status | `content-editor` |
| 1.4 Home, institute, programmes, admission | `frontend-inertia` |
| 1.5 News, documents, contact, legal pages | `frontend-inertia` |
| 1.6 Page titles, link previews, sitemap, `hreflang` | `frontend-inertia` |
| 1.7 End-to-end tests in both languages | `qa-verifier` |
| 1.8 Security review | `security-reviewer` |

1.1 and 1.3 can run together. 1.4 and 1.5 need 1.1.

**Done when** an editor can publish an announcement with a PDF and see it on `/fr` and `/ar` without help,
and every quality gate passes.

### Phase 2: content and launch

| Task | Owner |
| :--- | :--- |
| 2.1 Replace every `to confirm` item with confirmed content | institute, `content-editor` |
| 2.2 Arabic and French proofreading by a person | institute |
| 2.3 Server, domain, TLS, backups, and one tested restore | `devops` |
| 2.4 Personal-data formalities | institute |
| 2.5 Short staff guide in French and Arabic, and a training session | `content-editor`, you |
| 2.6 Final test and security pass on staging | `qa-verifier`, `security-reviewer` |

**Done when** the institute signs off, a restore has worked, and no unconfirmed fact is on the site.

### Phase 3: student and teacher area

Promotions, student import, private files and teacher announcements. Write its detailed plan after
launch, with real users' feedback. It needs its own security review because it stores student data.

## 5. The agents

Definitions are in `.claude/agents/`; shared rules are in the root `CLAUDE.md`.

| Agent | Does | May edit |
| :--- | :--- | :--- |
| `content-editor` | FR/AR text, fact-checking, content files | `docs/infsp-tebessa/`, `backend/database/content/`, `backend/lang/` |
| `backend-laravel` | Database, models, policies, Filament, PHP tests | `backend/` except the areas other agents own |
| `frontend-inertia` | React pages, layout, Arabic direction, accessibility | `backend/resources/js/`, `backend/resources/css/` |
| `devops` | Docker, CI, deployment, backups | `docker/`, `docker-compose.yml`, `.github/`, `Makefile` |
| `qa-verifier` | Runs the app and tests it, reports defects | `backend/tests/e2e/` only |
| `security-reviewer` | Reviews access, uploads and personal data | nothing (no edit tools) |

**How a task runs**

1. The main session picks one task and gives it to one agent with its "done when" line.
2. The agent works in its own files, runs its checks, and reports what it ran and what failed.
3. `qa-verifier` tests user-facing work. `security-reviewer` checks sign-in, uploads, roles or personal data.
4. The main session fixes or sends back, then commits. **You approve at the end of each phase.**

Agents run in parallel only when their files do not overlap. There is no separate "architect" agent: the
main session keeps the overall view, and splitting it would lose context.

## 6. Main risks

| Risk | What we do |
| :--- | :--- |
| Publishing as an official body without approval | Decision 2 comes before any public release |
| Content arrives late: the usual reason these sites stay on placeholder text | Send the request list in CONTENT.md now; pages without content stay hidden |
| Wrong admission information misleads candidates | Only confirmed facts; show the year and the last-updated date |
| Weak Arabic text or layout | Arabic is tested on every page and proofread by a person |
| Staff stop updating the site | Simple back office, short guide, one-language publishing allowed |
