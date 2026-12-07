# Full-Stack Reference (`tuskpress`)

[TuskPress](https://github.com/tusk-framework/tuskpress) is a full-stack, database-backed CMS built on `tusk-framework` `v1.2.0` and `tusk-engine` `v0.3.5`. It demonstrates how to organize a production-grade Tusk application with Doctrine ORM, sessions, CSRF protection, audit logging, static analysis, and Docker Compose.

## Layered Architecture

```text
tuskpress/
├── src/
│   ├── Domain/                     # Entities & domain events (Post, User, Option, UserRole)
│   ├── Infrastructure/
│   │   ├── Database/               # EntityManagerFactory (APP_DEBUG + DB_PORT)
│   │   └── Persistence/            # Doctrine ORM & DBAL repositories (scope: 'request')
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/              # Authenticated admin UI + installer
│   │   │   ├── Api/                # JSON REST endpoints (/wp-json/wp/v2/*)
│   │   │   └── Frontend/           # Public blog routes
│   │   └── Middleware/
│   │       ├── SessionMiddleware.php # PSR-7 cookie isolation + /healthz bypass + Secure flag
│   │       └── CsrfMiddleware.php    # Constant-time CSRF verification
│   ├── Listeners/AuditLogger.php   # PSR-3 event listener with control-char sanitization
│   └── Security/SessionGuard.php   # GuardInterface with session_regenerate_id(true)
├── migrations/schema.sql
├── tests/                          # Architecture, Security, Runtime, Smoke tests
├── Dockerfile                      # Multi-stage build running as non-root USER tusk
└── docker-compose.yml              # Web + MySQL 8.4 + /healthz healthchecks
```

## Key Patterns Demonstrated

### 1. Request-Scoped Repositories & Session Isolation

In persistent RoadRunner workers, repositories and auth guards must never leak state across requests:

- Repositories (`MySqlPostRepository`, `MySqlOptionRepository`, `MySqlUserRepository`, etc.) and `SessionGuard` use `#[Service(scope: 'request')]`.
- `SessionMiddleware` resets `$_SESSION = []` and `session_id('')` in a `finally` block after every request, skips `/healthz`, and appends `; Secure` when serving over HTTPS or `X-Forwarded-Proto: https`.

### 2. Static Analysis & Architecture Contracts

`tuskpress` enforces PHPStan level 8 (`phpstan.neon`) with zero baseline debt (`phpstan-baseline.neon` is empty) alongside automated architecture contract tests (`DockerContractTest`, `ComposerContractTest`, `StaticAnalysisContractTest`).

### 3. Production Containerization (`Dockerfile` & `docker-compose.yml`)

`Dockerfile` combines:

- `ghcr.io/tusk-framework/tusk-engine:v0.3.5` (`/usr/local/bin/tusk`)
- `ghcr.io/roadrunner-server/roadrunner:2025.1.15` (`/usr/bin/rr`)
- `php:8.3-cli-bookworm` with `mbstring`, `pdo_mysql`, and `sockets`
- Non-root `USER tusk` owning `/app`, `/app/.tusk/runtime`, and `/app/public/wp-content/uploads`
- `CMD ["tusk", "start"]`

Run the full stack and end-to-end Docker Compose smoke test locally:

```sh
cp .env.example .env
docker compose up --build -d
# Or run the automated install + login + admin verification smoke test:
composer test:smoke
```
