# Development Progress — Bruce's Web Services (Drupal 11)

**Production URL:** https://svs.brucewhealton.com  
**Local DDEV URL:** https://bruce-web-services.ddev.site  
**Repository:** `~/projects/Bruce-Web-Services` (branch `main`, remote `origin` → `brucewhealton:~/git/bruce-web-services.git`)  
**Last Updated:** 2026-11-28

---

## Completed

- **Core Drupal 11.4.12 Platform:** Running locally on DDEV (PHP 8.3, MariaDB 10.11, Drush 13.8) and deployed to production at `https://svs.brucewhealton.com`.
- **Custom Theme (`bruce_web`):** Light ocean & sky-blue theme built on `stable9` with top-and-centered 16:9 YouTube intro video (`MbGjVVL6bd0`), pricing tables, service cards, and `node--service.html.twig`.
- **Phase 1 — Step 1.1 (Local DDEV Complete, Pending Content Review & Deploy Approval):**
  - Created local DB snapshot `pre-phase1-step1`.
  - Created structured `Service` content type (`service`) with 12 fields: short description, main body, featured image & video (Media Library), starting price, pricing model/details, related services/projects/articles, featured flag, display order, and SEO meta description.
  - Replaced static `/services` page with dynamic `/services` Views listing (sorted by display order) + `Featured Services` block display.
  - Published the first 3 priority service nodes locally for review:
    - `/services/website-repairs-troubleshooting` (\$75/hr baseline)
    - `/services/website-maintenance-support` (\$49–\$299+/mo tiers)
    - `/services/drupal-development-upgrades` (structured Drupal pricing breakdown)
  - Added `/pricing` page (hourly baseline, monthly care tiers, starter hosting from \$8.99/mo, and "How I Work With Modern AI Tools").
  - Updated Main Navigation to **Home · Services · Portfolio · Articles & Videos · Pricing · About · Contact**.
  - Linked homepage service cards directly to the 3 priority service nodes and `/pricing`.
  - Exported all new config cleanly to `config/sync/` and committed locally to `main`.

---

## Current Work

- Content review of the 3 priority service pages and `/pricing` in local DDEV (`https://bruce-web-services.ddev.site`).
- Ready to deploy Phase 1.1 to `https://svs.brucewhealton.com` upon explicit approval.

---

## Next Steps

- **Phase 2:** Evaluate/integrate Gutenberg (`drupal/gutenberg:^4.0@beta` or stable when released), build reusable 9:16 vertical + 16:9 landscape video-and-text components, embed the TNG genealogy video once URL is supplied, and expand Portfolio project fields (screenshots, videos, challenges, solutions, related services).
- **Phase 3:** Add the remaining 6 service pages, install/configure SEO modules (`metatag`, `simple_sitemap`, `pathauto`), and refine mobile/theme polish.
- **Phase 4:** Ongoing articles, companion videos, and client case studies.
