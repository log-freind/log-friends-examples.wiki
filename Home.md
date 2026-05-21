# Log Friends Examples

`log-friends-examples` is the Spring Boot example app for verifying the first-phase SDK and Console flow.

Language: **English** | [한국어](KO-Home) | [日本語](JA-Home) | [简体中文](ZH-Home) | [Español](ES-Home) | [Português](PT-Home)

```text
log-friends-examples
  -> log-friends-sdk
  -> HTTP JSON POST /ingest
  -> log-friends-console
```

## What It Demonstrates

| eventType | Example |
|---|---|
| `HTTP` | Order, Payment, User REST calls |
| `LOG` | Logback service messages |
| `JDBC` | H2-backed order audit insert |
| `METHOD_TRACE` | Spring `@Service` methods |
| `LOG_EVENT` | camelCase `@LogEvent` business methods |

## Start Here

1. [Run Examples](Run-Examples)
2. [Walkthrough](Walkthrough)
3. [Mock Ingest](Mock-Ingest)
4. [Log Catalog Setup](Log-Catalog-Setup)
