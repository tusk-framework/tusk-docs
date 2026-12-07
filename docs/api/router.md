# Router API (`tusk-web`)

`Tusk\Web\Router\Router` implements `Tusk\Web\Router\RouterInterface` and matches HTTP methods and URI paths to controller actions or callables.

---

## Attribute-Based Routing (Recommended)

Annotate controller classes with `#[Controller]` and methods with `#[Route]`:

```php
<?php

declare(strict_types=1);

namespace App\Controller;

use Psr\Http\Message\ResponseInterface;
use Tusk\Web\Attribute\Controller;
use Tusk\Web\Attribute\Route;
use Tusk\Web\Http\Response;

#[Controller('/api/users')]
final class UserController
{
    #[Route('/{id}', methods: ['GET'])]
    public function show(string $id): ResponseInterface
    {
        return Response::json(['id' => $id]);
    }
}
```

---

## Programmatic Registration

```php
<?php

declare(strict_types=1);

use Tusk\Web\Router\Router;

$router = new Router();
$router->addRoute(['GET'], '/healthz', [HealthController::class, 'check']);

$match = $router->match('GET', '/healthz');
```

All static route segments are escaped with `preg_quote()` before placeholder (`{param}`) expansion, and `RouteCompiler` uses `var_export()` for generated AOT literals.
