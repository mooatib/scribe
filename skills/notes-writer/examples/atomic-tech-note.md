---
type: permanent
created: 2026-03-15
tags: [rumo, architecture]
related: [Rumo - API Architecture, Kafka Message Flow]
moc: Rumo
---

# Download-std Service — Request Lifecycle

## Context
The `download-std` service is the entry point for all metadata ingestion in Rumo. Understanding its request lifecycle is essential for debugging ingestion failures and optimizing throughput.

## Key Details
Incoming HTTP requests hit the Pekko HTTP route layer, which validates the payload and extracts the source identifier.

```
Client → Pekko HTTP Route → Validation → Kafka Producer → Topic: metadata-raw
```

The service does **not** persist data directly. It acts as a gateway:
1. Validates the request schema against the source's expected format
2. Enriches the payload with ingestion metadata (timestamp, source ID, request ID)
3. Publishes to the `metadata-raw` Kafka topic
4. Returns `202 Accepted` — processing is async from here

### Error handling
- Schema validation failures return `400` with a structured error body
- Kafka publish failures trigger a retry with exponential backoff (max 3 attempts)
- After 3 failures, the request is logged to the dead-letter topic `metadata-dlq`

### Configuration
| Env var | Purpose | Default |
|---------|---------|---------|
| `KAFKA_BOOTSTRAP_SERVERS` | Kafka cluster endpoint | `localhost:9092` |
| `KAFKA_TOPIC_RAW` | Target topic for validated payloads | `metadata-raw` |
| `MAX_RETRIES` | Publish retry attempts | `3` |

## See Also
- [[Rumo - API Architecture]] — Full platform architecture overview
- [[Kafka Message Flow]] — How messages flow through the pipeline
- [[Metadata Schema Validation]] — Schema rules and error codes
