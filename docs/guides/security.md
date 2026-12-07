# Security Primitives

`tusk-framework` `v1.1.0+` ships built-in cryptographic helpers and PSR-15 security middlewares under `Tusk\Security`.

## Password Hashing

`Tusk\Security\Crypto\PasswordHasher` wraps PHP's `password_hash` / `password_verify` with Argon2id by default (falling back to `PASSWORD_DEFAULT` when Argon2id is unavailable) and rejects empty passwords.

```php
use Tusk\Security\Crypto\PasswordHasher;

$hasher = new PasswordHasher();

$hash = $hasher->hash($plainPassword);
if ($hasher->verify($plainPassword, $hash)) {
    if ($hasher->needsRehash($hash)) {
        $hash = $hasher->hash($plainPassword);
    }
}
```

## Token Hashing

`Tusk\Security\Crypto\TokenHasher` hashes API or session tokens using SHA-256 and verifies digests in constant time (`hash_equals`).

```php
use Tusk\Security\Crypto\TokenHasher;

$hasher = new TokenHasher();
$digest = $hasher->hash($rawToken);

$isValid = $hasher->verify($rawToken, $digest);
```

## HTTP Security Middlewares

### `CorsMiddleware`

`Tusk\Security\Middleware\CorsMiddleware` handles preflight `OPTIONS` requests and sets `Access-Control-*` headers for explicit allowed origins. Wildcard `*` cannot be combined with `allowCredentials: true`.

```php
use Tusk\Security\Middleware\CorsMiddleware;

$cors = new CorsMiddleware(
    allowedOrigins: ['https://app.example.com'],
    allowCredentials: true,
);
```

### `CsrfMiddleware`

`Tusk\Security\Middleware\CsrfMiddleware` validates CSRF tokens on state-changing requests (`POST`, `PUT`, `PATCH`, `DELETE`) via the `X-CSRF-Token` header or `_csrf_token` body field against a per-session secret.

```php
use Tusk\Security\Middleware\CsrfMiddleware;

$csrf = new CsrfMiddleware();
$token = $csrf->generateToken($sessionSecret);
```

### `SecurityHeadersMiddleware`

`Tusk\Security\Middleware\SecurityHeadersMiddleware` applies standard defensive response headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, optional `Content-Security-Policy`, and `Strict-Transport-Security`).

```php
use Tusk\Security\Middleware\SecurityHeadersMiddleware;

$headers = new SecurityHeadersMiddleware();
```
