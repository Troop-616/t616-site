# Custom Domain Setup: t616.org

How to move `t616.org` from GoDaddy's "Websites + Marketing" site builder to this
GitHub Pages site. GoDaddy **stays** the domain registrar and DNS host; only the
website moves.

The site is structurally prepared: all internal links use relative paths and
there are no hardcoded references to `troop-616.github.io`. GitHub Pages serves
`/about-us` from `about-us.html`, so the old GoDaddy page URLs keep working.

**No code change is needed for the domain.** This site is deployed by a GitHub
Actions workflow (`.github/workflows/deploy.yml`, Pages "build type: workflow").
GitHub's docs: *"If you are publishing from a custom GitHub Actions workflow, no
`CNAME` file is created, and any existing `CNAME` file is ignored and is not
required."* The custom domain is set only in **Settings → Pages**.

---

## The current DNS (as of 2026-12-13)

Read from public DNS. Confirm it matches what GoDaddy shows before changing anything.

| Type | Name     | Value                                   | What it is                     | Action                |
|------|----------|-----------------------------------------|--------------------------------|-----------------------|
| A    | @        | 76.223.105.230                          | GoDaddy Websites + Marketing   | **Delete**            |
| A    | @        | 13.248.243.5                            | GoDaddy Websites + Marketing   | **Delete**            |
| CNAME| www      | @ (t616.org)                            | www follows apex               | **Change** to `troop-616.github.io` |
| MX   | @        | smtp.secureserver.net (priority 0)      | GoDaddy email forwarding       | Do not touch          |
| MX   | @        | mailstore1.secureserver.net (prio 10)   | GoDaddy email forwarding       | Do not touch          |
| TXT  | @        | `v=spf1 include:secureserver.net -all`  | SPF for GoDaddy mail           | Do not touch          |
| TXT  | _dmarc   | `v=DMARC1; p=reject; ...`               | DMARC                          | Do not touch          |
| TXT  | @        | `D8027853`                              | Unknown (verification token)   | Do not touch          |
| NS   | @        | ns31/ns32.domaincontrol.com             | GoDaddy nameservers            | Do not touch          |

**Only the two A records and the www CNAME change.** Leave every other record
alone, including any you see in GoDaddy that aren't listed here (for example
`_domainconnect`, `pop`, `imap`, `smtp`, `email` CNAMEs). Do not change the
nameservers. Email for any `@t616.org` forwarding addresses depends on the MX,
SPF and DMARC records.

There are no CAA or wildcard (`*`) records today. Keep it that way: GitHub warns
that wildcard records put the domain *"at an immediate risk of domain takeovers,
even if you verify the domain."* If anyone ever adds a CAA record, one must allow
`letsencrypt.org` or HTTPS will fail.

---

## Before cutover

### 1. Back up the GoDaddy site and account data

GoDaddy's builder has no usable export, so:

- [ ] Keep the backup of the live pages and images (raw HTML + every image/PDF).
- [ ] In the GoDaddy dashboard, export or record: contact-form submissions,
      contacts/subscribers, the list of site member accounts, and every email
      forwarding address and where it forwards to.
- [ ] Take screenshots of the whole DNS zone for `t616.org` (or use GoDaddy's
      zone-file export if your DNS page offers one). This is your rollback reference.
- [ ] Confirm who owns the GoDaddy account and that a second troop adult can get in.

### 2. Verify t616.org for the Troop-616 GitHub organization

This stops any other GitHub account from claiming `t616.org` on GitHub Pages.
It is done in the **organization's** settings, not the repository's.

1. On GitHub, go to the **Troop-616** organization → **Settings**.
2. In the sidebar, under "Code, planning, and automation", click **Pages**.
3. Click **Add a domain**, enter `t616.org`, click **Add domain**.
4. GitHub shows a TXT record to create. The name looks like
   `_github-pages-challenge-Troop-616.t616.org` and the value is a random code.
5. In GoDaddy → DNS for `t616.org` → **Add New Record**:
   - Type: **TXT**
   - Name: `_github-pages-challenge-Troop-616` (GoDaddy wants the name *without*
     `.t616.org`; copy the prefix exactly as GitHub shows it)
   - Value: the code GitHub shows
   - TTL: default (1 hour)
6. Wait (minutes, up to 24 hours), then check it is visible:
   ```bash
   dig _github-pages-challenge-Troop-616.t616.org +short TXT
   ```
7. Back in GitHub, click **Continue verifying** → **Verify**.

**Never delete this TXT record.** GitHub: *"To make sure your custom domain
remains verified, keep the TXT record in your domain's DNS configuration."*

### 3. Lower the TTL a day ahead

The day before cutover, edit the two A records and the www CNAME and set their
TTL to the lowest value GoDaddy offers (½ hour or a custom value, if available).
Records are 1 hour today, so this mainly makes a rollback faster. Don't change
TTLs on the MX/TXT records.

### 4. Check that the GitHub site is ready

- [ ] The latest deploy on `main` succeeded and https://troop-616.github.io/t616-site/
      looks right.
- [ ] The custom 404 page is deployed. Old GoDaddy-only URLs (`/photos`,
      `/contact-us`, `/members`) land on it, and it points visitors to
      TroopWebHost for photos, member login and the contact form.

---

## Cutover (do all of this in one sitting)

The old site goes offline when you disconnect it, and the new one appears once
DNS updates, so expect a short gap (usually minutes, up to an hour or two).

### 5. Disconnect the domain from the Websites + Marketing site

