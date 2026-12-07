# Cloud & Observability (`tusk-cloud`)

`tusk-cloud` provides production observability primitives for Tusk applications running on RoadRunner: health checks, Prometheus metrics, and Engine resilience reporting.

---

## Health Checks

Implement `Tusk\Cloud\Health\HealthCheckInterface` and register checks with `Tusk\Cloud\Health\HealthCheckRegistry`:

```php
<?php

declare(strict_types=1);

namespace App\Health;

use Doctrine\DBAL\Connection;
use Tusk\Cloud\Health\HealthCheckInterface;
use Tusk\Cloud\Health\HealthCheckResult;

final class DatabaseHealthCheck implements HealthCheckInterface
{
    public function __construct(private readonly Connection $connection) {}

    public function name(): string
    {
        return 'database';
    }

    public function check(): HealthCheckResult
    {
        try {
            $this->connection->executeQuery('SELECT 1');
            return HealthCheckResult::healthy();
        } catch (\Throwable $e) {
            return HealthCheckResult::unhealthy($e->getMessage());
        }
    }
}
```

---

## Metrics (`Prometheus`)

`Tusk\Cloud\Metric\Prometheus` exposes counters and gauges formatted in the Prometheus text exposition format, which can be scraped from a metrics endpoint or aggregated alongside Tusk Engine's `/v1/metrics` control plane endpoint.

---

## Engine Resilience Reporting

When `Tusk\Runtime` runs under `tusk-engine`, `EngineResilienceReporter` emits bounded, loopback-only resilience diagnostics (`http://127.0.0.1:<port>`) with bearer-token authentication and strict timeouts so RoadRunner worker health is visible to the Engine control plane without impacting request latency.
