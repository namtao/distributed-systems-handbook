[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 36. Interview Checklist & Quick Reference

> **TL;DR:** Một buổi system design tốt đi theo mạch: clarify requirements, estimate scale, define data model, draw high-level design, deep dive bottleneck, discuss failure modes, then state trade-offs. Đừng nhảy thẳng vào Kafka/Kubernetes. Mọi con số trong ví dụ dưới là assumption luyện tập, không phải số liệu thật của công ty nào.

### 7 bước trả lời system design

1. **Clarify:** feature, user, API, NFR, constraint.
2. **Estimate:** QPS, storage, bandwidth, read/write ratio, peak factor.
3. **Data model:** entities, source of truth, access patterns.
4. **High-level design:** components và data flow.
5. **Deep dive:** component rủi ro nhất.
6. **Failure modes:** timeout, retry, consistency, cache stale, failover.
7. **Trade-offs:** chọn gì, được gì, mất gì, khi nào đổi quyết định.

### Clarify questions

- User là ai? Internal hay public?
- Scale hiện tại và mục tiêu?
- Latency/SLO?
- Consistency requirement?
- Data retention?
- Compliance/security?
- Cost constraint?
- Read/write ratio?
- Có legacy integration không?

### Keywords theo cấp độ

| Level | Nên thể hiện được |
|-------|-------------------|
| **Junior/Mid** | HTTP, REST, SQL, index, cache, load balancer |
| **Senior** | replication, sharding, consistency, queue, idempotency, failure mode |
| **Lead** | service boundary, Saga, Outbox, DDD, capacity planning, operational trade-off |
| **Architect** | NFR, ADR, multi-region, data architecture, migration strategy, cost/compliance |

### Pattern quick reference

| Pattern | Giải quyết | Đánh đổi |
|---------|------------|----------|
| **Cache-aside** | Giảm read latency/tải DB | Stale, invalidation |
| **Queue** | Async/backpressure | Eventual consistency, retry |
| **Outbox** | Không mất event sau DB commit | At-least-once, dedupe |
| **Saga** | Workflow nhiều service | Compensation phức tạp |
| **CQRS** | Read/write khác shape | Read model stale |
| **Event Sourcing** | Audit/replay từ event | Schema evolution, replay |
| **Circuit breaker** | Tránh cascade failure | Cần fallback/tuning |
| **Bulkhead** | Cô lập resource | Tăng resource management |
| **BFF** | API riêng theo client | Thêm service |
| **Strangler Fig** | Migrate legacy dần | Routing/data sync phức tạp |

### Anti-pattern trong phỏng vấn

- Thiết kế ngay mà không clarify.
- Dùng một công nghệ cho mọi bài.
- Không estimate nhưng nói cần bao nhiêu server.
- Không nói trade-off.
- Bỏ qua failure modes.
- Không phân biệt source of truth và derived data.
- Không nói monitoring/operability.
- Over-engineer ngay từ đầu.

---

## Ví dụ 1: URL Shortener

Assumption luyện tập:

```
100M short URLs tạo mỗi ngày
10B redirects mỗi ngày
Read:Write ~= 100:1
```

Estimate:

```
Writes ~= 100M / 100K = 1,000 WPS
Reads  ~= 10B / 100K = 100,000 RPS
```

Design:

```
Client -> CDN/LB -> URL Service
                   -> Cache
                   -> DB source of truth
                   -> Analytics event async
```

Key decisions:

- ID: auto-increment/Snowflake/ULID + base62, hoặc random slug với collision check.
- Redirect hot path phải cache.
- Custom alias cần unique constraint.
- Analytics không nên nằm trên critical redirect path.
- 301 giảm load nhưng browser/CDN cache mạnh; 302/307 giữ khả năng tracking tốt hơn tùy requirement.

Failure modes:

- Cache miss storm.
- DB lookup chậm.
- Malicious URL/phishing.
- Expired/deleted link behavior.

---

## Ví dụ 2: Timeline / Feed

Assumption:

```
Read feed rất nhiều
Post ít hơn read
Một số user có follower count cực lớn
```

Approach:

| Cách | Hợp khi | Điểm đau |
|------|---------|----------|
| **Pull on read** | User ít follow, scale nhỏ | Query feed chậm khi follow nhiều |
| **Push on write** | User thường, read-heavy | Celebrity/fanout lớn quá tốn write |
| **Hybrid** | Có skew follower count | Logic merge phức tạp |

Design:

```
Post Service -> Event Log
             -> Fanout Worker -> Timeline Cache

Timeline API -> Timeline Cache
             -> merge special/high-follower accounts if needed
```

Trade-off:

- Feed chấp nhận eventual consistency.
- Read-your-writes cho chính author thường cần.
- Timeline cache là derived data, rebuild được từ posts/follows/events.

---

## Ví dụ 3: Notification System

Assumption:

```
Push, email, SMS
At-least-once delivery
User preference và quiet hours
```

Design:

```
API -> Notification Service -> Queue/Event Log
                              -> Push Worker -> APNs/FCM
                              -> Email Worker
                              -> SMS Worker
```

Key decisions:

- Preference check trước enqueue hoặc trong worker tùy consistency.
- Topic/queue riêng theo channel.
- Provider rate limit riêng.
- Idempotency key/event id để dedupe.
- Retry + DLQ + replay tooling.
- User-level rate limit để tránh spam.

Failure modes:

- Provider down.
- Duplicate send.
- DLQ tăng.
- User preference stale.

---

## Ví dụ 4: Chat System

Assumption:

```
1:1 và group chat
Message không được mất
Presence có thể stale vài giây
```

Design:

```
Client -> WebSocket Server
       -> Message Service
       -> Message Store
       -> Delivery fanout/message bus
       -> Recipient WebSocket Server
```

Key decisions:

- Message store commit trước khi ACK sender nếu không được mất.
- Message id + conversation sequence cho ordering trong conversation.
- Client ACK và resync `after last_seen_id`.
- Presence dùng heartbeat + TTL, không cần durability như message.
- Media đi object storage, message chỉ lưu reference.

Failure modes:

- Recipient offline.
- WS server crash sau khi nhận message.
- Duplicate delivery.
- Group fanout lớn.
- Backpressure khi client chậm.

---

## Ví dụ 5: Payment System

Assumption:

```
Double charge không được xảy ra.
Audit trail bắt buộc.
Payment gateway là external dependency.
```

Design:

```
Client -> Payment API
       -> Payment Service
       -> Transaction DB / ledger
       -> Payment Gateway
       -> Outbox events -> notification/reconciliation/fraud
```

Key decisions:

- Idempotency key cho từng logical payment.
- Unique constraint trên `(merchant_id, idempotency_key)`.
- Transaction state machine: `created -> authorized -> captured -> failed/refunded`.
- Không lưu raw card data nếu dùng provider tokenization.
- Reconciliation với gateway settlement report.
- Outbox cho event sau DB commit.

Failure modes:

- Gateway timeout nhưng charge thành công.
- App crash giữa gateway call và DB update.
- Duplicate webhook từ provider.
- Refund/chargeback flow.

---

## Ví dụ 6: Search Autocomplete

Assumption:

```
Top suggestions theo prefix.
Latency thấp.
Popularity cập nhật theo logs.
```

Design:

```
Client debounce
  -> Autocomplete API
  -> Cache / prefix index
  -> Offline/stream job cập nhật popularity
```

Data structure options:

- Trie in memory.
- Redis sorted set theo prefix.
- Search engine completion suggester.
- Precomputed top-N prefixes.

Trade-off:

- Personalization làm cache khó hơn.
- Prefix hot cần cache/CDN nếu public.
- Update realtime không phải lúc nào cần; batch mỗi vài phút/giờ có thể đủ.

---

### Final checklist khi trả lời

- [ ] Tôi đã nói rõ assumption chưa?
- [ ] Tôi đã tách read/write chưa?
- [ ] Tôi đã nêu source of truth chưa?
- [ ] Tôi đã xử lý consistency/idempotency chưa?
- [ ] Tôi đã nói failure mode chưa?
- [ ] Tôi đã nói monitoring/alert chưa?
- [ ] Tôi đã nêu trade-off và alternative chưa?

---

[← 35. Technical Strategy](./35-technical-strategy.md) | [Appendix →](./appendix.md)
