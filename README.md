# Distributed Systems Handbook

> Tài liệu học và tra cứu về database internals, distributed systems, system design và architecture decision making. Nội dung ưu tiên trade-off, điều kiện áp dụng và failure modes; tránh chọn công nghệ theo trend.

---

## Giới thiệu

Tài liệu này trả lời câu hỏi:

> "Tôi biết code, nhưng hệ thống lớn hoạt động thế nào, lỗi ở đâu, và nên thiết kế theo trade-off nào?"

Phạm vi:

- **Foundations:** reliability, scalability, maintainability, data model, storage engine, encoding.
- **Distributed systems:** replication, partitioning, transaction, clock/network problems, consensus, batch/stream.
- **System design:** metrics, database selection, cache, queue, API, idempotency, fault tolerance, security, observability.
- **Advanced architecture:** monolith/microservices, EDA, CQRS, DDD, deployment, data architecture, ADR.
- **Interview/reference:** rate limiting, realtime, object storage, network, coordination, strategy, examples.

Đối tượng:

| Level | Mục tiêu đọc |
|-------|--------------|
| Junior/Mid | Hiểu index, transaction, cache, API, reliability cơ bản |
| Senior | Thiết kế hệ thống chịu tải, chọn database, xử lý consistency/failure |
| Lead | Định nghĩa boundary, migration, distributed patterns, operational readiness |
| Architect | Ra quyết định theo NFR, ADR, strategy, cost, compliance và long-term maintainability |

---

## Cách đọc

```
Phần I:   Nền tảng hệ thống dữ liệu
Phần II:  Distributed systems
Phần III: System design thực chiến
Phần IV:  Architecture nâng cao
Phần V:   Topics chuyên sâu & interview/reference
```

Đọc nhanh theo mục tiêu:

| Mục tiêu | Đọc |
|----------|-----|
| Ôn system design senior | Phần III + [36. Interview Checklist](part5-interviews/36-interview-checklist.md) + [Appendix](part5-interviews/appendix.md) |
| Ôn architect/lead | Phần IV + [35. Technical Strategy](part5-interviews/35-technical-strategy.md) + [28. ADR](part4-advanced-architecture/28-architecture-decisions.md) |
| Hiểu database internals | Phần I |
| Hiểu distributed correctness | Phần II, nhất là mục 7-9 |
| Thiết kế microservices | [20](part4-advanced-architecture/20-monolith-microservices.md), [21](part4-advanced-architecture/21-eda-cqrs-event-sourcing.md), [22](part4-advanced-architecture/22-distributed-patterns.md), [26](part4-advanced-architecture/26-ddd.md) |

---

## Mục lục

### Phần I — Nền tảng

| # | Chủ đề | Mô tả |
|---|--------|-------|
| 1 | [Ba mục tiêu của mọi hệ thống](part1-foundations/01-system-goals.md) | Reliability, scalability, maintainability |
| 2 | [Data Models](part1-foundations/02-data-models.md) | SQL, document, graph, schema evolution |
| 3 | [Storage Engines](part1-foundations/03-storage-engines.md) | Hash index, LSM-Tree, B-Tree, OLTP/OLAP |
| 4 | [Encoding & Dataflow](part1-foundations/04-encoding-dataflow.md) | JSON, Protobuf, Avro, compatibility, dataflow |

### Phần II — Distributed Systems

| # | Chủ đề | Mô tả |
|---|--------|-------|
| 5 | [Replication](part2-distributed/05-replication.md) | Single-leader, multi-leader, leaderless, lag, conflict |
| 6 | [Partitioning](part2-distributed/06-partitioning.md) | Shard key, range/hash, secondary index, rebalancing |
| 7 | [Transactions & Isolation](part2-distributed/07-transactions.md) | ACID, isolation levels, lost update, write skew, serializable |
| 8 | [Distributed Problems](part2-distributed/08-distributed-problems.md) | Network, clocks, process pause, fencing token |
| 9 | [Consistency & Consensus](part2-distributed/09-consistency-consensus.md) | Linearizability, CAP, PACELC, Raft, 2PC |
| 10 | [Batch & Stream Processing](part2-distributed/10-batch-stream-processing.md) | Batch, stream, Kafka, CDC, Lambda/Kappa |

### Phần III — System Design

| # | Chủ đề | Mô tả |
|---|--------|-------|
| 11 | [Metrics & Architecture](part3-system-design/11-metrics-architecture.md) | Latency, throughput, SLO, architecture overview |
| 12 | [Consistency Models thực chiến](part3-system-design/12-consistency-models.md) | Chọn consistency theo operation |
| 13 | [Database Selection](part3-system-design/13-database-selection.md) | Storage choice, index, connection pooling |
| 14 | [Scale: LB, Cache, Queue](part3-system-design/14-scaling-lb-cache-queue.md) | Load balancer, cache, queue, stampede |
| 15 | [API Design](part3-system-design/15-api-design.md) | REST, gRPC, GraphQL, webhook, versioning |
| 16 | [Idempotency & Locking](part3-system-design/16-idempotency-locking.md) | Idempotency key, pessimistic/optimistic locking, fencing |
| 17 | [Fault Tolerance & HA](part3-system-design/17-fault-tolerance-ha.md) | Timeout, retry, circuit breaker, bulkhead, failover |
| 18 | [Security & Authorization](part3-system-design/18-security.md) | Authn/authz, JWT, OWASP, API security |
| 19 | [Monitoring & Observability](part3-system-design/19-monitoring-observability.md) | Metrics, logs, traces, SLO, alerting, chaos |

### Phần IV — Advanced Architecture

