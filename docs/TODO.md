# 📋 Troop 616 Website Project Backlog

This backlog contains ideas, feature requests, and administrative tasks to improve the website. Scouts and adult leaders can pick up tasks from this list to keep the site fresh, fast, and feature-rich.

---

## ✍️ Content & Media Backlog (Scouts & Webadmins)

These tasks are great for Scout Webadmins, Historians, or any Scout looking to contribute to the website content.

- [ ] **Update the "Best Campouts" Presentation (PDF)**
  * **File**: `assets/downloads/best_campouts_presentation.pdf`
  * **Goal**: Update the PDF slideshow with photos and summaries of recent high-adventure trips (e.g. Kernville, Philmont, Emerald Bay). Keep file size under 15MB.
- [ ] **Update the Advancement Requirements Guide**
  * **Files**: `pages/resources.body.html`, `assets/downloads/advancement_2024.pdf`
  * **Goal**: Update the advancement resources, links, and PDF files to align with the latest BSA Rank Requirements.
- [ ] **Add More Eagle Scout Stories**
  * **File**: `pages/t616-eagle-scout-stories.body.html`
  * **Goal**: Interview recent Eagle Scouts from the troop, write up their service projects, and add their bios and photos to the Eagle Stories page.

---

## ⚙️ Administrative & GitHub Setup (Adult Advisors)

These tasks are for adult advisors who manage the hosting, domain and permissions.

- [ ] **Move t616.org to this site and cancel the GoDaddy site builder**
  * **Guide**: [CUSTOM_DOMAIN_SETUP.md](CUSTOM_DOMAIN_SETUP.md)
  * **Goal**: Verify the domain for the GitHub organization, point DNS at GitHub Pages, enable HTTPS, then cancel only the Websites + Marketing plan after 1–2 weeks. Keep the domain registration and email forwarding.
- [ ] **Establish GitHub Organization Redundancy** (high priority)
  * **Status**: As of 2026-12-13 the `Troop-616` organization has a single owner and the repository a single collaborator.
  * **Goal**: Add at least one other adult leader (e.g., Committee Chair or Scoutmaster) as an Owner of the GitHub Organization for backup access. Do the same for the GoDaddy account that holds the domain.
- [ ] **Set up a Relay/Forwarder Email**
  * **Goal**: Create a generic forwarder (e.g., `webadmin@t616.org`) in GoDaddy's email forwarding. Use this address for shared accounts so infrastructure isn't tied to personal email. The [Webadmin Guide](WEBADMIN_GUIDE.md) handoff checklist assumes this forwarder exists.
- [ ] **Keep the Eagle Scout count consistent**
  * **Goal**: The website says 164 Eagle Scouts; the TroopWebHost home page says 157. Ask a TroopWebHost admin to update it when a new Eagle is awarded, and update `pages/index.body.html` and `pages/t616-eagle-scout-stories.body.html` at the same time.
- [ ] **Onboard the Next Scout Webadmin**
  * **Goal**: Add the new Scout Webadmin's GitHub account to the repository with **Write** permissions and walk them through the [Webadmin Guide](WEBADMIN_GUIDE.md).
