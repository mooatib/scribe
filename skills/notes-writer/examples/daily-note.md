### Rumo MCP
- Debugged connection timeout issue between MCP client and Rumo API
  - Root cause: API Gateway timeout was 30s, Rumo response time was 35s under load
  - Fix: increased gateway timeout to 60s, added request-level timeout config
  - Created [[Rumo API Gateway Timeout Fix]] — documents the config change and testing
- Reviewed PR for metadata enrichment pipeline refactor
  - Approved with minor comments on error handling

### Infrastructure
- Rotated SSL certs on staging Kafka cluster
  - Followed [[Kafka SSL Certificate Rotation]] procedure
  - All brokers back online, consumers reconnected within 2 minutes

### Notes created today
- [[Rumo API Gateway Timeout Fix]]
