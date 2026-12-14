# AGENTS.md

Instructions for AI coding assistants (Claude Code, Cursor, GitHub Copilot, Codex,
Gemini and others) working in this repository. This is the single source of truth:
`CLAUDE.md`, `.cursorrules` and `.github/copilot-instructions.md` only point here.

## Project Overview

Static website for Boy Scout Troop 616 (Scripps Ranch, San Diego), built with
vanilla HTML/CSS/JS and a custom Python template compiler (`build.py`). No Node.js,
no React, no build frameworks. Deployed to GitHub Pages by a GitHub Actions workflow;
the public domain is `t616.org`. Member logins, the photo gallery, the calendar and
the contact form live on TroopWebHost, not on this site.

## Commands

```bash
# One-time setup
uv sync
uv run playwright install chromium   # Only needed for event syncing

# Build the site (always run after any change)
uv run build.py

# Build with CI strictness (fails on broken links, PII, or oversized assets)
uv run build.py --fail-on-broken

# Preview locally
python3 -m http.server 8000 --directory _site
# Then open http://localhost:8000

# Sync upcoming events and past photo highlights from TroopWebHost
uv run sync-twh-events
```

Fallback if `uv` is unavailable: `python3 build.py` (after `pip install pyyaml beautifulsoup4`).

## Repository Layout

| Path | What it is |
|---|---|
| `build.py` | The whole build pipeline (templates → `_site/`, plus checks) |
| `pages/*.body.html` | Page body content: **edit these for content** |
| `templates/header.html`, `templates/footer.html` | Shared navigation, `<head>`, footer, meeting times |
| `style.css` | The single global stylesheet |
| `assets/images/`, `assets/downloads/` | Images and downloadable PDFs/DOCs |
| `content/events.yaml`, `content/highlights.yaml` | Upcoming events and photo highlights (synced from TroopWebHost) |
| `src/t616_site/sync_twh_events.py` | The TroopWebHost sync script (`uv run sync-twh-events`) |
| `docs/` | Human documentation: webadmin handoff guide, custom domain setup |
| `_site/` | **Generated** website output (gitignored) |

## CRITICAL: Never Edit `_site/`

**`_site/` is entirely auto-generated.** Every file in it (HTML pages, `style.css`,
`assets/`, `robots.txt`, `sitemap.xml`) is overwritten on every `build.py` run, and
it is not committed. Always edit the source files instead:

| What to change | Where to edit |
|---|---|
| Page body content | `pages/*.body.html` |
| Navigation menu / `<head>` | `templates/header.html` |
| Footer, meeting times | `templates/footer.html` |
| Styles | `style.css` (root) |
| Images, downloads | `assets/images/`, `assets/downloads/` |
| Upcoming events / highlights | `content/events.yaml`, `content/highlights.yaml` (or run the sync) |
| Site URL for sitemap/robots | `SITE_URL` in `build.py` |

Always run `uv run build.py` after making changes, and remind the user to do so if
you can't run it yourself.

## Architecture: Template Compilation System

For each page in the `pages` list at the top of `build.py`:

1. Reads `templates/header.html` and substitutes `{{title}}` and the active-nav
   placeholders (`{{index_active}}`, `{{about_active}}`, etc.) with `"active"` or `""`.
2. Reads the corresponding `pages/*.body.html` file.
3. Replaces `<!-- EVENTS_PLACEHOLDER -->` and `<!-- HIGHLIGHTS_PLACEHOLDER -->` in the
   body with cards rendered from `content/events.yaml` and `content/highlights.yaml`.
4. If the page has a `base_href`, inserts `<base href="...">` into `<head>`
   (used by `404.html`, which GitHub Pages serves at any URL depth).
5. Concatenates header + body + `templates/footer.html` and writes `_site/<filename>`.

It then writes `_site/robots.txt` and `_site/sitemap.xml` (every page except those
with `"in_sitemap": False`, such as `404.html`) and runs these checks:

- **Link verification:** every relative `href`/`src` must resolve to a file in `_site/`.
- **PII scan:** flags phone numbers and personal emails in `pages/`, `templates/` and
  `style.css`. Allowed email domains: `t616.org`, `troop616.org`, `troopwebhost.org`,
  `scouting.org`, `github.com`, `vimeo.com`.
- **File size check:** images/other assets max 3 MB; PDFs/docs max 15 MB.
- **Link security:** every `target="_blank"` link must have `rel="noopener noreferrer"`.

`--fail-on-broken` (used in CI) turns any failure into a non-zero exit.

## Common Tasks

### Events and photo highlights
Don't hand-edit event cards in `pages/index.body.html`. They are generated from
`content/events.yaml` and `content/highlights.yaml`, which the daily sync overwrites
from TroopWebHost. Add or change events in TroopWebHost and let the sync pick them up.

### Add a downloadable resource
Save the file in `assets/downloads/` with a descriptive lowercase snake_case name
(e.g. `winter_camp_tips.pdf`), then add a block to the right category in
`pages/resources.body.html`:

```html
<div class="resource-item">
  <div class="resource-info">
    <span class="resource-name">Document Name</span>
    <span class="resource-type">PDF Download</span>
  </div>
  <a href="assets/downloads/your_file.pdf" target="_blank" rel="noopener noreferrer" class="resource-btn" aria-label="Download PDF">⬇</a>
</div>
```

### Add a new page
1. Create `pages/your-page.body.html`.
2. Add a nav item to `templates/header.html`:
   `<li><a href="your-page.html" class="nav-link {{your_page_active}}">Your Page</a></li>`
3. Add a footer link to `templates/footer.html`:
   `<li><a href="your-page.html" class="footer-link">Your Page</a></li>`
4. In `build.py`, add an entry to the `pages` list and add `"your_page_active"` to the
   `keys` list inside `build_site()`. New pages are added to the sitemap automatically.
5. Run `uv run build.py`.

## Design System

Use the CSS variables defined in `style.css`; do not hardcode colors.

- Primary (Forest Green): `#0A4F39`
- Secondary (Scout Gold): `#E5A93B`
- Text (Charcoal Dark): `#2b302a`
- Background (Warm white): `#fcfcfb`
- Accent backgrounds: `#eef5f1` (light green), `#fffcf6` (light gold)
- Fonts: Montserrat (headings), Inter (body), loaded from Google Fonts in the header template
- Layout: CSS Flexbox/Grid only; the mobile nav is toggled by vanilla JS in `templates/footer.html`

## Safety Rules for Content

- Don't publish meeting locations, phone numbers or personal emails. The site
  deliberately omits meeting addresses. The PII scan catches some of this, not all.
- Keep logins, forms and anything needing a server on TroopWebHost; GitHub Pages
  only serves static files.

## Formatting Requirements (enforced by pre-commit)

- No trailing whitespace on any line
- Every file ends with exactly one `\n` (no blank trailing line)
- LF line endings only, no CRLF
- No merge conflict markers
- No files over 5 MB

## CI/CD

Two GitHub Actions workflows:

- **`deploy.yml`:** on push to `main` (or manual run), runs
  `uv run build.py --fail-on-broken` and deploys `_site/` to GitHub Pages. Fails hard
  on broken links, PII, or oversized assets, leaving the last good version live.
- **`sync_events.yml`:** daily at 6:00 AM UTC, scrapes TroopWebHost, and commits
  updated `content/*.yaml` files if they changed, which triggers `deploy.yml`.

The custom domain (`t616.org`) is set in the repository's Settings → Pages, not by a
`CNAME` file; see `docs/CUSTOM_DOMAIN_SETUP.md`.
