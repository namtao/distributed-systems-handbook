[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 22. Distributed System Patterns

> **TL;DR:** Distributed transactions trong microservices là vấn đề khó — 2PC block khi coordinator fail, Saga chia thành local transactions với compensating actions, Outbox đảm bảo at-least-once event delivery, CDC sync dữ liệu giữa các hệ thống qua database log. Trong thực tế, tránh 2PC trong microservices; ưu tiên Saga + Outbox để đảm bảo eventual consistency mà không block.

### Distributed Transaction Problem

Trong microservices, một business operation có thể span nhiều services/databases. Làm sao đảm bảo "tất cả thành công hoặc tất cả rollback"?

### 2PC (Two-Phase Commit)

→ Cơ chế 2PC được giải thích đầy đủ tại [Phần 9 — Consistency & Consensus](../part2-distributed/09-consistency-consensus.md).

**Vấn đề cốt lõi trong microservices:** Coordinator crash sau khi tất cả participants vote "Yes" nhưng trước khi gửi lệnh Commit → participants **block vô thời hạn** (giữ locks, không thể serve requests khác). Với microservices chạy qua mạng, coordinator failure là scenario thường xuyên.

→ Đây là lý do **Saga pattern** được ưa dùng hơn 2PC trong microservices.

### Saga Pattern (Thực tế phổ biến hơn)

Chia distributed transaction thành chuỗi local transactions. Mỗi step thành công → trigger step tiếp. Nếu step N thất bại → chạy **compensating transactions** ngược lại.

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

**Đảm bảo:** Nếu DB transaction commit → event trong outbox → event SẼ được publish (at-least-once).
Consumer phải **idempotent** vì có thể nhận duplicate.

### Change Data Capture (CDC)

**Vấn đề:** Sync dữ liệu từ PostgreSQL sang Elasticsearch/Redis/Data Warehouse mà không mất tính nhất quán.

**Giải pháp:** Đọc PostgreSQL WAL (log tất cả thay đổi) → publish lên Kafka → consumers cập nhật.

```
PostgreSQL → Debezium (CDC tool) → Kafka → Elasticsearch
                                          → Redis
                                          → BigQuery
```

**Đảm bảo:** Nếu PostgreSQL commit → CDC event xuất hiện trong Kafka (không mất). At-least-once delivery.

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
