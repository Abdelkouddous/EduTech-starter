# INFSPM Tébessa: architecture of v1.0.0

Read [PLAN.md](PLAN.md) first for scope. Facts about the institute are in [CONTENT.md](CONTENT.md), the look is in
[DESIGN.md](DESIGN.md).

## 1. Decision: one FastAPI application

The owner chose Python and FastAPI (2026-12-25). Server-rendered pages, a staff back office and one database, in one
application. No separate frontend, no Node process.

```mermaid
flowchart LR
    V[Visitors] --> N[Nginx + TLS]
    E[Institute staff] --> N
    N -->|public files| F[(Public files)]
    N --> A[FastAPI / Uvicorn]
    A -->|/fr, /ar| J[Jinja2 pages]
    A -->|/admin| S[Starlette-Admin]
    J --> D[(PostgreSQL)]
    S --> D
    S --> F
    D --> B[Daily off-site backup]
    F --> B
```

| Part | Choice | Why |
| :--- | :--- | :--- |
| Web | FastAPI, Python 3.13, Uvicorn | Owner's choice |
| Pages | Jinja2 templates | Good for search engines, link previews and slow phones |
| Styles | Tailwind CSS 4, standalone program | No Node. Colours and sizes from DESIGN.md become variables |
| Small interactions | Plain JavaScript for the mobile menu | Filters and search are normal links and forms |
| Data | SQLAlchemy 2, Alembic, PostgreSQL | Standard, typed; PostgreSQL can later hold AI search data (pgvector) |
| Back office | Starlette-Admin | Forms, uploads, French interface, built-in protection against forged requests |
| Passwords | pwdlib with Argon2 | Current recommendation in FastAPI's documentation |
| Rich text | nh3 | Cleans HTML before it is saved |
| Dates | Babel, `fr_DZ` and `ar_DZ` | Algerian month names |
| Tooling | uv, Ruff, mypy, pytest | One fast, common Python set |

On 2026-12-25, current releases of FastAPI and Starlette-Admin were installed together under Python 3.13 and a
bilingual record was created through the back office, in a throwaway test. Pin versions in `uv.lock`.

### What this choice costs

- **More to build by hand than Django or Laravel**: sign-in, roles, password reset and the media library. Keep them
  minimal, and test them well.
- **Nothing from the EduTech starter's code is reused.** Only the lessons, the design and the content carry over.
- **Starlette-Admin is a smaller project than Django's admin.** Keep business rules in our own code so it can be replaced.

## 2. Repository layout

```
app/
  main.py        application, middleware, error pages
  config.py      settings read from the environment
  db.py  models/ tables
  services/      business rules: publishing, files, contact
  web/           public routes, one module per section
  admin/         back office screens and sign-in
  templates/     layouts, components, pages
  static/        CSS, fonts, images
  i18n/          fr.json, ar.json
content/         first content, with source and status
migrations/      Alembic
styles/          Tailwind source
tests/           pytest; tests/e2e for Playwright
deploy/          Docker, Nginx, backup scripts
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

Outside the languages: `/admin`, `/sitemap.xml`, `/robots.txt`, `/health`. FastAPI's automatic API pages (`/docs`,
`/redoc`, `/openapi.json`) are off in production: v1 has no public API.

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
- Jinja2 escaping stays on. Only text cleaned by nh3 may be shown as HTML.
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

One Linux server with Docker Compose: Nginx, the application, PostgreSQL. Prefer hosting in Algeria, and a `.dz` name
registered by the institute. A password-protected staging copy. Daily encrypted off-site backups, with a restore tested
before launch. GitHub Actions runs the checks; a person approves each release.

## 8. Quality gates

| Gate | Tool | Blocks a merge when |
| :--- | :--- | :--- |
| Style and types | Ruff, mypy | any error |
| Behaviour | pytest on PostgreSQL | any failure, or a staff action without a "forbidden" test |
| Migrations | Alembic | upgrade fails, or models and migrations differ |
| Real pages | Playwright, FR and AR, 375 and 1280 px | an error, or sideways scrolling |
| Accessibility | axe | a serious or critical issue |
| Performance | Lighthouse, mobile | largest content paint above 2.5 s |
| Dependencies | pip-audit | a known vulnerability with a fix available |
| Content | check against CONTENT.md | placeholder text, or an unconfirmed fact on a release |

## 9. Room for later

Student accounts, e-learning and AI are not built or half-built in v1. What keeps the door open: rules live in
`services/`, so an API can use them later, and PostgreSQL supports pgvector. A good first AI feature would be a
search that answers in Arabic or French **only from published pages, with a link to the source**.
