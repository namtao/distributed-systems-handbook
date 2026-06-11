[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 22. Distributed System Patterns

> **TL;DR:** Distributed transactions trong microservices là vấn đề khó — 2PC block khi coordinator fail, Saga chia thành local transactions với compensating actions, Outbox giảm rủi ro mất event bằng cách lưu event cùng transaction với business data, CDC sync dữ liệu giữa các hệ thống qua database log. Trong thực tế, tránh 2PC trong microservices; ưu tiên Saga + Outbox để đạt eventual consistency mà không block dài.

### Distributed Transaction Problem

Trong microservices, một business operation có thể span nhiều services/databases. Làm sao đảm bảo "tất cả thành công hoặc tất cả rollback"?

### 2PC (Two-Phase Commit)

→ Cơ chế 2PC được giải thích đầy đủ tại [Phần 9 — Consistency & Consensus](../part2-distributed/09-consistency-consensus.md).

**Vấn đề cốt lõi trong microservices:** Coordinator crash sau khi tất cả participants vote "Yes" nhưng trước khi gửi lệnh Commit → participants **block vô thời hạn** (giữ locks, không thể serve requests khác). Với microservices chạy qua mạng, coordinator failure là scenario thường xuyên.

→ Đây là lý do **Saga pattern** được ưa dùng hơn 2PC trong microservices.

### Saga Pattern (Thực tế phổ biến hơn)

Chia distributed transaction thành chuỗi local transactions. Mỗi step thành công → trigger step tiếp. Nếu step N thất bại → chạy **compensating transactions** ngược lại.

Compensation không phải rollback thật như database transaction. Nó là một nghiệp vụ ngược để đưa hệ thống về trạng thái chấp nhận được.

```
Đã charge tiền thành công
Shipping thất bại
→ Không thể "un-commit" charge trong DB của payment gateway
→ Phải tạo refund transaction hoặc void authorization
```

**Choreography (không có orchestrator):**
```
OrderService → [OrderCreated] → InventoryService → [StockReserved] → PaymentService
                                                    ↓ nếu lỗi
                                                [StockReleased] ← OrderService ← [PaymentFailed]
```

**Orchestration (có orchestrator):**
```
Orchestrator → InventoryService: "Reserve stock"
             ← "Done"
Orchestrator → PaymentService: "Charge payment"
             ← "Failed"
Orchestrator → InventoryService: "Release stock" (compensate)
```

| | Choreography | Orchestration |
|-|-------------|--------------|
| Coupling | Thấp (services không biết nhau) | Cao (orchestrator biết tất cả) |
| Visibility | Khó trace | Dễ trace |
| Complexity | Phức tạp khi nhiều steps | Đơn giản hơn |

**Pitfall:** Saga cần state machine rõ ràng. Nếu chỉ bắn event tự do mà không biết order đang ở bước nào, debug và retry sẽ rất khó.

### Outbox Pattern

**Vấn đề:** Làm sao đảm bảo vừa lưu DB vừa publish event — không mất event, không duplicate?

```python
# SAI — Dual write
db.save(order)
kafka.publish("order_created", order)  # Nếu crash ở đây?
```

**Giải pháp:**
```sql
-- Trong cùng một DB transaction:
INSERT INTO orders (id, status) VALUES (1, 'pending');
INSERT INTO outbox (event_type, payload) VALUES ('order_created', '{...}');
COMMIT;

-- Background process: đọc outbox → publish Kafka → xóa outbox entry
```

**Đảm bảo thực tế:** Nếu DB transaction commit → event nằm trong outbox. Relay process sẽ cố publish cho đến khi thành công, nên delivery là **at-least-once** nếu relay/broker được vận hành đúng.
Consumer phải **idempotent** vì có thể nhận duplicate.

Outbox table thường cần các field như `event_id`, `aggregate_id`, `created_at`, `published_at`, `retry_count`, `last_error`. Relay process nên retry có backoff và alert khi event kẹt quá lâu.

### Change Data Capture (CDC)

**Vấn đề:** Sync dữ liệu từ PostgreSQL sang Elasticsearch/Redis/Data Warehouse mà không mất tính nhất quán.

**Giải pháp:** Đọc PostgreSQL WAL (log tất cả thay đổi) → publish lên Kafka → consumers cập nhật.

```
PostgreSQL → Debezium (CDC tool) → Kafka → Elasticsearch
                                          → Redis
                                          → BigQuery
```

**Đảm bảo thực tế:** Nếu PostgreSQL commit và CDC connector đọc WAL/binlog đúng, event sẽ được publish at-least-once. Vẫn cần monitor connector lag, handle schema changes, và idempotent consumer.

### Chọn Pattern nào cho Distributed Transaction?

| Tình huống | Pattern |
|-----------|---------|
| 2-3 services, team quen SQL | 2PC (chấp nhận được cho internal) |
| Nhiều services, long-running | Saga Orchestration |
| Services độc lập, loose coupling | Saga Choreography |
| Guarantee at-least-once publish | Outbox Pattern |
| Sync DB → search index/cache | CDC (Debezium) |

**Rule:** Trong microservices, tránh 2PC. Ưu tiên Saga + Outbox.

---

[← 21. EDA, CQRS & Event Sourcing](./21-eda-cqrs-event-sourcing.md) | [23. API Gateway & Service Mesh →](./23-api-gateway-service-mesh.md)
