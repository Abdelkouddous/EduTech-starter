# INFSPM Tébessa: project plan

**Status: v1.0.0 direction chosen (institutional site, Next.js and FastAPI). Design approval pending. No application code yet.**

Companion files: [REQUIREMENTS.md](REQUIREMENTS.md) (v1.0.0 requirements and later versions),
[ARCHITECTURE.md](ARCHITECTURE.md) (how it is built), [DESIGN.md](DESIGN.md) (how it looks),
[CONTENT.md](CONTENT.md) (facts, sources, gaps).

## 1. Goal of v1.0.0

**One platform that holds the official information and news about the institute and its programmes**, in Arabic and
French, kept up to date by staff without a developer.

## 2. Scope

| In v1.0.0 | Not in v1.0.0 |
| :--- | :--- |
| Home, institute, programmes, admission | Student and teacher accounts |
| News, announcements, results, events | Courses and e-learning |
| Documents to download | Online registration, payments |
| Contact form, legal pages | Mobile app, newsletter |
| Staff back office, two roles | AI features |

The right-hand column is planned by version in REQUIREMENTS.md.

## 3. Decisions

| # | Question | Answer |
| :-- | :--- | :--- |
| 1 | What is v1.0.0? | **Decided:** institutional site, information only |
| 2 | Which stack? | **Decided:** Next.js (React) for the site, FastAPI (Python) behind it |
| 3 | Where does it live? | **Open.** Recommended: a new repository, since no starter code is reused. Blocks phase 0 |
| 4 | Is the design approved? | **Open.** Blocks phase 1 |
| 5 | Written approval to publish in the institute's name, and rights to the logo's emblem? | **Open.** Blocks launch |
| 6 | Hosting, and who approves content in both languages? | **Open.** Blocks phase 3 |

## 4. Phases

### Phase 0: finish the design, prepare the project
- Design the missing screens: institute, admission, documents, contact, single announcement. (`frontend-nextjs`)
- Create the repository; copy `CLAUDE.md`, `.claude/agents/` and these documents into it. (main session)
- Prove the riskiest link first: publish in FastAPI, see it on a cached Next.js page. (`backend-fastapi`, `frontend-nextjs`)
- Project skeleton, Docker, PostgreSQL, GitHub Actions with every gate. (`devops`, `backend-fastapi`)

**Done when** a fresh clone starts with one command, `/fr` and `/ar` answer in the right direction, and CI is green.

### Phase 1: data and back office
- Tables, migrations, publishing rules. (`backend-fastapi`)
- Staff sign-in, roles, activity log, back office screens. (`backend-fastapi`)
- First content files, each fact with source and status. (`content-editor`)
- Review of sign-in, roles and uploads. (`security-reviewer`)

**Done when** an editor can publish a bilingual announcement with a PDF, and is refused on admin-only screens.

### Phase 2: public site
- Layout, components and all pages from the approved design. (`frontend-nextjs`)
- API, search, filters, archive, contact form. (`backend-fastapi`, then `frontend-nextjs`)
- Link previews, sitemap, `hreflang`. (`frontend-nextjs`)
- Tests of the main journeys in both languages. (`qa-verifier`)

**Done when** every gate passes on every page.

### Phase 3: content and launch
- Confirmed content, proofread by a person in both languages. (institute, `content-editor`)
- Server, domain, TLS, backups, one tested restore. (`devops`)
- Short staff guide and a training session. (`content-editor`, you)
- Final checks on staging. (`qa-verifier`, `security-reviewer`)

**Done when** the institute signs off and no unconfirmed fact is on the site.

## 5. How agents work

Definitions are in `.claude/agents/`. The main session gives one task to one agent, checks the result, and commits.
`qa-verifier` tests user-facing work; `security-reviewer` checks sign-in, uploads, roles and personal data. Agents run
in parallel only when their files do not overlap. **You approve at the end of each phase.**

You are also learning Python here, so each backend hand-over ends with a short explanation of the one or two ideas
worth understanding in that change.

## 6. Main risks

| Risk | What we do |
| :--- | :--- |
| Content arrives late | Send the request list in CONTENT.md now; empty pages stay hidden |
| Wrong admission information | Confirmed facts only, with year and last update |
| Later versions creep into v1.0.0 | Anything not listed in REQUIREMENTS.md section 1 waits |
| Two applications drift apart | Types generated from the API, checked in CI |
| Home-made sign-in has a flaw | Keep it small, test refusals, review before launch |
| Staff stop updating the site | Simple screens, short guide, one-language publishing allowed |
| Publishing without approval, or logo rights | Decision 5 comes before launch |
