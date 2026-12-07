# Starter App Walkthrough (`tusk-app`)

This guide walks through every piece of the official starter skeleton ([tusk-app](https://github.com/tusk-framework/tusk-app)) so you understand how a Tusk application boots, routes requests, validates input, and runs tests.

## Project Layout

```text
catalog/
├── app/
│   ├── Application/ProductCatalog.php   # In-memory demo service
│   ├── Controller/ProductController.php # Attribute-routed REST controller
│   ├── DTO/
│   │   ├── Product.php                  # Read model
│   │   └── ProductInput.php             # Validated request DTO
│   └── Http/
│       ├── InvalidJsonResponse.php
│       └── RequestBodyParser.php
├── bootstrap/
│   ├── app.php                          # Application builder entrypoint
│   └── providers.php                    # Service container bindings
├── public/index.php                     # Front controller for local/CGI fallback
├── routes/web.php                       # Optional closure/router definitions
├── tests/
│   ├── SkeletonTest.php                 # Unit/API tests
│   └── Integration/PublicFrontControllerTest.php
├── composer.json                        # Requires tusk-framework/framework ^1.0
└── tusk.json                            # Engine runtime configuration
```

## 1. Application Bootstrap (`bootstrap/app.php`)

Every Tusk application boots explicitly through `Application::configure()`:

```php
use Tusk\Config\Env;
use Tusk\Foundation\Application;

$envPath = dirname(__DIR__).'/.env';
if (is_file($envPath)) {
    Env::load($envPath);
}

return Application::configure(dirname(__DIR__))
    ->withRouting(web: 'routes/web.php')
    ->withProviders(['bootstrap/providers.php'])
    ->create();
```

- `Env::load()` loads `.env` variables before services are wired.
- `withRouting()` registers route files and scans attribute controllers under `app/`.
- `withProviders()` executes `bootstrap/providers.php` to register container services.

## 2. Service Registration (`bootstrap/providers.php`)

```php
use App\Application\ProductCatalog;
use Tusk\Core\Container\Container;

return static function (Container $container): void {
    $container->register(ProductCatalog::class, 'singleton');
};
```

!!! warning "Persistent Worker State"
    Because RoadRunner keeps PHP workers alive across requests, `singleton` services persist in worker memory, while `request` services are rebuilt per request. `ProductCatalog` stores products in memory only for demonstration — use Doctrine ORM or a database repository for real shared/persistent data.

## 3. Typed DTO Validation (`app/DTO/ProductInput.php`)

Tusk binds JSON request bodies directly into readonly DTOs and validates attributes automatically before your controller runs:

```php
namespace App\DTO;

use Tusk\Validation\Constraint\Length;
use Tusk\Validation\Constraint\NotBlank;

final readonly class ProductInput
{
    public function __construct(
        #[NotBlank]
        #[Length(max: 120)]
        public string $name,
        #[NotBlank]
        #[Length(max: 40)]
        public string $sku,
    ) {}
}
```

## 4. Attribute Controller (`app/Controller/ProductController.php`)

```php
#[Controller('/api/products')]
final class ProductController
{
    public function __construct(private ProductCatalog $products) {}

    #[Get]
    public function index(): array
    {
        return $this->products->all();
    }

    #[Post]
    public function create(ProductInput $input): ResponseInterface
    {
        return Response::json($this->products->create($input->name, $input->sku), 201);
    }

    #[Get('/{id}')]
    public function show(int $id): ResponseInterface
    {
        $product = $this->products->find($id);

        return $product === null
            ? Response::json(['message' => 'Product not found'], 404)
            : Response::json($product);
    }
}
```

## 5. Engine Configuration (`tusk.json`)

```json
{
    "port": 8080,
    "worker_count": 4
}
```

Run `tusk doctor` to verify PHP extensions, RoadRunner, and bootstrap health, then `tusk start` to launch 4 supervised PHP workers on `http://127.0.0.1:8080`.

## 6. Testing the Endpoints & Running PHPUnit

```sh
# Create a product
curl -i -H 'Content-Type: application/json' \
  -d '{"name":"Notebook","sku":"NOTE-1"}' \
  http://127.0.0.1:8080/api/products

# List products
curl -s http://127.0.0.1:8080/api/products

# Update product 1
curl -i -X PUT -H 'Content-Type: application/json' \
  -d '{"name":"Notebook Pro","sku":"NOTE-1"}' \
  http://127.0.0.1:8080/api/products/1

# Delete product 1
curl -i -X DELETE http://127.0.0.1:8080/api/products/1

# Run the test suite
composer test
```

Next, explore [Usage Patterns & Recipes](usage-patterns.md) or see a full-stack database-backed application in [TuskPress Reference](tuskpress-architecture.md).
