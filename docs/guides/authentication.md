# Authentication & Persistent Worker Security

Tusk applications run inside **long-lived RoadRunner workers**. Unlike traditional PHP-FPM where every request starts with a fresh process, a RoadRunner worker handles thousands of consecutive requests in the same PHP process. Authentication and authorization must therefore be **stateless per request** and never retain user identity or PHP session globals across requests.

---

## 1. Stateless Request Authentication (`tusk-security`)

Use `Tusk\Security` (`JwtGuard`, `TokenGuard`, `SecurityMiddleware`, `Gate`) with PSR-7 `ServerRequestInterface` attributes:

- `Tusk\Security\Authentication\JwtGuard` implements `StatelessGuardInterface` and authenticates each request via `authenticateRequest(ServerRequestInterface $request)` without mutating shared instance state.
- `Tusk\Security\Middleware\SecurityMiddleware` is `request`-scoped (`#[Service(scope: 'request')]`), resolves the user for the current request, attaches it as the `Tusk\Security\Contract\UserInterface::class` request attribute, and evaluates `#[Authenticated]` and `#[Can]` attributes.

### Configuring `JwtGuard`

`JwtGuard` validates:

- **Secret strength:** `JWT_SECRET` must be at least **32 bytes**. Missing or short secrets fail closed.
- **Algorithm allowlist:** Only explicit algorithms (`HS256`, `HS384`, `HS512`, `RS256`, `RS384`, `RS512`, `EdDSA`) are accepted.
- **Required `exp` claim:** Tokens without an expiration (`exp`) claim are rejected.
- **Optional `iss` and `aud` validation:** Configure `JWT_ISSUER` and `JWT_AUDIENCE` (or pass `expectedIssuer` / `expectedAudience`) to prevent cross-service token confusion.

```php
<?php

declare(strict_types=1);

use Tusk\Security\Authentication\JwtGuard;
use Tusk\Security\Contract\UserProviderInterface;

$guard = new JwtGuard(
    provider: $userProvider,
    algo: 'HS256',
    allowQueryToken: false,
    expectedIssuer: 'https://auth.example.com',
    expectedAudience: 'my-tusk-api',
);
```

### Protecting Controllers with Attributes

```php
<?php

declare(strict_types=1);

namespace App\Controller;

use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Tusk\Security\Attribute\Authenticated;
use Tusk\Security\Attribute\Can;
use Tusk\Security\Contract\UserInterface;
use Tusk\Web\Attribute\Controller;
use Tusk\Web\Attribute\Route;
use Tusk\Web\Http\Response;

#[Controller('/api/orders')]
final class OrderController
{
    #[Route('', methods: ['GET'])]
    #[Authenticated]
    public function index(ServerRequestInterface $request): ResponseInterface
    {
        /** @var UserInterface $user */
        $user = $request->getAttribute(UserInterface::class);

        return Response::json(['user' => $user->getIdentifier()]);
    }

    #[Route('/{id}', methods: ['DELETE'])]
    #[Authenticated]
    #[Can('orders.delete')]
    public function delete(string $id): ResponseInterface
    {
        return Response::json(['deleted' => $id]);
    }
}
```

### Container Scope Safety

Tusk's `Container` and `ContainerCompiler` enforce **captive-dependency checks**: a `singleton` or `worker`-scoped service cannot inject a `request` or `job`-scoped service. Always mark per-request guards, unit-of-work adapters, and request-context services as `#[Service(scope: 'request')]`.

---

## 2. Native PHP Sessions in Persistent Workers

If your application uses cookie-based PHP sessions (`$_SESSION`) instead of stateless bearer tokens:

1. **Never** call bare `session_start()` without cleanup — `$_SESSION` and `session_id()` are process-global in PHP and will bleed between consecutive requests on the same RoadRunner worker.
2. Register `Tusk\Runtime\Session\SessionIsolationMiddleware` in your HTTP middleware pipeline so that every request (including exception paths) commits via `session_write_close()`, clears `$_SESSION = []`, and resets `session_id('')`.
3. Read session cookies from the PSR-7 request (`$request->getCookieParams()`) and emit cookies with `HttpOnly`, `SameSite=Lax` (or `Strict`), and `Secure` (under HTTPS) on the PSR-7 response (`withAddedHeader('Set-Cookie', ...)`), disabling PHP's implicit `use_cookies` (`session_start(['use_cookies' => false, 'use_strict_mode' => true])`).

---

## 3. Input Validation & Web Hardening

- **Never pass raw decoded JSON directly to repositories** (mass assignment / privilege escalation). Bind payloads to typed DTOs with `Tusk\Validation` constraints or explicitly allowlist fields before persistence.
- **Password hashing:** Always hash passwords with `password_hash($plain, PASSWORD_ARGON2ID)` (or `PASSWORD_DEFAULT`) and verify with `password_verify()`.
- **Browser endpoints:** Protect state-changing cookie-authenticated forms with session-bound CSRF tokens (`hash_equals()`), configure strict CORS origin allowlists, and emit security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`).
- **Secrets management:** Store `JWT_SECRET`, database credentials, and API keys in environment variables (`.env` locally, secret manager in production), never hardcoded in source control.
