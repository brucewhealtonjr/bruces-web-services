# Project plan: Web Design & Development by Bruce Whealton

## Purpose and audience

Build a professional website for Bruce Whealton's web design, development, management, and technical services. Serve individuals, writers, professionals, small businesses, and organizations. Present Bruce's technical and creative experience in clear language, without assuming visitors know web terminology.

Explain editable websites before introducing the term content management system (CMS): owners can add and revise pages, publish articles and announcements, upload photos and documents, organize content, and keep information current without learning HTML or programming. Drupal and WordPress are examples. A simple site with infrequent changes may not need a CMS.

## Services

- Website design and development: new sites, redesigns, responsive layouts, navigation, and accessible design.
- Content management: Drupal and WordPress installation, configuration, customization, content organization, and training.
- Troubleshooting: diagnose errors, repair functionality, address performance, and work with existing sites.
- Maintenance and support: agreed software updates, backups, security, monitoring, and support.
- Search engine and AI search readiness: crawl access, sitemaps, indexing diagnostics, metadata, appropriate structured data, and monitoring. Do not promise search placement or inclusion in AI answers.
- Hosting: a separately priced service, distinct from maintenance, SEO, and content updates.
- Writing and creative services: complementary writing, editing, and content development.

## Technical direction

Use a supported stable Drupal 11 release, subject to hosting compatibility. Manage core and dependencies with Composer, use Drush for administrative tasks, and track project code and exported configuration in Git. Start a custom theme with Drupal Starterkit; use Twig, reusable components, content types, fields, Views, and blocks. Prefer core functionality over unnecessary contributed modules. Never modify Drupal core.

Plan a browser-editable site using standard pages, reusable services, portfolio/case studies, and articles. Add testimonials only when verified and permission is obtained. Use placeholders for unverified claims, project outcomes, contact details, testimonials, and prices. Confirm Bruce's contributions and permission before publishing case studies, including the Peder Zane project and Bruce's own creative-writing site.

## Stages

1. Document the plan, inspect the local environment, and identify hosting prerequisites.
2. After any required system changes are separately approved, establish an isolated local environment and confirm Drupal and hosting compatibility.
3. Create the Composer-managed project and Drupal content architecture.
4. Refine the approved visual direction and develop the custom theme and content.
5. Configure and test functionality, accessibility, security, performance, backups, and search readiness.
6. Review the site and prepare a hosting-specific deployment plan before any production changes.

Do not modify existing live sites, including the creative-writing site and webtrees installation, or deploy without appropriate authorization.
