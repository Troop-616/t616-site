# Boy Scout Troop 616 Website

Welcome to the official repository for the Troop 616 public website! This site is designed to be lightweight, responsive, and completely self-contained. It serves as a beautiful front page to welcome prospective families, while linking directly to **TroopWebHost (TWH)** for member logins, the calendar, the photo gallery, and the Contact Us form.

This codebase is built using **vanilla HTML, CSS, and a little JavaScript** (no heavy frameworks like React, Node, or Vite), making it extremely fast, easy to learn, and 100% free to host.

---

## 📂 Project Structure

The source files live in the repository, and `build.py` compiles them into the **`_site/`** folder, which is what GitHub Pages publishes. `_site/` is generated on every build and is not committed.

```
t616-site/ (Git Root)
├── build.py                # Python compiler (run this to build pages)
├── style.css               # Global stylesheet
├── AGENTS.md               # Instructions for AI assistants (Claude, Cursor, Copilot, ...)
├── CLAUDE.md               # Points to AGENTS.md
├── pyproject.toml, uv.lock # Python dependencies (managed with uv)
│
├── docs/                   # Documentation for people
│   ├── WEBADMIN_GUIDE.md   # Scout Webadmin handoff & reference guide
│   ├── CUSTOM_DOMAIN_SETUP.md # Pointing t616.org at this site
│   └── TODO.md             # Project backlog
│
├── content/                # Data files (auto-updated from TroopWebHost)
│   ├── events.yaml         # Upcoming events
│   └── highlights.yaml     # Past adventure photos
│
├── src/t616_site/          # Python package
│   └── sync_twh_events.py  # Playwright script that syncs events from TroopWebHost
│
├── templates/              # Shared layout
│   ├── header.html         # Top navigation and logo (edit here to change menus)
│   └── footer.html         # Footer links, meeting schedule, copyright
│
├── pages/                  # Page body content (EDIT THESE!)
│   ├── index.body.html
│   ├── about-us.body.html
│   ├── resources.body.html
│   ├── links.body.html
│   ├── t616-eagle-scout-stories.body.html
│   └── 404.body.html       # "Page Not Found" page
│
├── assets/                 # Images and documents
│   ├── images/             # Logos, banner photos, and icons
│   └── downloads/          # Planners, checklists, guides (lowercase_snake_case names)
│
├── .github/workflows/      # deploy.yml (build + publish), sync_events.yml (daily sync)
│
└── _site/                  # GENERATED website output (not committed, never edit)
```

---

## 🛠️ How to Edit the Website (For Scouts)

This site uses a template compiler so that you don't have to copy-paste the header and footer navigation menus onto every single page.

### Initial Setup (One-time)
Before making edits locally, set up the project dependencies in your terminal:
```bash
# Option A: Using uv (Recommended)
uv sync

# Option B: Using standard Python (Fallback)
python3 -m pip install pyyaml beautifulsoup4
```

### Step 1: Make your changes
* **To edit page content** (like adding a resource or updating text): Open the corresponding file in `pages/` (e.g., `pages/resources.body.html`).
* **To change the logo or the navigation menu**: Edit `templates/header.html`.
* **To change the meeting times or footer links**: Edit `templates/footer.html`.
* **To update styles (colors, fonts, layout)**: Edit `style.css` in the root.
* **To add a new document to download**: Drop the file in the root `assets/downloads/` with a descriptive lowercase_snake_case name and link to it in `pages/resources.body.html` (see the template in `AGENTS.md`).

### Step 2: Compile the pages (locally for testing)
After saving your changes, open your terminal, navigate to this folder, and run:
```bash
# Recommended (using uv):
uv run build.py

# Fallback (standard Python):
python3 build.py
```
This merges your body content with the templates, saves the result in the `_site/` folder (along with `404.html`, `robots.txt`, and `sitemap.xml`), and then runs automatic checks:
* **Broken links**: every local link and image must point to a real file.
* **Privacy (PII)**: flags phone numbers and personal email addresses.
* **File sizes**: images max 3 MB, PDFs/documents max 15 MB.
* **Link safety**: links that open in a new tab must include `rel="noopener noreferrer"`.

Add `--fail-on-broken` (as the deploy does) to make any problem stop the build. *Note: Never edit files in `_site/` directly; they are regenerated on every build.*

### Step 3: Preview locally
You can preview your changes exactly as they will look on the internet by starting a local web server:
```bash
python3 -m http.server 8000 --directory _site
```
Then, open your web browser and go to `http://localhost:8000`. Press `Ctrl + C` in the terminal to stop the server when done.

---

## 🔄 Dynamic Event Syncing

The homepage displays two sections dynamically loaded from the troop's official **TroopWebHost** portal:
1. **Upcoming Meetings & Outings** (derived from upcoming calendar events)
2. **Highlights from Past Adventures** (derived from recent past events containing photo gallery uploads)

### How it works:
* A background sync script (**`src/t616_site/sync_twh_events.py`**) launches a headless browser (via Playwright) to navigate the troop's public page, scrape events and high-resolution photo gallery details, and write them to the data files in `content/`.
* A **GitHub Actions Workflow** (`sync_events.yml`) runs this scraper automatically **every day at 6:00 AM UTC**.
* If any new events or photos are detected, it commits them directly to the repository and triggers a rebuild/deploy workflow automatically.

### Running a Manual Sync:
If you need to force an immediate sync of events/photos, you can run the sync script manually from your local command line:

#### Option A: Using uv (Recommended)
1. Initialize the virtual environment and fetch chromium browser:
   ```bash
   uv sync
   uv run playwright install chromium
   ```
2. Run the sync and rebuild:
   ```bash
   uv run sync-twh-events
   uv run build.py
   ```

#### Option B: Using standard Python (Fallback)
1. Install dependencies for your interpreter:
   ```bash
   python3 -m pip install playwright beautifulsoup4 pyyaml
   python3 -m playwright install chromium
   ```
2. Run the sync and rebuild:
   ```bash
   python3 src/t616_site/sync_twh_events.py
   python3 build.py
   ```

---

## 🚀 Hosting & Automated Deployment

This website is hosted on **GitHub Pages** and is automatically built and deployed by **GitHub Actions** (`deploy.yml`) on every push to the `main` branch, and after each daily event sync that finds changes. If the build's checks fail, the deploy stops and the last good version stays live.

The custom domain is configured in the repository's **Settings → Pages** (not with a `CNAME` file). Any unknown URL, including old links from the previous GoDaddy site such as `/photos` or `/members`, shows the custom "Page Not Found" page, which points visitors to TroopWebHost.

**Live site:** https://troop-616.github.io/t616-site/ (moving to https://t616.org; see [docs/CUSTOM_DOMAIN_SETUP.md](docs/CUSTOM_DOMAIN_SETUP.md))

---

## 📚 Documentation

* **[Scout Webadmin Handoff & Reference Guide](docs/WEBADMIN_GUIDE.md)**: setting up your computer, using AI assistants, and the 6-month Webadmin handoff checklist.
* **[Custom Domain Setup](docs/CUSTOM_DOMAIN_SETUP.md)**: moving `t616.org` from GoDaddy's site builder to this site.
* **[Project Backlog](docs/TODO.md)**: content and admin tasks anyone can pick up.
* **[AGENTS.md](AGENTS.md)**: the rules AI assistants (Claude Code, Cursor, Copilot, and others) follow in this repository. AI editors read it automatically.
