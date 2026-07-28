# Men's Health Coaching Site — Design Handoff

Static HTML/CSS site, no build tools or framework required. Open `index.html`
directly in a browser, or serve the folder with any static server.

## Structure

```
index.html       Home
services.html    Services (3 coaching pillars + future clinical layer)
learn.html       Learn / resource library (educational content teasers)
subscribe.html   Newsletter signup
pricing.html     Pricing tiers
about.html       About / philosophy
contact.html     Contact + intake form
styles.css       Single shared stylesheet used by every page
```

All pages link to the same `styles.css` — update styles in one place and
every page picks it up.

## Brand name

The business name has not been finalized yet. Every occurrence in the copy
is a literal placeholder: `[Your Brand]`. Find-and-replace that string
across all `.html` files once a name is chosen. There's also a placeholder
email address (`hello@yourdomain.com`) and phone number (`(555) 000-0000`)
in the footer and contact page — replace with real contact details.

## Design system (for consistency if extending)

- **Palette:** soft blue / light teal / silver, defined as CSS custom
  properties at the top of `styles.css` (`--mist`, `--ink`, `--deep`,
  `--sky`, `--tide`, `--sand`, etc.) — change the values there rather than
  hardcoding new colors in the HTML.
- **Type:** Source Serif 4 (headlines), IBM Plex Sans (body), IBM Plex
  Mono (labels, data, eyebrow tags) — loaded via Google Fonts in the
  `<head>` of each page.
- **Signature element:** the "waterline" diagram on the homepage (symptoms
  listed above a dashed line, root causes below it) — this is the one
  distinctive visual idea the rest of the site is built to support. Worth
  preserving if the design evolves.

## Known placeholders / not yet wired up

- **Contact form** (`contact.html`) and **subscribe form**
  (`subscribe.html`) are front-end only. They show a confirmation message
  on submit but don't send anywhere. Needs a real backend, form service
  (e.g. Formspree), or CRM/email-provider integration (e.g. Calendly for
  booking, Mailchimp/ConvertKit for the newsletter).
- **Learn page** articles are teaser cards (title + 2–3 sentence
  description) — no full article pages exist yet.
- Legal disclaimer text in the footer is a starting point, not
  legal-review-approved language.

## Responsive behavior

Mobile nav collapses into a toggle menu below 940px width (see
`.nav-toggle` / `nav.primary.open` in `styles.css`). Grid layouts collapse
to single-column below 900px.
