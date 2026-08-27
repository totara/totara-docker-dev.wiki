The setup comes with [Grafana OTel-LGTM](https://github.com/grafana/docker-otel-lgtm) support, an all-in-one [OpenTelemetry](https://opentelemetry.io/) backend for development. The `otel-lgtm` container bundles an OpenTelemetry Collector, Loki (logs), Tempo (traces), Prometheus (metrics) and Grafana, so you can view telemetry emitted by your Totara sites.

## Starting the backend

The `otel-lgtm` container does not start by default. To start it run:

```bash
tup otel-lgtm
```

If you want it to start alongside your usual containers, add `otel-lgtm` to `DEFAULT_CONTAINERS` in your `.env` file.

## Sending telemetry

The collector accepts OTLP over HTTP on port 4318:

* From your PHP containers use `http://otel-lgtm:4318`
* From your host machine (e.g. scripts running outside Docker) use `http://localhost:4318`

If your Totara version has a telemetry collector endpoint setting, point it at `http://otel-lgtm:4318`.

The PHP 8.4 and 8.5 containers also pass through the standard `OTEL_*` environment variables, so you can use OpenTelemetry's PHP auto-instrumentation. This is opt-in: uncomment the `OTEL_*` block in your `.env` file (see [.env.dist](https://github.com/totara/totara-docker-dev/blob/master/.env.dist)) and recreate the PHP container.

## Viewing telemetry

Go to __[http://localhost:3000](http://localhost:3000)__ to open the Grafana GUI.

* Logs: Explore > Loki, e.g. query `{service_name="totara"}`
* Traces: Explore > Tempo
* Metrics: Explore > Prometheus

Telemetry data is not persisted. Recreating the container gives you a clean slate.
