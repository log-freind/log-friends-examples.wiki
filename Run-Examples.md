# Run Examples

## Required SDK Configuration

```bash
export LOGFRIENDS_WORKER_ID=order-service-local-1
export LOGFRIENDS_INGEST_URL=http://localhost:8082/ingest
```

## Run With Console

```bash
cd /Users/choeseonghyeon/Desktop/log-friends/log-friends-examples
LOGFRIENDS_WORKER_ID=order-service-local-1 \
LOGFRIENDS_INGEST_URL=http://localhost:8082/ingest \
./gradlew bootRun --args='--server.port=8081'
```

## Package A Jar

```bash
./gradlew bootJar
java -Djdk.attach.allowAttachSelf=true \
     -jar build/libs/log-friends-examples-*.jar
```
