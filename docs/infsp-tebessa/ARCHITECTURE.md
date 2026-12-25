# INFSPM Tébessa: architecture

Read [PLAN.md](PLAN.md) first for scope and phases. Facts about the institute are in [CONTENT.md](CONTENT.md).

## 1. State of the starter

Measured on commit `8fc0d87` in a scratch copy, 2026-12-25.

| Check | Result |
| :--- | :--- |
| Backend tests | 18 pass, 140 assertions (PHP 8.3 with re-resolved dependencies; the lockfile needs PHP 8.4.1+) |
| Type-check and Vite build | pass |
| Web app talks to the Laravel API | **No.** All data comes from `src/data/initialData.ts` and `localStorage` |
| Web login | **Not real.** `AuthContext.login` takes no password and creates an account for any unknown email |
| Page URLs | **None.** Pages are a `currentTab` state, so nothing can be linked, shared or indexed |
| `npm start` (production) | **Crashes** at launch: `import.meta.url` is empty in the CommonJS bundle |
| `docker-compose` | **Miswired.** Nginx forwards to `frontend:5173`; the app listens on 3000 |
| SATIM payment webhook | **Unsafe.** An unsigned call approved a payment and enrolled the user (reproduced) |
| API login | No rate limit: 30 wrong passwords in a row were all processed (reproduced) |
| Payment receipts | Stored on the public disk |

So the backend is a real base. The web app is a visual prototype to take parts from, and it is a
shop for paid courses, while the institute is a public body whose students arrive through the DSP.

## 2. Decision: one Laravel application

```mermaid
flowchart LR
    V[Visitors] --> N
    S[Students and teachers] --> N
    A[Institute staff] --> N
    N[Nginx + TLS] --> L[Laravel 13 / PHP 8.4]
    L -->|public pages, student area| I[Inertia + React 19]
    L -->|/admin| F[Filament 5 back office]
    I -.->|server rendering| R[Node SSR process]
    L --> D[(MariaDB)]
    L --> P[(Private and public file disks)]
    D --> B[Daily off-site backup]
    P --> B
```

| Part | Choice | Why |
| :--- | :--- | :--- |
| Server | Laravel 13, PHP 8.4 | Already in the starter and tested |
| Public site and student area | Inertia 3, React 19, TypeScript, Tailwind 4 | Reuses the starter's components, with real URLs and server-rendered pages |
| Staff back office | Filament 5 | Gives staff forms, tables, uploads and roles; replaces a 1,213-line mock dashboard |
| Sign-in | Laravel Fortify, session cookies, no public registration | No token in `localStorage`; the institute creates the accounts |
| Roles | `spatie/laravel-permission` | Already installed |
| Bilingual content | `spatie/laravel-translatable` | One record holds both French and Arabic |
| Database | MariaDB in production and CI | Widely hosted; safer than SQLite when several staff write |

On 2026-12-25 the current releases of these packages declared support for Laravel 13. Some Spatie
packages need PHP 8.4.

### Options not chosen

| Option | Why not |
| :--- | :--- |
| Keep the separate React app and call the API | Weak search indexing and link previews, two apps to deploy, token handling in the browser |
| Next.js in front of the Laravel API | Good public pages, but a second server framework to run and maintain |
| WordPress | Quickest for a brochure site, but drops the starter, and the student area would need plugins |

**When to revisit:** if the host cannot run Node, turn server rendering off. Pages then render in the
browser and Laravel still sends the title and preview tags. If the mobile app enters scope, bring
back the `/api/v1` routes it needs.

## 3. What happens to the starter's code

| Keep | Adapt | Remove from this project |
| :--- | :--- | :--- |
| `InstituteSetting` | `Course` → `Programme` | Payments, SATIM, receipts, invoices, coupons |
| `AcademicTerm` | `CourseModule` → `ProgrammeModule` | Consultations and slots |
| Spatie roles | `Cohort` → `Promotion` | Course reviews and ratings |
| DomPDF | `CohortAnnouncement` → `PromotionAnnouncement` | Automatic certificates |
| Feature-test approach | Header, Footer, Hero, FAQ, Contact, About components | `server.ts`, the Gemini chatbot, demo role switcher, VPS guide |
| | `FileAttachment` → `Document` | `localStorage` contexts, demo accounts |

**Certificates.** The starter prints "République Algérienne Démocratique et Populaire" on a PDF issued
automatically at 100% progress. A public institute must not send out something that looks like a state
diploma, so this goes.

**Mobile.** `mobile/` is left alone and is not part of the first release.

## 4. Pages

Every public URL starts with `/fr` or `/ar`. `/` redirects to the visitor's saved or browser language,
and to Arabic otherwise.

