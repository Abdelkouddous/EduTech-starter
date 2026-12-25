# INFSPM Tébessa: requirements and roadmap

v1.0.0 is a commitment. Later versions are **proposals**: each one needs the institute's agreement, its own detailed
plan and, where it holds student data, its own security review.

## 1. v1.0.0: the official information site

| ID | Requirement | Accepted when |
| :--- | :--- | :--- |
| INF-1 | Home page with pinned announcement, news, programmes, admission summary, contact | An editor changes any of these without a developer |
| INF-2 | The institute: presentation, director's message, organisation, facilities | Sections without confirmed content stay hidden |
| INF-3 | One page per programme: role, careers, modules by semester, wilayas served | Credits per semester are checked at entry |
| INF-4 | Admission: conditions, steps, documents, calendar | The academic year and last update are shown |
| NEWS-1 | News, announcements, competitions, results, events, each with a permanent dated link | The link still works after expiry |
| NEWS-2 | Filter by type, search in both languages, archive | An Arabic search ignores vowel marks and alef variants |
| NEWS-3 | Schedule, pin and expire an announcement | It appears and disappears at the set time |
| DOC-1 | PDF library by category | Size and date are shown; other file types are refused |
| CON-1 | Contact form and details | Messages reach the back office; repeated sending is limited |
| STAFF-1 | Back office with `admin` and `editor` roles, and an activity log | Each forbidden action has a test |
| STAFF-2 | A published change is visible quickly | Within one minute on the public site |
| I18N-1 | French and Arabic everywhere, with a notice when one is missing | Every page tested in both |
| Q-1 | Fast on a phone | Largest content paint under 2.5 s |
| Q-2 | Accessible | WCAG 2.1 AA, no serious axe issue |
| Q-3 | Easy to find and share | Titles, previews, sitemap, language links |
| Q-4 | Recoverable | A backup restore has been tested |

**Not in v1.0.0:** student accounts, courses, online registration, payments, mobile app, newsletter, AI.

## 2. Roadmap

| Version | Theme | Main features | Needs first |
| :--- | :--- | :--- | :--- |
| **v1.1** | Reach | Email or web alerts for new announcements, event calendar export, photo gallery, simple privacy-friendly statistics | v1.0.0 used regularly by staff |
| **v1.2** | AI search | Ask a question in Arabic or French; the answer comes only from published pages and links to its sources | Enough confirmed content |
| **v2.0** | Student area | Accounts created by the institute, timetables, announcements and files by promotion, private results | Personal-data formalities, class lists |
| **v2.1** | Online services | Pre-registration file, certificate requests, appointment booking, follow-up of a request | An agreed process and a responsible person |
| **v3.0** | E-learning | Courses by module, quizzes, progress, teacher area, placement logbook | Teachers willing to produce content |
| **v3.1** | AI for learning | Revision assistant limited to the teacher's course files, quiz drafts approved by the teacher | v3.0 content, a budget, clear rules |
| **Any time after v2.0** | Mobile | Installable web app first; a native app only if that is not enough | v2.0 |

### Rules for every AI feature

1. Answer only from the institute's own published or approved content, with a link to the source.
2. If the content does not hold the answer, say so and point to the contact page.
3. No medical advice, and no admission decision or prediction.
4. No student data sent to an outside service without a legal basis and the institute's agreement.
5. Measure before release: a set of real questions in both languages, with expected answers, run on every change.
6. A monthly spending limit, and an off switch in the back office.

## 3. What v1.0.0 prepares, and what it does not

| Prepared now, at almost no cost | Why it helps later |
| :--- | :--- |
| Business rules in `services/`, separate from routes | New routes, jobs and AI features reuse them |
| Typed, versioned API under `/api/v1` | A student area or mobile app can use it |
| PostgreSQL | pgvector adds AI search without another database |
| Stable ids, language and update date on all content | Search index can be refreshed piece by piece |
| Staff users in their own table | Student accounts never mix with staff rights |

**Not prepared on purpose:** no empty tables, unused roles, hidden pages or AI libraries. They cost time now and are
usually wrong later.
