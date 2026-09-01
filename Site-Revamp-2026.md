# Site Revamp — 2026 Skills Pivot

**Status:** In review — [PR #1](https://github.com/yewtaah/jacksonbateman/pull/1) on branch `skills-pivot-revamp`, awaiting Jackson's (`JaxB04`) review before merge.

## Why

The site had been built as a musical-theatre acting/casting portfolio (headshots, show credits, a "Now Booking" call to action). Jackson is now pursuing a business career — he's studying Economics with a minor in Business Analytics in the Honors College at the University of Houston — so the site's job changed from "get cast" to "get an internship or entry-level role." This revamp repositions the site as a professional/academic profile aimed at employers, while keeping the performing-arts background as a supporting, secondary part of the story rather than the headline.

## What changed

**Information architecture** — nav consolidated from `Home / About / Resume / Headshots / Gallery / Music / Contact` to `Home / About / Resume / Performing Arts / Contact`:

- **Resume** is now the professional résumé — education, work experience, academic honors, and skills.
- **Performing Arts** is a new hub page holding what used to be the entire résumé (theatre/film/concert credits, training, special skills), and links out to the existing Headshots, Gallery, and Music pages, which are no longer in the top-level nav.
- **About** now tells the actual story: a strong academic foundation in high school, Musical Theatre training at AMDA in New York, a decision to pursue a transfer to NYU for Economics, and landing at the University of Houston's Honors College after that transfer was complicated.
- **Home** and **Contact** copy moved from casting/booking language ("Now Booking," "Book Jackson") to opportunity language (internships, entry-level roles, networking).

**Visual design** — replaced the prior dark, Broadway-poster theme (Bungee display font, neon gold/crimson/blue on near-black) with a new "field ledger" system: a parchment/ink/brass palette, Fraunces (serif display) + Inter (body) + IBM Plex Mono (stats, dates, tags) for type, and a recurring ledger/line-chart motif (an ascending trend line in the hero, reused as the connecting line in the About page's timeline). The Performing Arts wing keeps a muted burgundy accent as a quiet visual cue that you've stepped into that section.

## Content sourcing

Résumé and biographical content came directly from Jackson's dad (Scott) during the session that produced this revamp:

- Work experience (store manager, waiter, coding instructor, current internship) — described verbally.
- Academic record — sourced from Cinco Ranch HS report cards/transcript and a PSAT score report he shared. **The specific figures are in the PR itself, not repeated here**, pending Jackson's sign-off (see the note below).
- Performance credits — cross-referenced against a 2024 Green Room 42 concert program bio. Note: that bio describes Jackson as an AMDA "graduate," but he withdrew before completing the program to pursue a transfer to NYU. The site says "trained at AMDA," not "graduate," to keep this accurate.

## Open follow-ups

- `assets/pdf/jackson-bateman-resume.pdf` is still the old acting résumé. It's now linked only from the Performing Arts page ("Download Acting Résumé"). The new business-focused Resume page has no PDF download until an updated one exists.
- The 3D-digitization internship's employer name wasn't provided, so the résumé describes the work without naming the company.
- No expected graduation date is listed (just "In Progress").
- **Privacy:** the PR currently includes specific academic figures (GPA, class rank, standardized test percentile) pulled from private school records. The repo is public, so this content is technically visible on GitHub right now even though it hasn't reached the live site (nothing merges to `main` — and therefore nothing deploys to jacksonbateman.com — until the PR is merged). Per instruction, this stays unmerged until Jackson explicitly reviews and approves.
