# Usage Patterns & Recipes

Practical recipes showing the main ways to build applications with `tusk-framework` `v1.2.0` and `tusk-engine` `v0.3.5`.

## 1. Typed JSON REST API

Use `#[Controller]`, HTTP verb attributes (`#[Get]`, `#[Post]`, `#[Put]`, `#[Delete]`), and readonly DTOs with validation constraints:

```php
use Psr\Http\Message\ResponseInterface;
use Tusk\Validation\Constraint\NotBlank;
use Tusk\Web\Attribute\Controller;
use Tusk\Web\Attribute\Post;
use Tusk\Web\Http\Response;

final readonly class CreateUserInput
{
    public function __construct(
        #[NotBlank] public string $email,
    ) {}
}

#[Controller('/api/users')]
final class UserController
{
    #[Post]
    public function store(CreateUserInput $input): ResponseInterface
    {
        return Response::json(['email' => $input->email], 201);
    }
}
```

## 2. Hardened Web Middleware Stack

Combine `SecurityHeadersMiddleware`, `CorsMiddleware`, `CsrfMiddleware`, and `PasswordHasher` from `tusk-security`:

```php
use Tusk\Security\Crypto\PasswordHasher;
use Tusk\Security\Middleware\CorsMiddleware;
use Tusk\Security\Middleware\CsrfMiddleware;
use Tusk\Security\Middleware\SecurityHeadersMiddleware;

$securityHeaders = new SecurityHeadersMiddleware();
$cors = new CorsMiddleware(allowedOrigins: ['https://app.example.com'], allowCredentials: true);
$csrf = new CsrfMiddleware();

$hasher = new PasswordHasher();
$passwordHash = $hasher->hash($plainPassword);
```

See [Security Primitives](../guides/security.md) for all configuration options.

## 3. Secrets & Provider-Neutral Components

Avoid reading raw `$_ENV` keys directly inside domain services. Use `SecretStoreInterface` and `ComponentProviderRegistry` with `productionMode: true` so production deployments never fall back silently to in-memory stores:

```php
use Tusk\Cloud\Components\ComponentProviderRegistry;
use Tusk\Cloud\Components\EnvironmentSecretStore;

$components = new ComponentProviderRegistry(productionMode: true);
$components->registerSecretStore(new EnvironmentSecretStore('APP_'));

// Reads APP_JWT_SECRET or APP_JWT_SECRET_FILE (Docker/Kubernetes secret)
$jwtSecret = $components->secrets()->get('JWT_SECRET')->reveal();
```

In tests, swap `EnvironmentSecretStore` for `InMemorySecretStore`, `InMemoryKeyValueStore`, and `InMemoryLock` with `productionMode: false`.

## 4. Monitoring the Engine Control Plane (`v1`)

Query the local Tusk Engine control server (`health`, `ready`, `metadata`, `metrics`) from PHP health probes or admin dashboards using `HttpEngineControlClient`:

```php
use GuzzleHttp\Client;
use Tusk\Cloud\Engine\EngineControlClientConfig;
use Tusk\Cloud\Engine\HttpEngineControlClient;

$engine = new HttpEngineControlClient(
    new Client(),
    new EngineControlClientConfig(
        baseUrl: 'http://127.0.0.1:9091',
        bearerToken: $components->secrets()->get('CONTROL_TOKEN')->reveal(),
    ),
);

if (! $engine->ready()->isReady()) {
    // Surface readiness reason (e.g. "no_workers", "worker_crashed")
}
```

See [Engine SDK & Components](../guides/engine-sdk-and-components.md) for error handling and version checks.

## 5. Database Persistence & Migrations

- Mark Doctrine-backed repositories and request-specific services with `#[Service(scope: 'request')]`.
- Apply versioned migrations with `tusk migrate` and inspect status with `tusk migrate:status`.
- Never run `tusk schema:sync --force` in production.

## 6. Choosing the Right Starting Point

| Goal | Recommended Starting Point |
|---|---|
| New microservice or JSON API | `composer create-project tusk-framework/app` + [tusk-app Walkthrough](tusk-app-walkthrough.md) |
| Full-stack web app with Doctrine, admin UI & Docker | [TuskPress Reference](tuskpress-architecture.md) |
| Custom Engine control integration or cloud components | [Engine SDK & Components](../guides/engine-sdk-and-components.md) |