In GoDaddy, open the Websites + Marketing site's settings and disconnect/remove
`t616.org` from the site. Do **not** cancel the plan yet, and do **not** touch the
domain itself. Afterwards, reopen the DNS page and confirm the MX, TXT and NS
records are all still there (compare with your screenshots).

If GoDaddy won't let you edit or delete the A records in step 7, or they come back
after you delete them, the domain is probably still connected to the site builder.

### 6. Set the custom domain in the repository

GitHub's docs say to add the domain to the Pages site **before** pointing DNS at
GitHub, so nobody else can host something on it in between.

1. Go to https://github.com/Troop-616/t616-site → **Settings → Pages**.
2. Under **Custom domain**, enter `t616.org` and click **Save**.
3. The DNS check will fail until step 7 propagates. That's expected.

From now on, `troop-616.github.io/t616-site` redirects to `t616.org`.

### 7. Change DNS in GoDaddy

1. **Delete** the two old A records for `@` (`76.223.105.230` and `13.248.243.5`).
   Leaving them in place means some visitors would still reach GoDaddy.
2. **Add** four A records for `@`:

   | Type | Name | Value           |
   |------|------|-----------------|
   | A    | @    | 185.199.108.153 |
   | A    | @    | 185.199.109.153 |
   | A    | @    | 185.199.110.153 |
   | A    | @    | 185.199.111.153 |

3. **Edit** the `www` CNAME: change its value from `@` to `troop-616.github.io`
   (the organization's address, without `/t616-site`). GitHub warns that
   pointing www at the apex causes HTTPS problems. GitHub will then redirect
   `www.t616.org` to `t616.org` automatically.
4. *(Optional, IPv6)* Add four AAAA records for `@`. GitHub recommends keeping
   the A records alongside them:

   | Type | Name | Value               |
   |------|------|---------------------|
   | AAAA | @    | 2606:50c0:8000::153 |
   | AAAA | @    | 2606:50c0:8001::153 |
   | AAAA | @    | 2606:50c0:8002::153 |
   | AAAA | @    | 2606:50c0:8003::153 |

5. Don't touch anything else.

### 8. Confirm DNS

```bash
dig t616.org +noall +answer -t A      # only the four 185.199.x.153 addresses
dig t616.org +noall +answer -t AAAA   # the 2606:50c0 addresses, if you added them
dig www.t616.org +noall +answer       # CNAME troop-616.github.io
dig t616.org +noall +answer -t MX     # unchanged: smtp + mailstore1.secureserver.net
```

(On Windows, use `Resolve-DnsName t616.org -Type A` instead of `dig`.)

---

## After cutover

### 9. Test

- [ ] **Settings → Pages** shows "DNS check successful".
- [ ] `http://t616.org` and `http://www.t616.org` load the new site.
- [ ] Old URLs work: `/about-us`, `/resources`, `/links`,
      `/t616-eagle-scout-stories`.
- [ ] `/photos`, `/members` and a made-up URL (e.g. `/nope`) show the custom
      404 page, styled correctly.
- [ ] Send a test email to each `@t616.org` forwarding address and confirm it arrives.

### 10. Enable Enforce HTTPS

GitHub issues a Let's Encrypt certificate automatically. It can take up to an hour
for HTTPS to work, and up to 24 hours before the **Enforce HTTPS** checkbox becomes
available. When it is, check **Enforce HTTPS** in Settings → Pages, then confirm:

- [ ] `https://t616.org` loads with a valid padlock.
- [ ] `http://t616.org` redirects to `https://t616.org`.
- [ ] `https://www.t616.org` redirects to `https://t616.org`.

If the certificate is stuck, remove the custom domain in Settings → Pages, save,
re-add `t616.org`, and save again.

### 11. Wait 1–2 weeks, then cancel only the site builder

Keep the Websites + Marketing plan for 1–2 weeks as a fallback. Then:

1. Before cancelling, check in GoDaddy's email dashboard which product the email
   forwarding belongs to. If it is listed under the Websites + Marketing plan
   rather than the domain, ask GoDaddy support how to keep it before you cancel.
2. In GoDaddy → **Renewals & Billing** → manage subscriptions → the
   **Websites + Marketing** product → **Cancel Plan**.
   **Do not** choose "Cancel Domain".
3. Confirm `t616.org` is still listed as active with **auto-renew on**.
4. Re-check the DNS zone (A, CNAME, MX, TXT all as above).
5. Send another test email to each forwarding address.
6. Update the "Live site" URL in `README.md` to `https://t616.org`.

---

## Rollback (only while the Websites + Marketing plan is still active)

1. In Settings → Pages, remove the custom domain.
2. In GoDaddy, delete the four `185.199.x.153` A records (and any AAAA records),
   re-add A records `76.223.105.230` and `13.248.243.5`, and set the `www` CNAME
   back to `@`.
3. Reconnect `t616.org` to the Websites + Marketing site.

---

## Troubleshooting

- **"DNS check unsuccessful" / site doesn't load:** check that only the four GitHub
  A records exist for `@` (old GoDaddy A records still present is the usual cause),
  that `www` points to `troop-616.github.io`, and that a few hours have passed.
  DNS changes can take up to 24–48 hours worldwide.
- **The verification TXT record isn't found:** make sure the GoDaddy Name field
  holds only `_github-pages-challenge-Troop-616`, not the full `...t616.org` name.
- **Email stopped working:** compare the MX/TXT records against the table at the
  top and your screenshots, and restore anything that changed.