| # | Chủ đề | Mô tả |
|---|--------|-------|
| 20 | [Monolith → Microservices](part4-advanced-architecture/20-monolith-microservices.md) | Modular monolith, service boundary, migration |
| 21 | [EDA, CQRS & Event Sourcing](part4-advanced-architecture/21-eda-cqrs-event-sourcing.md) | Event design, CQRS, event sourcing trade-offs |
| 22 | [Distributed Patterns](part4-advanced-architecture/22-distributed-patterns.md) | Saga, Outbox, Inbox, CDC |
| 23 | [API Gateway & Service Mesh](part4-advanced-architecture/23-api-gateway-service-mesh.md) | Gateway, BFF, service mesh |
| 24 | [Deployment & Infrastructure](part4-advanced-architecture/24-deployment-infrastructure.md) | Rolling, blue-green, canary, K8s, GitOps, migration |
| 25 | [Data Architecture](part4-advanced-architecture/25-data-architecture.md) | Warehouse, lake, lakehouse, CDC, quality, governance |
| 26 | [Domain-Driven Design](part4-advanced-architecture/26-ddd.md) | Bounded context, aggregate, domain event, repository |
| 27 | [Capacity Planning](part4-advanced-architecture/27-capacity-planning.md) | Back-of-envelope estimate, bottleneck thinking |
| 28 | [Architecture Decision Making](part4-advanced-architecture/28-architecture-decisions.md) | ADR, NFR, decision framework, anti-patterns |

### Phần V — Topics & Interview

| # | Chủ đề | Mô tả |
|---|--------|-------|
| 29 | [Rate Limiting](part5-interviews/29-rate-limiting.md) | Token bucket, sliding window, distributed limiter |
| 30 | [Real-time Communication](part5-interviews/30-realtime-communication.md) | Polling, SSE, WebSocket, delivery semantics |
| 31 | [Distributed Cache & ID Generation](part5-interviews/31-distributed-cache-ids.md) | Redis Cluster, cache consistency, UUID/ULID/Snowflake |
| 32 | [Object Storage & File Handling](part5-interviews/32-object-storage.md) | Presigned URL, multipart upload, processing pipeline |
| 33 | [Network Fundamentals](part5-interviews/33-network-fundamentals.md) | DNS, TCP/UDP, HTTP/2/3, TLS/mTLS |
| 34 | [Consensus & Coordination](part5-interviews/34-consensus-coordination.md) | Raft, etcd/ZooKeeper, distributed lock |
| 35 | [Technical Strategy](part5-interviews/35-technical-strategy.md) | Greenfield/brownfield, make/buy/OSS, tech debt |
| 36 | [Interview Checklist](part5-interviews/36-interview-checklist.md) | 7-step answer flow and example systems |
| A | [Appendix](part5-interviews/appendix.md) | Latency/order-of-magnitude numbers, quick checklist |

---

## Quick Reference

### Chọn storage

| Requirement | Nghiêng về |
|-------------|------------|
| Transaction, constraint, JOIN | Relational DB |
| Document tự chứa, query theo document | Document DB hoặc SQL JSON tùy query |
| Cache/session/rate limit | Redis/Memcached |
| Full-text search/ranking | Search engine |
| Analytics scan nhiều rows | Columnar warehouse/OLAP |
| File/blob/media | Object storage |
| Graph traversal nhiều tầng | Graph DB nếu SQL không còn phù hợp |
| Event replay/nhiều consumer | Event log như Kafka/Pulsar |

### Chọn consistency

| Requirement | Gợi ý |
|-------------|-------|
| Money, inventory, lock, unique constraint | Strong/linearizable/transactional path |
| Feed, likes, views, search index | Eventual consistency |
| Shopping cart | Eventual + merge/dedupe tốt |
| Presence/typing/telemetry | Weak/best-effort thường đủ |
| User đọc lại dữ liệu vừa ghi | Read-your-writes |

### Chọn architecture pattern

| Vấn đề | Pattern |
|--------|---------|
| Workflow nhiều service | Saga |
| DB commit rồi publish event không được mất | Outbox |
| Consumer cần dedupe duplicate event | Inbox |
| DB -> search/cache/analytics | CDC |
| Read/write khác shape/tải | CQRS |
| Audit/replay là source of truth | Event Sourcing |
| Migrate legacy dần | Strangler Fig |
| Tách failure domain | Bulkhead |

### Mental models

1. **Everything fails:** network, disk, process, dependency, human.
2. **Everything is a trade-off:** không có "best", chỉ có "fit".
3. **Source of truth vs derived data:** cache/search/analytics phải rebuild được.
4. **Immutability helps:** append-only log/event giúp audit/replay/debug.
5. **End-to-end correctness:** guarantee ở infra không thay thế correctness ở application.

---

## Nguồn tham khảo

Nguồn nền tảng:

- Martin Kleppmann — [Designing Data-Intensive Applications](https://dataintensive.net/)
- Google — [Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/)
- Diego Ongaro, John Ousterhout — [In Search of an Understandable Consensus Algorithm](https://raft.github.io/raft.pdf)
- DeCandia et al. — [Dynamo: Amazon's Highly Available Key-Value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- Chang et al. — [Bigtable](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)
- Dean & Ghemawat — [MapReduce](https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/)
- OWASP — [OWASP Top 10](https://owasp.org/Top10/)
- Hyrum Wright — [Hyrum's Law](https://www.hyrumslaw.com/)
- Daniel Abadi — [PACELC](https://dbmsmusings.blogspot.com/2010/04/problems-with-cap-and-yahoos-little.html)
