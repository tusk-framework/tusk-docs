# Testing Guide

Tusk applications are designed around PSR-7 HTTP messages (`Nyholm\Psr7\ServerRequest`) and `Tusk\Foundation\Application::configure()`, allowing fast in-process PHPUnit tests without booting a full server.

---

## Testing HTTP Endpoints via `Application`

```php
<?php

declare(strict_types=1);

namespace Tests\Feature;

use Nyholm\Psr7\ServerRequest;
use PHPUnit\Framework\TestCase;

final class HealthEndpointTest extends TestCase
{
    public function test_application_handles_request(): void
    {
        $app = require dirname(__DIR__, 2).'/bootstrap/app.php';
        $response = $app->handle(new ServerRequest('GET', '/api/products'));

        $this->assertSame(200, $response->getStatusCode());
    }
}
```

---

## Testing Request DTOs & Security Isolation

- Construct PSR-7 `ServerRequest` instances with `withParsedBody()` or JSON body streams to test typed DTO validation and RFC 9457 `application/problem+json` error responses.
- For persistent-worker safety tests, invoke `$app->handle()` or middleware multiple times sequentially with different `Authorization` headers or session IDs and assert zero cross-request identity or state bleed.

---

## Running Tests

```bash
composer test
```
