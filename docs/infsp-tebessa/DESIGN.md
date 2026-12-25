# INFSPM Tébessa: design direction

**Goal:** the page structure of infspm-alger.com, with the finish of a leading nursing school.

## 1. References

Search results most consistently give this top three for QS Nursing 2026: University of Pennsylvania,
King's College London, Johns Hopkins. The QS page itself was not opened.

| School | Studied? |
| :--- | :--- |
| King's College London, https://www.kcl.ac.uk/nmpc | **Yes**: full home page on 2026-12-25, desktop only |
| Penn Nursing, https://www.nursing.upenn.edu/ | **No**: the site refuses automated browsers (403) |
| Johns Hopkins, https://nursing.jhu.edu/ | **No**: the site refuses automated browsers (403) |

This direction therefore rests on King's. Full-page screenshots of the other two, taken by hand, would complete it.

## 2. What we take from King's, and what we change

| King's does | We do |
| :--- | :--- |
| Large photo of people in uniform, short message in a dark panel | Same idea, real photos of the institute |
| Six-slide rotating banner | One fixed image and message: lighter, and nothing is hidden |
| News and events straight after the banner, each with a date | Same; announcements matter most to our visitors |
| Three "Study with us" cards on a pale band | Our four programmes as cards |
| "Get to know us" cards | Institute, director's message, placements |
| Round icons with rankings | Only confirmed figures. The section stays hidden until we have some |
| Dark footer in columns with contact details | Same |
| Few colours, square corners, generous spacing | Same principles, our own colours |

We borrow principles, never their logo, photos, text, fonts or exact layout.

## 3. Home page, in order

1. Slim top bar: language switch, phone
2. Header: logo, name in the current language, menu (Institute, Programmes, Admission, News, Documents, Contact)
3. Main image, one sentence, two buttons: "Programmes" and "Admission"
4. Pinned announcement, only when there is one
5. News and events, with dates
6. The four programmes
7. Director's message, with portrait
8. Admission in brief, and wilayas served
9. Life at the institute: placements, facilities, photos
10. Contact, map link, footer

Compared with infspm-alger.com, programmes and admission are added; the app banner and newsletter are left out.

## 4. Visual system (colours sampled from the logo)

| Role | Colour | Contrast |
| :--- | :--- | :--- |
| Main image background, footer, dark panels | `#1E496C`, the logo's cap | white text 9.4 |
| Buttons and links | `#0E6FA3`, the logo's caduceus, darkened to stay readable | white text 5.5 |
| Pale bands | `#EEF6FB` | links 5.0 |
| Body text | `#12212E` | |
| Accent, for arches and thin lines | `#35A8DF`, the logo's ring | never as text on white (2.7) |
| Light accent, for announcements and labels on dark | `#C3E4F5` | body text 12.3 |

**Logo:** received on 2026-12-25 as a JPEG and used unaltered, cut out of its background. Two points to settle with the
institute before launch: a vector file, and the rights to the emblem, which shows traces of a stock-image watermark.

- **Type:** IBM Plex Sans and IBM Plex Sans Arabic, one family across both scripts, hosted on our server.
- **Signature:** a Roman arch around the main photo and the director's portrait, a nod to the arch in Tébessa.
- **Shape:** otherwise square corners, thin borders, almost no shadow, no gradients.
- **Photos:** real and local. Stock images may fill a private prototype but never the live site.
- **Motion:** short hover and focus changes only.

## 5. Mockup and tools

Mockup: https://claude.ai/artifact/6xH2z7iN6Vvsbg119TXUbP (private). All eight page types of
v1.0.0 in French and Arabic, desktop and mobile, plus a sheet with palette, type, components and states (one language
only, expired, no result, message sent). Legal pages follow the announcement layout, without its side box.

**Photos in the mockup are placeholders** from Unsplash (free licence), not the institute. Replace all of them before
launch. The director is a neutral silhouette, never a stranger's portrait.

| Need | Tool |
| :--- | :--- |
| Design and comments | the Claude canvas above |
| Styles | Tailwind CSS 4, colours and sizes as variables |
| Site | Next.js and React |
| Accessible menus, dialogs, tabs | Radix UI |
| Icons | Lucide |
| Component catalogue | a development-only page showing every component in both languages |
| Checks | Playwright, axe, Lighthouse |

## 6. Ready when

- Home, programme and news pages are approved as designs, in Arabic and French, at 375 px and 1280 px.
- Set beside the references, the site holds up on photo quality, spacing and readability.
