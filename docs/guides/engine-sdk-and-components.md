# Engine SDK & Components

`tusk-framework` `v1.2.0+` provides a narrow PSR-7/PSR-18 client for the Engine Control API `v1` and provider-neutral cloud component contracts under `Tusk\Contracts\Cloud` and `Tusk\Cloud`.

## Engine Control API `v1` Client

`Tusk\Cloud\Engine\HttpEngineControlClient` implements `Tusk\Contracts\Cloud\Engine\EngineControlClientInterface` for the stable Engine control endpoints:

- `GET /v1/healthz` -> `EngineHealthStatus`
- `GET /v1/readyz` -> `EngineReadinessStatus`
- `GET /v1/metadata` -> `EngineMetadata`
- `GET /v1/metrics` -> Prometheus exposition text (`string`)

```php
use GuzzleHttp\Client;
use Tusk\Cloud\Engine\EngineControlClientConfig;
use Tusk\Cloud\Engine\HttpEngineControlClient;

$client = new HttpEngineControlClient(
    new Client(),
    new EngineControlClientConfig(
        baseUrl: 'http://127.0.0.1:9091',
        bearerToken: getenv('TUSK_CONTROL_TOKEN') ?: null,
        maxRetries: 1,
    ),
);

$health = $client->health();
$ready = $client->ready();
```

Key guarantees:

- **Strict API version checks**: mismatched config or response versions throw `IncompatibleEngineApiException`.
- **Token redaction**: configured bearer tokens are replaced with `[REDACTED]` in client error messages.
- **Unsupported operations**: `404`/`501` responses and unsupported operation checks throw `UnsupportedEngineOperationException`.
- **Safe `503` handling**: `/v1/healthz` and `/v1/readyz` decode structured `503` status payloads directly instead of masking readiness reasons.

## Provider-Neutral Components

### Secrets (`SecretStoreInterface`)

`Tusk\Contracts\Cloud\Components\SecretStoreInterface` returns `SecretValue` instances whose `__toString()`, `__debugInfo()`, and `jsonSerialize()` always return `'[REDACTED]'`. Call `$secret->reveal()` only at the point of use.

Two implementations ship in `tusk-cloud`:

- `EnvironmentSecretStore`: reads `<PREFIX><NAME>` or `<PREFIX><NAME>_FILE` (for Docker/Kubernetes mounted secrets).
- `InMemorySecretStore`: intended for local development and tests.

### Registry & Production Guardrails

`Tusk\Cloud\Components\ComponentProviderRegistry` manages `SecretStoreInterface`, `KeyValueStoreInterface`, and `LockInterface` providers. When `productionMode: true` is enabled, registering in-memory providers (`InMemorySecretStore`, `InMemoryKeyValueStore`, `InMemoryLock`) or requesting an unconfigured capability throws `ComponentUnavailableException` instead of silently falling back to in-memory state.

```php
use Tusk\Cloud\Components\ComponentProviderRegistry;
use Tusk\Cloud\Components\EnvironmentSecretStore;

$registry = new ComponentProviderRegistry(productionMode: true);
$registry->registerSecretStore(new EnvironmentSecretStore('APP_'));

$dbPassword = $registry->secrets()->get('DB_PASSWORD')->reveal();
```
