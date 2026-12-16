# Vital Health — WordPress Block Theme & Plugins

A production-grade WordPress build for a fictional multi-specialty clinic network, written **from scratch, in code**: a block theme (Full Site Editing) plus a set of focused custom plugins for content, online booking, a patient portal, a dynamic hero slider and SEO.

> **Status:** 🚧 In active development — this is a learning and portfolio project. All clinic data is fictional.

---

## Goals

| Goal | Target |
|---|---|
| Lighthouse / PageSpeed (mobile) | **95+** in Performance, Accessibility, Best Practices and SEO |
| Accessibility | WCAG 2.2 AA |
| Languages | Portuguese (pt_BR) + English (en_US), ready for more |
| Page builders | **None** — native blocks, `theme.json` and custom blocks only |
| Admin experience | Everything editable from wp-admin, no code needed for content |

## Architecture

**Theme = presentation. Plugins = functionality.** Switching the theme must never delete clinics, professionals or appointments.

```
vital-health/
├── themes/
│   └── vital-theme/          # Block theme: theme.json, templates, parts, patterns, styles
├── plugins/
│   ├── vital-core/           # Custom post types, taxonomies, meta, Block Bindings, media rules
│   ├── vital-hero-slider/    # Admin-managed, responsive, accessible hero slider block
│   ├── vital-booking/        # Availability, appointments, REST API, booking flow
│   ├── vital-portal/         # Patient area: role, login, my appointments
│   └── vital-seo/            # JSON-LD schema, hreflang, breadcrumbs, llms.txt
├── docs/
│   └── decisions/            # Architecture Decision Records (ADRs)
└── .github/workflows/        # Continuous integration
```

### Tech stack

- **WordPress 7.0+**, **PHP 8.3** (minimum 8.1)
- Block theme with `theme.json` v3, block patterns, template parts and style variations
- Custom blocks with `@wordpress/scripts` (React) and the **Interactivity API** for front-end behavior
- Native custom fields with `register_post_meta()` + **Block Bindings API** (no ACF dependency)
- Content translation via Polylang; all code strings are i18n-ready (`vital-*` text domains)
- Design source of truth: Figma variables mapped 1:1 to `theme.json` presets

### Quality tooling

- **PHPCS** with WordPress Coding Standards + PHPCompatibilityWP
- **ESLint / Stylelint / Prettier** via `@wordpress/scripts`
- **GitHub Actions** CI on every push and pull request
- *(planned)* PHPUnit, Playwright end-to-end tests and Lighthouse CI budgets

## Local development

Requirements: PHP 8.1+, Composer 2, Node.js 20+ (see `.nvmrc`), a local WordPress install.

```bash
git clone git@github.com:<your-user>/vital-health.git
cd vital-health
composer install
npm install

# Link theme and plugins into your local WordPress
WP=/path/to/wordpress/wp-content
ln -s "$PWD/themes/vital-theme"  "$WP/themes/vital-theme"
for p in plugins/*/; do ln -s "$PWD/$p" "$WP/plugins/$(basename "$p")"; done
```

### Useful commands

| Command | What it does |
|---|---|
| `composer lint` | Check PHP against WordPress Coding Standards |
| `composer format` | Auto-fix PHP style issues |
| `npm run lint:js` | Lint JavaScript |
| `npm run lint:css` | Lint CSS |
| `npm run format` | Format JS/CSS/JSON with Prettier |

## Git workflow

- `main` is always deployable; work happens in short-lived branches (`feat/…`, `fix/…`, `docs/…`).
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/): `feat(booking): add availability endpoint`.
- Every merge to `main` goes through a pull request with passing CI.

## Roadmap

- [x] Design system foundations and Home page in Figma
- [ ] Theme scaffold and `theme.json` from design tokens
- [ ] Templates, template parts and patterns
- [ ] `vital-core`: custom post types and native meta fields
- [ ] `vital-hero-slider`: admin-managed slider block
- [ ] Contact form
- [ ] `vital-booking`: availability and appointments
- [ ] `vital-portal`: patient area
- [ ] `vital-seo`: structured data, hreflang, llms.txt
- [ ] Analytics: dataLayer events, GA4/GTM with Consent Mode
- [ ] Performance budget and Lighthouse CI
- [ ] Tests (PHPUnit, Playwright)

## Privacy note

This project treats health data as sensitive by design (LGPD art. 11 / HIPAA-aware). The patient portal stores appointment metadata only, never medical records.

## License

GPL-2.0-or-later, the same license as WordPress.
