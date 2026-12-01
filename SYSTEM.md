---
card: 3                      # format version (uroboro-handbook rules/system-card.md)
name: privacy-consent (consent banner)
company: uroboro             # README and LICENSE name Ubiko as maintainer and copyright holder
visibility: public           # public repo: sensitive blocks point to the private privacy-system card
brain: Uroboro
summary: >-
  A cookie consent banner for websites: it blocks analytics and marketing cookies until the visitor agrees (Québec
  Law 25) and drives Google Consent Mode v2 in Basic mode. Platform-independent, no dependencies; the code part of
  the private privacy-system.
status: live                 # loaded on client sites from jsDelivr (per-site list: private, see privacy-system SYSTEM.md)
version: 0.1.10              # consent.js header and ubkConsent.version; latest git tag
deployed_ref: >-
  Git tags served by jsDelivr (cdn.jsdelivr.net/gh/UbikoSystems/privacy-consent@<tag>/consent.js), pinned per site
  with an SRI hash. Live sites load 0.1.8, 0.1.9 or 0.1.10 (per-site list: private, see privacy-system SYSTEM.md).
  main is not served to any site.
release_tag: 0.1.10          # tags 0.1.0 → 0.1.10, protected (can't be moved or deleted)
owner_role: Tech lead
repo: https://github.com/UbikoSystems/privacy-consent
runtime: >-
  The visitor's browser: vanilla JS, no dependencies, Shadow DOM (consent.js), plus an inline head snippet that
  sets the Consent Mode defaults before Google Tag Manager. Demo / QA page on GitHub Pages.
docs:
  readme: README.md
  status: none               # no status file here; private: see privacy-system SYSTEM.md
  learnings: none            # private: see privacy-system SYSTEM.md
  license: LICENSE           # proprietary; source public only so the CDN can serve it
  install: README.md         # "Install (2 steps)"; head-snippet.html
clickup: "private: see privacy-system SYSTEM.md"
serves: "private: see privacy-system SYSTEM.md"   # sites operated by the company or its clients under a written agreement (LICENSE)
drive: "private: see privacy-system SYSTEM.md"    # this repo has no Drive folder of its own
integrations:
  - jsdelivr: serves consent.js from each git tag (compressed)
  - github_pages: demo and QA page (ubikosystems.github.io/privacy-consent/demo/)
  - google_consent_mode: gtag consent default / update (analytics_storage, ad_storage, ad_user_data, ad_personalization)
  - google_tag_manager: dataLayer event consent_update (consent_analytics, consent_marketing) for the site's tags
secrets: none                # the banner has no keys; the repo stores none
outputs:
  - what: consent.js at a tagged version
    where: jsDelivr (cdn.jsdelivr.net/gh/UbikoSystems/privacy-consent@<tag>/consent.js)
    cadence: per release (tag + new SRI hash)
    used_by: sites that pin that tag; their visitors
  - what: install snippet (head-snippet.html) and the SRI table
    where: this repo (README → Versions and integrity)
    cadence: per release
    used_by: Dev installing or updating a site
  - what: demo and theme generator
    where: https://ubikosystems.github.io/privacy-consent/demo/
    cadence: on each push to main (GitHub Pages builds from main)
    used_by: Dev, Tech lead (QA, theming)
accounts: "private: see privacy-system SYSTEM.md"
access: "private: see privacy-system SYSTEM.md"
data:
  personal_data: no          # no identifiers, no network calls in consent.js
  what: >-
    The visitor's consent choice only: ubk_consent cookie (config version, timestamp, analytics yes/no, marketing
    yes/no), 12 months. Privacy requests are handled outside this repo (private: see privacy-system SYSTEM.md).
  where: the visitor's browser (first-party cookie on the site's root domain)
  law: Québec Law 25 (README)
criticality: >-
  If consent.js fails to load on a site, the head snippet's "denied" defaults stay: no analytics or marketing tags
  fire and visitors can't make a choice; the site keeps working (deferred script, Shadow DOM). A change on main
  reaches no site until that site's pinned tag is changed. Who notices first: private, see privacy-system SYSTEM.md.
recovery: >-
  Tags are protected and each site pins a tag + SRI, so a bad release is rolled back by putting the previous tag and
  its hash back in the site's head (README → Versions and integrity). Releasing: new tag, compute the hash from the
  CDN file, update head-snippet.html and the README table.
costs: "private: see privacy-system SYSTEM.md"
last_verified: 2026-12-01    # checked against the repo's docs and code; live services not re-checked
related:
  - UbikoSystems/privacy-system: private repo with the docs, decisions, per-site installs and request procedure
---

# privacy-consent: system card

## What it does
- Shows a consent banner on first visit; nothing non-essential runs until the visitor chooses.
- Sets Google Consent Mode defaults to `denied`, then updates them and pushes a `consent_update` event on a choice.
- Remembers the choice for 12 months, reopens from a footer link, cleans analytics or marketing cookies on
  withdrawal, and speaks FR-CA, EN, ES or SV from `<html lang>`.

## How it is built
One script (`consent.js`, Shadow DOM, themed by CSS variables) plus a head snippet that holds the per-site config and
the Consent Mode defaults. Behavior and options: `README.md`.

## Entry points
- `head-snippet.html`: pasted first in a site's `<head>`.
- JavaScript API: `ubkConsent.open()`, `ubkConsent.get()`, `ubkConsent.reset()`.
- Reopen: `#cookie-preferences`, `#manage_cookies` or `[data-consent="open-prefs"]`.
- Demo / QA: `demo/index.html` (GitHub Pages).

## How to install or run
`README.md` → Install (2 steps); new versions: README → Versions and integrity.

## Outputs
The tagged `consent.js` on jsDelivr is the product; the snippet and the demo support installs (details in `outputs`
above).

Keep this card current: update it in the same commit as any change to what runs, what it connects to, who owns it or
where its files are (`rules/system-card.md` in uroboro-handbook).
