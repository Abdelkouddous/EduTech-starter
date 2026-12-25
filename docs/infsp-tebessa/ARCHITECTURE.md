# INFSPM Tébessa: architecture of v1.0.0

Read [PLAN.md](PLAN.md) and [REQUIREMENTS.md](REQUIREMENTS.md) first for scope. Facts about the institute are in [CONTENT.md](CONTENT.md), the look is in
[DESIGN.md](DESIGN.md).

## 1. Decision: Next.js in front, FastAPI behind

The owner chose Python with FastAPI, and the most widely used frontend framework (2026-12-25). That is **React**, at
about 41.5% of respondents in reports of the Stack Overflow 2026 survey, against 17.2% for Vue and 16% for Angular.
**Next.js** is its most used framework, and it renders pages on the server, which this site needs.

```mermaid
flowchart LR
    V[Visitors] --> N[Nginx + TLS]
    E[Institute staff] --> N
    N -->|/fr, /ar| X[Next.js / React]
    N -->|/admin| A[FastAPI + Starlette-Admin]
    N -->|images, PDF| F[(Public files)]
    X -->|private network, /api/v1| A
    A -->|on publish: refresh these pages| X
    A --> D[(PostgreSQL)]
    A --> F
    D --> B[Daily off-site backup]
    F --> B
```

| Part | Choice | Why |
| :--- | :--- | :--- |
| Public site | Next.js 16, React 19, TypeScript | Server-rendered pages; large community and job market |
| Languages | next-intl | `/fr` and `/ar` routes, translations, dates |
| Styles | Tailwind CSS 4 | Colours and sizes from DESIGN.md become variables |
| Menu, dialogs, tabs | Radix UI | Accessible by keyboard, works right to left |
| Icons | Lucide | |
| API | FastAPI, Python 3.13, Uvicorn | Owner's choice |
| Data | SQLAlchemy 2, Alembic, PostgreSQL | Standard, typed |
| Back office | Starlette-Admin, inside FastAPI | Forms, uploads, French interface, built-in protection against forged requests |
| Passwords, rich text | pwdlib with Argon2, nh3 | |
| Tooling | uv, Ruff, mypy, pytest; npm, ESLint, Playwright | |

Checked on 2026-12-25: next-intl accepts Next.js 16, and Radix UI accepts React 19. FastAPI 0.168 and Starlette-Admin
1.0 were installed together, and a record with French and Arabic titles was created through the French back office, in
a throwaway test. Next.js and FastAPI have not been run together yet: that is the first task of phase 0. Pin all versions.

### How the two sides stay in step

- FastAPI describes its API; a command turns that description into TypeScript types (`openapi-typescript`). CI fails if
  they are out of date. That tool currently needs TypeScript 5, so pin TypeScript 5 although 7 is out.
- **The browser never calls FastAPI directly.** Next.js reads the API on the private network and sends finished pages.
  The contact form goes through Next.js, which forwards the visitor's address so that rate limits work.
- Public pages are cached. When staff publish, FastAPI tells Next.js which pages to refresh, with a shared secret.
  A timed refresh every minute covers a missed call, and scheduled or expiring announcements.
- React components run on the server by default. Only the parts that need interaction are sent to the phone.

### What this choice costs

- **Two applications to run, test and update** instead of one, and a Node process on the server. For an information
  site alone, templates inside FastAPI would be lighter. Next.js pays off with the student area and e-learning.
- Sign-in and roles for staff are built by hand. Keep them minimal and test them well.
- Next.js releases a major version often, and security updates must be applied quickly.
- Nothing from the EduTech starter's code is reused.

## 2. Repository layout

```
api/                 FastAPI
  app/  main.py  config.py  db.py  models/  schemas/  services/  routes/  admin/
  migrations/  tests/  pyproject.toml
web/                 Next.js
  src/app/[locale]/  src/components/  src/lib/  messages/fr.json  messages/ar.json
  public/  package.json
content/             first content, with source and status
e2e/                 Playwright tests of the whole site
deploy/              Docker, Nginx, backup scripts
```

## 3. Pages

Public URLs start with `/fr` or `/ar`. `/` redirects to the saved or browser language, and to Arabic otherwise.

| Page | Path after the language |
| :--- | :--- |
| Home | `/` |
| The institute, with the director's message | `/institut` |
| Programmes, and one page each | `/formations`, `/formations/{slug}` |
| Admission | `/admission` |
| News, and one page per announcement | `/actualites`, `/actualites/{slug}` |
| Documents | `/documents` |
| Contact | `/contact` |
| Legal and privacy | `/mentions-legales`, `/confidentialite` |

