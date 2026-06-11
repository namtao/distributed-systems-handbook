[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 36. Interview Checklist & Quick Reference

> **TL;DR:** 7 bước phỏng vấn Architect: Clarify → Estimate → High-level → Deep dive → Bottlenecks → Trade-offs → Operational. Tránh 6 anti-pattern phổ biến. 5 system design examples: URL Shortener, Twitter Timeline, Notification System, Chat System, Payment System, Search Autocomplete.

### Quy trình phỏng vấn Architect (7 bước)

1. **Clarify** — NFRs, scale, constraints, budget, compliance
2. **Estimate** — Back-of-envelope: QPS, storage, bandwidth
3. **High-level design** — Components và data flow
4. **Deep dive** — 2-3 component quan trọng nhất
5. **Bottlenecks** — Điểm yếu và giải pháp scale
6. **Trade-offs** — Tại sao chọn X, không chọn Y
7. **Operational** — Deployment, monitoring, failure scenarios

### Keywords theo cấp độ

**Junior/Mid:**
- HTTP, REST, SQL vs NoSQL, Index
- Cache, Load Balancer, CDN
- ACID, Transaction

**Senior:**
- CAP theorem, Strong vs Eventual consistency
- Sharding, Replication, Quorum
- Circuit Breaker, Saga, Outbox
- CQRS, Event-Driven

**Lead:**
- Microservices vs Monolith (khi nào tách)
- Service Mesh, API Gateway, BFF
- DDD, Bounded Context
- Multi-region, Active-Active vs Active-Passive

**Architect:**
- Data Architecture (Lambda/Kappa/Lakehouse)
- Greenfield vs Brownfield strategy
- Make vs Buy vs OSS
- ADR, NFR, Trade-off framework
- Tech Radar, Technical Debt management

### Architectural Patterns — Quick Reference

| Pattern | Vấn đề giải quyết | Đánh đổi |
|---------|-----------------|---------|
| **CQRS** | Read/write có yêu cầu khác | Phức tạp, eventual consistency |
| **Event Sourcing** | Audit log, time-travel debug | Khó query, schema evolution |
| **Saga** | Distributed transaction | Compensating logic phức tạp |
| **Outbox** | At-least-once event delivery | Deduplication ở consumer |
| **Circuit Breaker** | Cascade failure | Cần tune threshold |
| **BFF** | Mỗi client cần API khác | Thêm service cần maintain |
| **Strangler Fig** | Migrate legacy dần dần | Phức tạp routing, tồn tại lâu |
| **Bulkhead** | Cô lập failure | Thêm resource allocation |
| **Sidecar** | Cross-cutting concerns | Overhead, vận hành phức tạp |

### Tư duy theo cấp độ

**Senior Engineer:** "Hệ thống này hoạt động thế nào?"
- Hiểu và áp dụng được: LB, Cache, Queue, DB
- Biết trade-off cơ bản, thiết kế được ~10M users system

**Lead Engineer:** "Hệ thống này nên được tổ chức thế nào?"
- Quyết định monolith vs microservices
- Thiết kế distributed patterns (Saga, Outbox, CDC)
- Định nghĩa service boundaries theo domain
- Capacity planning, dẫn dắt technical decisions trong team

**Solution/System Architect:** "Giải pháp nào phù hợp với toàn bộ business?"
- End-to-end solution kể cả NFRs
- Multi-region, disaster recovery, cost optimization
- Tích hợp nhiều hệ thống (legacy, 3rd party, cloud)
- Communicate trade-offs với stakeholders không kỹ thuật
- Document ADRs, xây dựng tech roadmap dài hạn

### Thiết kế hệ thống mẫu — URL Shortener (bit.ly)

**Yêu cầu (clarify trước):**
- 100M URLs/ngày được tạo
- 10 tỉ reads/ngày
- URL sống mãi mãi hay có TTL?
- Custom short URL (premium) hay random?

**Ước tính:**
```
Writes: 100M / 86,400 ≈ 1,200 WPS
Reads:  10B  / 86,400 ≈ 116,000 RPS   → Read:Write = ~100:1

Storage:
  1 URL record ≈ 1KB (long_url 500B + short_url 10B + metadata)
  100M/ngày × 365 × 5 năm × 1KB ≈ 180TB

Bandwidth:
  116,000 RPS × 500B (redirect response) ≈ 60MB/s
```

**Thiết kế:**
```
Client → CDN → Load Balancer → URL Service
                               ↓
                          Redis Cache (hot URLs)
                               ↓ cache miss
                          PostgreSQL (long_url lookup)

Tạo short URL:
  - Base62 encode (a-z, A-Z, 0-9) của ID:  1234567 → "B72k"
  - 6 ký tự Base62 → 62⁶ = 56 tỉ unique URLs (đủ dùng lâu dài)
  - ID auto-increment từ DB hoặc Snowflake

Redirect:
  GET /B72k → Cache hit: 301 Redirect (hoặc 302 nếu muốn analytics)
  Cache miss: lookup DB → cache → redirect
```

**Trade-off 301 vs 302:**
```
301 Permanent: Browser cache → giảm load server, nhưng không track được analytics
302 Found:     Browser không cache → luôn đến server → có analytics
```

### Thiết kế hệ thống mẫu — Twitter Timeline

**Yêu cầu:**
- 300M users, 100M tweets/ngày
- Read timeline: 300,000 RPS
- Latency: timeline load < 200ms

**Hai approach (từ DDIA):**

*Approach 1 — Pull on read:*
```
Đọc timeline → JOIN tweets + follows + users
→ SELECT tweets WHERE sender_id IN (SELECT followee_id WHERE follower_id = me)
  ORDER BY created_at DESC LIMIT 20
→ Quá chậm ở scale 300K RPS → không dùng được
```

*Approach 2 — Push on write (Fan-out):*
```
User post tweet → tìm TẤT CẢ followers → ghi vào Redis timeline cache của mỗi follower

Read timeline → đọc Redis cache của user này
→ O(1) read, không cần JOIN
```

*Approach 3 — Hybrid (thực tế Twitter dùng):*
```
User bình thường (< 1M followers):
  → Fan-out khi post (approach 2)

Celebrity (> 1M followers, Lady Gaga, etc.):
  → Không fan-out (quá tốn)
  → Khi ai đó read timeline: fetch celebrity tweets separately + merge

Reasoning: 99.9% users đọc timeline → celebrity tweets merge là 1 extra query
           nhưng tránh được 30M writes mỗi tweet của celebrity
```

**Component cho Twitter-scale:**
```
[Tweet Service] → writes to [Kafka: tweets stream]
                           ↓
                  [Fan-out Service] → writes to [Redis: timeline caches]
                           ↓
                  [Analytics Service] → trends, suggestions

[Timeline Service] ← reads from [Redis]
                   ← merge celebrity tweets from [Tweet Service]
```

### Common Interview Anti-patterns

**Tránh những lỗi này trong phỏng vấn:**

1. **Nhảy vào thiết kế ngay** mà không clarify requirements → thiết kế sai hướng
2. **Nói chắc chắn** về con số mà không estimate: "Chúng ta cần 100 servers" → không có cơ sở
3. **Chỉ biết một solution**: "Dùng Kafka" cho mọi vấn đề, không giải thích tại sao
4. **Bỏ qua trade-offs**: Mọi quyết định đều có cost — phải nói rõ
5. **Không mention monitoring/failure scenarios**: Interviewer muốn thấy operational thinking
6. **Over-engineer ngay từ đầu**: Bắt đầu đơn giản, sau đó mở rộng khi cần

**Câu hỏi hay hỏi lại interviewer:**
- "Đây là hệ thống mới hay migrate legacy?"
- "Team size? Operational maturity?"
- "Constraint về cost? Latency?"
- "Compliance requirements (GDPR, PCI-DSS)?"
- "Tỉ lệ read:write dự kiến?"

---

### Thiết kế hệ thống mẫu — Notification System

**Yêu cầu (clarify trước):**
- Gửi thông báo qua Push (iOS/Android), Email, SMS
- 10M notifications/ngày; peak 10×
- At-least-once delivery — không được mất notification
- User có thể tắt từng kênh, có DND hours

**Ước tính:**
```
10M notifs/ngày → ~115 notifs/s bình thường, peak ~1,000/s
Fanout trung bình 1.5 kênh → 15M deliveries/ngày
Storage: 1 notif record ~500B → 7.5GB/ngày (nhỏ)
```

**Thiết kế:**
```
API Server → [Notification Service] → [Kafka: notif-jobs]
                                              ↓
                              ┌───────────────┼───────────────┐
                   [Push Worker]      [Email Worker]     [SMS Worker]
                       ↓                    ↓                 ↓
                 APNs / FCM            SendGrid           Twilio
```

**Các thành phần quan trọng:**

1. **User Preference Store (Redis + DB):** Mỗi user lưu: kênh nào được bật, timezone, DND hours. Check trước khi enqueue.
2. **Message Queue (Kafka):** Topic riêng cho mỗi kênh. Nếu SendGrid down → email topic buffer → retry khi recover. Không mất job.
3. **Idempotency Key:** Mỗi notification có UUID. Provider API gọi với key → không bị gửi trùng nếu retry.
4. **Retry Policy:** Exponential backoff (2s, 4s, 8s...), max 3 lần → DLQ nếu vẫn fail → alert on-call.
5. **Rate Limiting per user:** Tránh spam — max N notifications/giờ/channel.

**Trade-off cần thảo luận:**
- At-least-once: commit Kafka offset SAU KHI provider confirm → có thể gửi trùng → consumer phải idempotent
- Fanout lớn (1 event → 10M users): cần fan-out service với Kafka topic partitioned by user_id

---

### Thiết kế hệ thống mẫu — Chat System (WhatsApp scale)

**Yêu cầu:**
- 500M DAU, 100B messages/ngày
- 1:1 chat và group chat (max 500 members)
- Online/offline status, typing indicator
- Message persistence — không mất message kể cả khi offline

**Ước tính:**
```
100B messages/ngày → ~1.16M messages/s (peak ~3.5M/s)
Average message ~100 bytes → 100B messages × 100 bytes = ~10TB/ngày
User connections: 500M DAU × 1 WS connection = 500M connections cần phân tán
```

**Thiết kế:**
```
Client A ──[WS]── [Chat Server 1] ──[Message Bus]── [Chat Server 2] ──[WS]── Client B
                        ↓
               [Message Queue (Kafka)]
                        ↓
               [Message Store (Cassandra)]
```

**Lý do chọn Cassandra cho messages:**
```
Schema: PRIMARY KEY (chat_id, message_id DESC)
→ Đọc 20 messages mới nhất = single partition range scan
→ Write throughput cao cho workload append-heavy, partition key phân bố đều
→ Scale horizontal tự nhiên theo chat_id hash
```

**Các thành phần:**
1. **WebSocket Server:** Số connections/server phụ thuộc tuning; 100K là mốc có thể đạt, không phải mặc định. User A ở server 1 nhắn User B ở server 2 → route qua message bus.
2. **Presence Service:** Client heartbeat mỗi 5s. Redis TTL 30s → nếu không heartbeat → offline. Scale với Redis Cluster.
3. **Message ID:** Snowflake/ULID sortable gần theo thời gian; ordering chuẩn trong từng chat nên dựa vào sequence per conversation hoặc server-assigned order.
4. **Offline users:** Nếu user offline → lưu message vào Cassandra → khi online, client sync missed messages.
5. **Push notification:** Khi user offline hoàn toàn → trigger Notification System ở trên.

**Consistency model:** Eventual consistency chấp nhận được — message trễ 100ms OK. Không cần strong consistency.

---

### Thiết kế hệ thống mẫu — Payment System

**Yêu cầu:**
- Xử lý payment (card, ewallet); tích hợp payment gateway
- 1M transactions/ngày, peak 10×
- **Double-charge KHÔNG được xảy ra** — đây là yêu cầu cứng
- Audit trail đầy đủ, PCI-DSS compliance

**Ước tính:**
```
1M transactions/ngày → ~11.5 TPS bình thường, peak ~115 TPS
Storage: 1 transaction ~2KB → 2GB/ngày data + audit log (~10GB/ngày)
Throughput nhỏ nhưng latency và correctness quan trọng hơn scale
```

**Thiết kế:**
```
Client → [Payment API] → [Payment Service] → [Gateway (Stripe/VNPay)]
                               ↓
                    [Transaction DB (PostgreSQL)]  ← Source of truth
                               ↓
                    [Kafka: payment-events] → [Reconciliation Service]
                                            → [Fraud Detection]
                                            → [Notification Service]
```

**Vấn đề #1 — Double charge (phải giải quyết trước):**
```
Timeline:
  Client gửi payment request
  Gateway xử lý thành công
  Network timeout → client không nhận được response
  Client RETRY → charge 2 lần???

Giải pháp: Idempotency Key
  Client tạo idempotency key cho mỗi logical payment operation và dùng lại key đó khi retry
  Server:
    INSERT INTO transactions(idempotency_key, status, amount, ...)
    ON CONFLICT (idempotency_key) DO NOTHING
    RETURNING *;

  Nếu INSERT không trả row vì key đã tồn tại → SELECT transaction cũ và trả lại, không charge lại
  Lưu key 24-48h (đủ để cover mọi retry scenario)
```

**Consistency model: Linearizable — bắt buộc**
```
❌ Eventual consistency: có thể thấy balance cũ → oversell hoặc negative balance
✅ PostgreSQL với SELECT FOR UPDATE + SERIALIZABLE isolation cho critical paths

Payment flow:
  BEGIN TRANSACTION;
    SELECT balance FROM accounts WHERE id = :user FOR UPDATE;
    -- Kiểm tra đủ tiền
    UPDATE accounts SET balance = balance - :amount WHERE id = :user;
    INSERT INTO transactions (...) VALUES (...);
  COMMIT;
```

**PCI-DSS compliance:**
- Không lưu raw card number → tokenize qua payment provider (Stripe/VNPay giữ card data)
- Audit log immutable (append-only table, không có UPDATE/DELETE)
- Network isolation: payment service trong separate VPC/DMZ
- Mã hóa data at rest (AES-256) và in transit (TLS 1.3)

**Reconciliation:**
```
Mỗi ngày (hoặc realtime):
  Compare: DB transactions ↔ Settlement report từ gateway
  Discrepancy types:
    - Charge thành công ở gateway, không có trong DB → investigate (mất data?)
    - Có trong DB là "success", gateway báo "failed" → refund hoặc confirm lại
  → Alert ops team; manual resolution cho critical discrepancies
```

---

### Thiết kế hệ thống mẫu — Search Autocomplete

**Yêu cầu:**
- 10M DAU, search bar
- Trả về top 5 suggestions trong < 100ms
- Suggestions dựa trên popularity (trending searches)

**Ước tính:**
```
Query rate: 10M × 5 searches/day / 86,400 ≈ 580 QPS
Mỗi search = 5 keystrokes average = 2,900 requests/s tổng
Response: top 5 suggestions × ~20 chars = ~100B → trivial bandwidth
```

**Thiết kế:**
```
User gõ "app" → [Browser]
                   ↓ debounce 100ms
               [CDN / API Gateway]
                   ↓ cache hit 90%+ (popular prefixes)
               [Trie Service]
                   ↓
               [Redis sorted set: "app:*" → {term: score}]
```

**Data Structure — Trie + Redis Sorted Set:**
```
Redis sorted set per prefix:
ZADD "prefix:app" 9850 "apple"
ZADD "prefix:app" 8720 "application"
ZADD "prefix:app" 7400 "app store"

ZREVRANGE "prefix:app" 0 4 → top 5 by score

Update scores: Mỗi search term được searched → ZINCRBY
Aggregation job (mỗi giờ): recalculate scores từ search logs
```

**Scale challenges:**
- Trie in memory: English dictionary ~50K words × prefix depth → cần sharding by prefix first letter
- Update frequency: Realtime update → Redis sorted set (fast). Rebuild full Trie → batch job hàng giờ
- Personalization: Blend global popularity với user's own search history

---

[← 35. Technical Strategy](./35-technical-strategy.md) | [Trang chủ](../README.md) | [Appendix →](./appendix.md)