| Page | Path after the language | Content |
| :--- | :--- | :--- |
| Home | `/` | Pinned announcements, programmes, news, events, director's message, contact |
| The institute | `/institut` | Presentation, history, director's message, organisation, facilities |
| Programmes | `/formations` and `/formations/{slug}` | Role, careers, modules by semester, wilayas served |
| Admission | `/admission` | Conditions, steps, documents, calendar, wilaya and programme table |
| News | `/actualites` and `/actualites/{slug}` | News, announcements, competitions, results, events |
| Documents | `/documents` | Rules, forms, timetables, filtered by type |
| Contact | `/contact` | Details, map link, form |
| Legal and privacy | `/mentions-legales`, `/confidentialite` | Publisher, host, personal data |
| Student area (phase 3) | `/espace` | Announcements, timetables and course files for the student's promotion |
| Back office | `/admin`, no language prefix | Staff only |

## 5. Data model

| Table | Main fields | Notes |
| :--- | :--- | :--- |
| `programmes` | code, slug, name*, short_name, summary*, careers*, duration_years, is_published | |
| `programme_modules` | programme_id, semester, name*, coefficient, credits, position | Import rejects a semester that does not total 30 credits, unless overridden |
| `programme_wilaya` | programme_id, wilaya_code, academic_term_id | Can change each year |
| `posts` | type, title*, slug, excerpt*, body*, is_pinned, published_at, expires_at, event_starts_at, author_id | One table for news, announcements, competitions, results and events |
| `documents` | title*, category, file, visibility, promotion_id, published_at | Visibility: public, students, promotion |
| `pages` | key, title*, body* | Presentation, director's message, legal pages |
| `contact_messages` | name, email, phone, subject, body, handled_at, handled_by | Deleted after a set period |
| `promotions` | programme_id, academic_term_id, name | Phase 3 |
| `student_profiles` | user_id, registration_number, promotion_id | Phase 3. Only what the area needs |
| `promotion_announcements`, `course_resources` | promotion_id, author_id, title, body or file | Phase 3 |

`*` holds French and Arabic. If one language is missing, the page shows the other with the right text
direction and a short notice, because staff will often publish in one language first.

### Roles

| Role | Can |
| :--- | :--- |
| `admin` | Everything, including users and settings |
| `editor` | Posts, documents, pages, contact messages |
| `teacher` (phase 3) | Announcements and files for assigned promotions |
| `student` (phase 3) | Read own promotion's content |

The starter keeps the role both in `users.role` and in Spatie's tables. Drop the column so they cannot disagree.

## 6. Security and privacy

- Rate-limit sign-in, password reset and the contact form. Two-factor sign-in for `admin`.
- Restricted files go on a private disk and through a policy check. Never a guessable public link.
- Validate uploads by type and size; clean rich text on the server before saving.
- `InstituteSetting` accepts only a fixed list of keys. The starter accepts any key.
- No demo accounts outside local development. The first admin is created by a command.
- Log staff changes: who published or deleted what.
- **Exam and competition results contain personal data.** By default publish registration numbers, not
  names, or put the list behind sign-in. The institute decides.
- Algerian law 18-07 on personal data, amended by law 25-11 of 2025, applies to public bodies. Guides
  describe a declaration to the ANPDP before processing starts. Have the institute's legal contact
  confirm what is required before launch.
- No analytics or advertising cookies by default.

## 7. Arabic, French and accessibility

- Set `lang` and `dir` on the server. Use logical Tailwind classes (`ms-`, `pe-`, `text-start`), not left or right.
- Format dates with `ar-DZ` and `fr-DZ`. `ar-DZ` gives the Algerian month names (أوت, not أغسطس).
- Wrap phone numbers, codes and emails in `<bdi>` so they read correctly inside Arabic.
- Host the fonts ourselves, with Arabic and Latin subsets.
- Aim for WCAG 2.1 AA: keyboard use, visible focus, contrast, labels, alternative text.

## 8. Hosting

| Topic | Choice |
| :--- | :--- |
| Server | One Linux server: Nginx, PHP-FPM 8.4, MariaDB, a queue worker, the Node SSR process |
| Location | Prefer hosting in Algeria: moving personal data abroad may need ANPDP authorisation |
| Domain | A `.dz` name registered by the institute, never by the developer |
| Environments | Local, a password-protected staging site hidden from search engines, production |
| Backups | Daily database and files, encrypted, off the server. Test a restore before launch |
| Releases | GitHub Actions runs all checks; production deploys only after a person approves |

## 9. Quality gates

| Gate | Tool | Blocks a merge when |
| :--- | :--- | :--- |
| Style and types | Pint, Larastan, `tsc` | any error |
| Behaviour | PHPUnit on MariaDB | any failure, or a protected route without a "forbidden" test |
| Real pages | Playwright in FR and AR, at 375 px and 1280 px | an error, or sideways scrolling |
| Accessibility | axe | a serious or critical issue |
| Performance | Lighthouse, mobile | largest content paint above 2.5 s on public pages |
| Content | check against CONTENT.md | placeholder text, or an unconfirmed fact on a release branch |
