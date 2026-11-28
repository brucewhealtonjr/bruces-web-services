# Development and launch

## Project layout

Use `drupal/recommended-project` with the web server document root at `web/`. Track `composer.json`, `composer.lock`, custom code, suitable DDEV configuration, and exported configuration. Do not commit credentials, environment-specific secrets, uploads, database dumps, or generated dependencies.

```text
docs/
config/sync/
.ddev/
composer.json
composer.lock
vendor/                         # Composer-managed
web/                            # Document root
  core/                         # Composer-managed; never edit
  modules/{contrib,custom}/
  themes/contrib/
  themes/custom/bruce_web/      # Starterkit-based theme
  sites/default/files/          # Uploads; not committed
```

## Local environment

Investigate DDEV in WSL2 and reuse existing tooling where possible. DDEV supplies PHP and Composer inside its containers; separate Windows installations are not assumed. Before installation or configuration, verify the WSL distribution and version, Docker engine and WSL integration, DDEV, and tools already available inside WSL. Evaluate the tradeoff between the existing Windows workspace and a WSL-filesystem checkout; do not move files or change system configuration without approval.

### Environment inspection (2026-11-16)

- Windows has Git, VS Code, the Codex and Remote - WSL extensions, a Docker client, and the WSL command. No DDEV, Composer, PHP, or Drush was found on the Windows PATH.
- Ubuntu-24.04 is installed as a WSL2 distribution. Ubuntu has DDEV 1.24.1, Composer 2.10.1, PHP 8.1.2, and Git; Drush was not found on its PATH. DDEV's runtime version check could not complete because its Docker context was unavailable.
- The Docker Desktop Linux engine was not reachable during inspection. Its running state and WSL integration require verification once Docker is available.
- Ubuntu's host PHP 8.1 does not meet Drupal 11's requirements. DDEV can supply a compatible PHP version inside its container; no host PHP upgrade is assumed. Drush can be installed as a project dependency later.
- A Git repository was initialized. Git detected different ownership when run as the Windows user; use a command-scoped safe-directory option if needed rather than changing global Git configuration.

Use Drupal 11's supported stable release, Composer, Drush, Drupal configuration management, and Git. Align local PHP and database versions with confirmed production support. Use core Media, Media Library, Views, Contact, roles and permissions where practical. Consider compatible, security-supported versions of Metatag and Simple XML Sitemap; add structured data and spam protection only when justified and verified. Run cron and verify contact delivery.

## Hosting and deployment prerequisites

Before deployment, verify the host's supported PHP version and extensions, database and version, web server, ability to use `web/` as the document root, Composer and Drush availability, SSH or other deployment method, HTTPS, cron, mail, permissions, backups, and restoration. Host capabilities are currently unverified; do not connect to the server as part of preparation.

As a baseline, Drupal 11.4 supports PHP 8.3 or newer within its documented compatibility range; Drupal 11's database minimums include MySQL 8.0 and MariaDB 10.6. Check the exact selected core release and modules, current security support, and all PHP extensions before selecting production versions. Sources: [Drupal PHP requirements](https://www.drupal.org/docs/getting-started/system-requirements/php-requirements) and [database requirements](https://www.drupal.org/docs/getting-started/system-requirements/database-server-requirements).

Test locked dependencies and exported configuration in staging. Back up the database and uploads before release. Deploy tested code and dependencies, run database updates, import configuration, and rebuild caches using the host's supported workflow. Transfer uploads separately and preserve production content. Configuration synchronization requires environments derived from the same Drupal site, including its UUID; it does not transfer content or media. Verify pages, forms, email delivery, cron, indexing settings, logs, and permissions. Maintain and test a rollback and restoration procedure.

## Quality checks

Test desktop and mobile layouts, keyboard navigation, focus visibility, semantic headings, contrast, forms and labels, editorial workflows, media uploads, links, performance, metadata, sitemap, indexing, backups, and restore. Keep staging out of search indexes. Do not touch existing live sites or deploy during project preparation.
