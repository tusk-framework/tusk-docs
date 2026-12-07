# Tusk Framework

Tusk is a domain-first PHP application framework for building HTTP APIs and web services with an explicit bootstrap and long-lived PHP workers supervised by the Tusk Engine and RoadRunner.

```text
Client -> RoadRunner (HTTP + PHP workers) -> Tusk Framework Application
                    ^
          supervised by Tusk Engine (Go Control Plane)
```

## Ecosystem Overview

| Component | Version | Role | Repository |
|---|---|---|---|
| **Tusk Framework** | `v1.2.0` | DI container, routing, HTTP kernel, validation, security, Doctrine ORM, Cloud SDK | [tusk-framework](https://github.com/tusk-framework/tusk-framework) |
| **Tusk Engine** | `v0.3.5` | Go CLI & control plane (`tusk doctor`, `tusk start`, RoadRunner config, `/v1/*` probes) | [tusk-engine](https://github.com/tusk-framework/tusk-engine) |
| **Tusk App** | `v0.1.0` | Starter application skeleton with typed CRUD API and tests | [tusk-app](https://github.com/tusk-framework/tusk-app) |
| **TuskPress** | `v0.1.0` | Full-stack CMS reference app (Doctrine ORM, sessions, CSRF, Docker Compose) | [tuskpress](https://github.com/tusk-framework/tuskpress) |

## Guided Learning Path

Follow this path from zero to production:

| Step | Topic | What you will learn |
|---|---|---|
| **1. Setup** | [Installation](getting-started/installation.md) & [Quick Start](getting-started/quickstart.md) | Install PHP 8.2+, Composer, Tusk Engine, and RoadRunner; create your project |
| **2. First App** | [tusk-app Walkthrough](examples/tusk-app-walkthrough.md) | Understand `bootstrap/app.php`, attributes routing, typed DTOs, and worker lifecycle |
| **3. Core Concepts** | [Architecture Overview](architecture/overview.md) & [DI Container](architecture/core.md) | Master `singleton` vs `request` scope in persistent RoadRunner workers |
| **4. Usage Patterns** | [Usage Patterns & Recipes](examples/usage-patterns.md) | Build REST APIs, harden HTTP security, manage secrets, and query Engine probes |
| **5. Real-World App** | [TuskPress Reference](examples/tuskpress-architecture.md) | See Doctrine ORM, sessions, audit logging, and non-root Docker Compose in action |
| **6. Production** | [Deployment](guides/deployment.md) & [Engine SDK](guides/engine-sdk-and-components.md) | Run migrations safely, monitor `/v1/healthz` & `/v1/readyz`, and deploy containers |

## 60-Second Quick Start

```sh
composer create-project tusk-framework/app catalog
cd catalog
tusk doctor
tusk start
```

Test the running API in another terminal:

```sh
curl -i \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{"name":"Notebook","sku":"NOTE-1"}' \
  http://127.0.0.1:8080/api/products
```

Continue to [Your First App](getting-started/first-app.md) or jump straight into the [tusk-app Walkthrough](examples/tusk-app-walkthrough.md).

## Community & License

- [GitHub Organization](https://github.com/tusk-framework)
- [Framework Issues](https://github.com/tusk-framework/tusk-framework/issues)
- [Discussions](https://github.com/tusk-framework/tusk-framework/discussions)

MIT License — see the [Framework repository](https://github.com/tusk-framework/tusk-framework/blob/main/LICENSE).
