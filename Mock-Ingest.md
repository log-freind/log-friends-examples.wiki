# Mock Ingest

Use the mock server when Console is not running:

```bash
python3 scripts/mock_ingest_server.py
```

Start the example app against it:

```bash
LOGFRIENDS_WORKER_ID=order-service-local-1 \
LOGFRIENDS_INGEST_URL=http://127.0.0.1:8089/ingest \
./gradlew bootRun --args='--server.port=8081'
```

The mock server prints the batch `workerId`, event types, and JSON body.
