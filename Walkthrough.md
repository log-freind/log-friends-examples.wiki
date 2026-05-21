# Walkthrough

## Order

```bash
curl -X POST http://localhost:8081/orders \
  -H 'Content-Type: application/json' \
  -d '{"productId":"PROD-1","quantity":2,"userId":"USR-1"}'
```

Expected `LOG_EVENT.eventName`: `orderCreated`.

This path also creates a JDBC audit insert.

## Payment

```bash
curl -X POST http://localhost:8081/payments \
  -H 'Content-Type: application/json' \
  -d '{"orderId":"ORD-1001","amount":50000,"method":"CARD"}'
```

Expected `LOG_EVENT.eventName`: `paymentProcessed`.

## User Masking

```bash
curl -X POST http://localhost:8081/users \
  -H 'Content-Type: application/json' \
  -d '{"name":"Jane","email":"jane@example.com"}'
```

`UserService.register()` uses `@LogMasked` for email. SDK transport sends `"__MASKED__"`.
