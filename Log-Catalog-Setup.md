# Log Catalog Setup

Examples capture runtime data only. They do not auto-register LogSpecs.

To inspect Log Catalog:

1. Register the example Agent in Console with `workerId=order-service-local-1`.
2. Upsert LogSpec snapshots through Console APIs.
3. Trigger `LOG_EVENT` samples from the example app.
4. Open:

```text
http://localhost:8082/log-catalog
```

Use the repo guide in `docs/log-catalog.md` for exact request payloads.
