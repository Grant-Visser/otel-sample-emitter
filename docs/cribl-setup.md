# Cribl setup for otel-sample-emitter

Walkthrough for pointing the sample emitter at a Cribl Stream OpenTelemetry source, routing the three signal types to different outputs, and validating that everything landed. The emitter speaks OTLP/HTTP only — it posts to `/v1/logs`, `/v1/metrics`, and `/v1/traces` on the endpoint you give it — so every step below uses the HTTP listener.

Exact menu names and defaults vary between Cribl versions; treat this as the shape of the setup and verify against your deployment.

## 1. Create the OpenTelemetry source

In the Cribl UI (single-node Stream, or the leader in a distributed deployment):

1. Go to **Data → Sources**, click **Add Source**, choose **OpenTelemetry**.
2. Set the Source ID to `otel:in`.
3. Enable the OTLP/HTTP listener on port `4318`. The source can also accept OTLP/gRPC on `4317` — leave that on if other producers need it, but the emitter will not use it.
4. Listen address `0.0.0.0` unless you are restricting ingress.
5. Save, then **Commit + Deploy** so the change reaches the worker group that will ingest.

## 2. Point the emitter at Cribl

```bash
cd otel-sample-emitter
OTEL_EXPORTER_OTLP_ENDPOINT=http://<cribl-host>:4318 \
EMIT_DURATION_SECONDS=300 \
node src/index.js
```

If Cribl runs in Docker, make sure the telemetry ports are published on the container:

```yaml
services:
  cribl:
    image: cribl/cribl:latest
    ports:
      - "4317:4317"  # OTLP/gRPC (optional, not used by the emitter)
      - "4318:4318"  # OTLP/HTTP — the emitter posts here
      # UI port depends on your deployment mode; publish per your setup
```

Quick acceptance check before a full run:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X POST http://<cribl-host>:4318/v1/logs \
  -H "Content-Type: application/json" \
  -d '{"resourceLogs":[{"resource":{"attributes":[{"key":"service.name","value":{"stringValue":"curl-test"}}]},"scopeLogs":[{"logRecords":[{"timeUnixNano":"0","severityText":"INFO","severityNumber":9,"body":{"stringValue":"hello from curl"}}]}]}]}'
```

Expected: `200`, with events visible on the `otel:in` source.

## 3. Routes: fan out on `__signal`

Cribl tags every OpenTelemetry event with a `__signal` field: `metrics`, `traces`, or `logs`. Build the route table on the `otel:in` source so each signal type goes where it belongs. Route order matters — first match wins:

| Priority | Filter | Output |
| --- | --- | --- |
| 1 | `__signal == 'metrics'` | S3 (your metrics archive) |
| 2 | `__signal == 'traces'` | Splunk HEC |
| 3 | `__signal == 'logs'` | Splunk HEC |
| 4 | (catch-all) | devnull |

The explicit devnull catch-all is deliberate: unmatched events die quietly at the end of this route table instead of falling through to whatever the pipeline's default route does.

## 4. Validate end to end

Run a short emitter window, then:

1. **Live Data** on `otel:in`, filtered to `service.name == 'otel-sample-emitter'`.
2. Confirm on logs: `region`, `tenant`, `environment`, and `service.namespace` attributes are present, and severity text/number are populated.
3. Confirm on metrics: events named `app.events.processed` (counter), `app.request.duration` (histogram), and `app.queue.depth` (gauge), each carrying the four common attributes.
4. Confirm on traces: the 3-span tree (`parent.operation` → `child.db.query`, `child.http.call`) with timings.
5. Use the source **Capture** tab with the same filter for a timestamp-bounded view if Live Data is too noisy.

## 5. Rate planning

Expected totals for a run (formulas from the README):

- Logs: `LOGS_PER_SECOND x (EMIT_DURATION_SECONDS + 1)`
- Spans: `3 x SPANS_PER_SECOND x (EMIT_DURATION_SECONDS + 1)`
- Metric points: `~19 x (EMIT_DURATION_SECONDS x 1000 / METRIC_INTERVAL_MS)`

A 10-minute soak at defaults (600 s window, 5 logs/s, 2 traces/s, 5000 ms metric interval) produces roughly 3,005 logs, 3,606 spans, and 2,280 metric points. Scale `LOGS_PER_SECOND`, `SPANS_PER_SECOND`, and `METRIC_INTERVAL_MS` to size the test for the throughput you want the Cribl pipeline to demonstrate.

## 6. Troubleshooting

- **Port 4318 already bound** — another collector, Cribl worker, or Edge instance owns it. Find the owner with `ss -ltnp | grep 4318` and either move the listener or change the source's port.
- **HTTP 404 / protocol mismatch** — the emitter posts HTTP to `/v1/*`; a gRPC-only listener will not answer those POSTs. Keep the emitter pointed at the HTTP listener (4318 in this walkthrough).
- **Source configured but no traffic** — in a distributed deployment the source must be committed and deployed to the worker group actually receiving the traffic. Edge-node sources are configured separately and do not inherit worker-group sources.
- **Data visible on the source but never at an output** — check the route table. A mis-scoped `__signal` filter (or a devnull route sitting too high in the priority list) silently drops events; Live Data on the source shows arrivals even when routes eat them.
- **Counts look doubled on metrics** — the emitter uses cumulative temporality and re-exports cumulative state during the shutdown flush, so the final totals can appear twice. Count distinct data points, not export batches.