Next.js serves these, plus `/sitemap.xml` and `/robots.txt`. FastAPI serves `/admin`. Nginx does not expose `/api`,
and FastAPI's automatic pages (`/docs`, `/redoc`, `/openapi.json`) are off in production.

**One source of truth.** Every announcement has its own dated, permanent link, so Facebook posts can point to it.
Changed announcements show the date of the last update; expired ones move to an archive, their links still work.

## 4. Data model

| Table | Main fields |
| :--- | :--- |
| `programmes` | code, slug, name*, short_name, summary*, careers*, duration_years, is_published |
| `programme_modules` | programme_id, semester, name*, coefficient, credits, position |
| `programme_wilayas` | programme_id, wilaya_code, academic_year |
| `posts` | type (news, announcement, competition, result, event), slug, title*, excerpt*, body*, image, is_pinned, published_at, expires_at, event_starts_at, author_id |
| `documents` | title*, category, file, published_at, post_id (optional) |
| `pages` | key, title*, body* |
| `settings` | one row: contact details, director, links |
| `contact_messages` | name, email, phone, subject, body, handled_at |
| `staff_users` | name, email, password_hash, role, is_active |
| `audit_log` | staff_user_id, action, object, date |

`*` means two columns, `_fr` and `_ar`: simple to query and to edit side by side. If one is empty, the page shows the
other language with the right text direction and a short notice.

Two roles: `admin` (everything) and `editor` (posts, documents, pages, contact messages). Only staff can sign in.

## 5. Security and privacy

- Session cookie signed, `HttpOnly`, `Secure`, `SameSite=Lax`; new session at sign-in; sign-out ends it.
- Rate limits on sign-in and the contact form, in Nginx and in the application.
- Permission checks in the admin code for every screen and action, not just hidden menu items.
- No public registration. The first admin is created by a command. An admin resets forgotten passwords in v1.
- Uploads: allowed types and size, content checked, new random name, never executed.
- `dangerouslySetInnerHTML` is allowed only for text that FastAPI cleaned with nh3.
- Secrets stay on the server: nothing private in a `NEXT_PUBLIC_` variable.
- The page-refresh address accepts only calls with the shared secret.
- Security headers, including a content security policy.
- Competition results contain personal data: publish registration numbers, not names, unless the institute decides otherwise.
- Contact messages are deleted after a set period. No advertising or analytics cookies.
- Algerian law 18-07, amended by law 25-11, applies to public bodies. The institute confirms the formalities with its
  legal contact before launch.

## 6. Languages and accessibility

- `lang` and `dir` are set by the server. Use logical classes (`ms-`, `pe-`, `text-start`), never left or right.
- Wrap phone numbers, codes and emails in `<bdi>`. Host the fonts ourselves.
- Aim for WCAG 2.1 AA: keyboard, visible focus, contrast, labels, alternative text.

## 7. Hosting

One Linux server with Docker Compose: Nginx, Next.js, FastAPI, PostgreSQL. Prefer hosting in Algeria, and a `.dz` name
registered by the institute. A password-protected staging copy. Daily encrypted off-site backups, with a restore tested
before launch. GitHub Actions runs the checks; a person approves each release.

## 8. Quality gates

| Gate | Tool | Blocks a merge when |
| :--- | :--- | :--- |
| Style and types | Ruff, mypy, ESLint, `tsc` | any error, or outdated API types |
| Behaviour | pytest on PostgreSQL | any failure, or a staff action without a "forbidden" test |
| Migrations | Alembic | upgrade fails, or models and migrations differ |
| Real pages | Playwright, FR and AR, 375 and 1280 px | an error, or sideways scrolling |
| Accessibility | axe | a serious or critical issue |
| Performance | Lighthouse, mobile | largest content paint above 2.5 s |
| Dependencies | pip-audit, npm audit | a known vulnerability with a fix available |
| Content | check against CONTENT.md | placeholder text, or an unconfirmed fact on a release |

## 9. Later versions

See the roadmap in [REQUIREMENTS.md](REQUIREMENTS.md), including what v1.0.0 prepares and what it leaves out on purpose.
Likely additions, only when their version starts:

| Version | Added to the architecture |
| :--- | :--- |
| v1.1 | A small background worker for alerts |
| v1.2 | pgvector, an indexing job run on publish, an AI provider behind our own interface, a test set of questions |
| v2.0 | Student sign-in, private files served after a permission check |
| v3.0 | Video storage, course tables, a teacher area in Next.js |
