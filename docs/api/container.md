# Container API (`tusk-core`)

`Tusk\Core\Container\Container` implements `Tusk\Contracts\Container\ContainerInterface` with PSR-11-style resolution, lifecycle scopes, and captive-dependency protection for persistent RoadRunner workers.

---

## Registering & Resolving Services

```php
<?php

declare(strict_types=1);

use Tusk\Core\Container\Container;

$container = new Container();

// Register a class (uses #[Service(scope: ...)] attribute or optional default scope)
$container->register(UserRepository::class, 'request');

// Bind a pre-built instance
$container->instance(Config::class, $config);

// Check and resolve
if ($container->has(UserRepository::class)) {
    $repo = $container->get(UserRepository::class);
}
```

---

## Scopes & Lifecycle Reset

Supported service scopes via `#[Service(scope: '...')]`:

- `singleton` — shared for the lifetime of the application/worker
- `worker` — reset explicitly via `$container->resetScope('worker')`
- `request` — reset at the end of every HTTP request (`$container->resetScope('request')`)
- `job` — reset at the end of every background job (`$container->resetScope('job')`)
- `prototype` — fresh instance on every `get()`

---

## Captive-Dependency Protection

Both `Container` and `ContainerCompiler` reject captive dependencies at runtime and compile time: a `singleton` or `worker`-scoped service cannot inject a `request` or `job`-scoped service.
