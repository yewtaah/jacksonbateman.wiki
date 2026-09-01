# jacksonbateman.com — Wiki

Working notes for the [jacksonbateman.com](https://jacksonbateman.com) repository ([source](https://github.com/yewtaah/jacksonbateman)) — a static, dependency-free site built with plain HTML/CSS/JS and deployed via GitHub Pages (see `CNAME`).

## Pages

- **[Site Revamp — 2026 Skills Pivot](Site-Revamp-2026)** — the current redesign moving the site from an acting/casting portfolio to a professional & academic profile.

## Conventions

- No build step, no framework — edit the `.html` files directly, shared styling lives in `assets/css/style.css`, shared behavior in `assets/js/main.js`.
- Nav, footer, and page-header markup are duplicated per page (not componentized) — when changing the nav or footer, update every page.
- Changes land via pull request on a feature branch, not direct commits to `main`.
