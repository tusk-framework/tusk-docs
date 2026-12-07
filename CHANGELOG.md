# Changelog

All notable changes to `tusk-framework/tusk-docs` are documented in this file.

## [0.2.0] - 2026-12-07

### Added
- Reworked `docs/index.md` with an ecosystem overview and guided end-to-end learning path.
- Added `docs/examples/tusk-app-walkthrough.md` covering `bootstrap/app.php`, DTO validation, attribute routing, `tusk.json`, and `curl`/PHPUnit verification.
- Added `docs/examples/tuskpress-architecture.md` covering Doctrine ORM, session isolation, PHPStan level 8, and non-root Docker Compose deployment.
- Added `docs/examples/usage-patterns.md` with practical recipes for REST APIs, security middlewares, secrets, Engine Control API monitoring, and migrations.
- Enabled `navigation.top` and `content.code.copy` in `mkdocs.yml` with a new `Examples & Patterns` section.

## [0.1.3] - 2026-12-07

### Added
- Documented `v1.1.0` security primitives (`PasswordHasher`, `TokenHasher`, `CorsMiddleware`, `CsrfMiddleware`, `SecurityHeadersMiddleware`) in `docs/guides/security.md`.
- Documented `v1.2.0` Engine Control API `v1` PHP SDK and provider-neutral components in `docs/guides/engine-sdk-and-components.md`.
- Added `.github/dependabot.yml` for `pip` and `github-actions` updates.

## [0.1.2] - 2026-12-07

### Changed
- **Documentation & Security Guides (`#8`)**: hardened the authentication guide, updated documentation for `tusk-framework` `v1.x`, and pinned MkDocs dependencies (`#6`, `#7`).
- **Golden Path (`#3`–`#5`)**: documented the RoadRunner application golden path.

## [0.1.1]

### Added
- Initial MkDocs documentation site for the Tusk Framework ecosystem.
