[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 22. Distributed System Patterns

> **TL;DR:** Khi một business workflow đi qua nhiều service/database, transaction ACID một database không còn đủ. 2PC cho atomic commit nhưng có blocking/coupling lớn và không hợp với nhiều microservice độc lập. Saga chia workflow thành nhiều local transaction và compensation. Outbox đảm bảo business data và event được ghi atomic trong cùng DB transaction. CDC đọc database log để đồng bộ downstream như search/cache/analytics. Các pattern này thường cho at-least-once delivery, nên consumer phải idempotent.

Vấn đề cốt lõi:

```
Order Service tạo đơn
Inventory Service giữ hàng
Payment Service charge tiền
Shipping Service tạo shipment
```

Không có một database transaction duy nhất bao trùm mọi service. Nếu bước 3 fail sau khi bước 1-2 đã commit, hệ thống phải biết tiếp tục, retry hoặc compensate.

### 1. 2PC — Two-Phase Commit

2PC được giải thích kỹ ở [Phần 9](../part2-distributed/09-consistency-consensus.md). Tóm tắt:

```
Phase 1: coordinator hỏi participants có sẵn sàng commit không
Phase 2: nếu tất cả YES, coordinator gửi COMMIT; nếu không, ROLLBACK
```

**Điểm đau trong microservices:**

- Participants có thể giữ lock trong lúc chờ quyết định.
- Coordinator crash có thể làm transaction ở trạng thái in-doubt.
- Coupling mạnh giữa services.
- Khó phù hợp với external API như payment provider.
- Long-running business workflow không hợp với lock dài.

2PC có thể hợp trong môi trường kiểm soát như một database cluster hoặc hệ thống nội bộ có transaction manager rõ, nhưng thường không phải lựa chọn mặc định cho microservices.

### 2. Saga Pattern

Saga chia workflow thành chuỗi local transaction.

```
Create Order
  -> Reserve Inventory
  -> Authorize Payment
  -> Create Shipment
```

Nếu một bước fail, chạy compensation cho các bước đã thành công.

```
Payment failed
  -> Release Inventory
  -> Cancel Order
```

Compensation không phải rollback thật. Nó là nghiệp vụ ngược để đưa hệ thống về trạng thái chấp nhận được.

Ví dụ:

- Charge tiền rồi ship fail -> refund/void payment.
- Giữ hàng rồi payment fail -> release stock.
- Gửi email rồi order cancel -> không thể "ungửi", có thể gửi email correction.

### Orchestration vs Choreography

**Orchestration**

Một orchestrator điều phối các bước.

```
Order Workflow
  -> Inventory.reserve()
  -> Payment.authorize()
  -> Shipping.create()
  -> done
```

Ưu điểm:

- Dễ nhìn workflow.
- Retry/timeout/compensation tập trung.
- Debug trạng thái dễ hơn.

Nhược điểm:

- Orchestrator biết nhiều service.
- Có thể thành coupling point.

**Choreography**

Services phản ứng với event của nhau.

```
OrderCreated -> InventoryReserved -> PaymentAuthorized -> ShipmentCreated
```

Ưu điểm:

- Loose coupling hơn.
- Thêm consumer phụ dễ.

Nhược điểm:

- Flow phân tán, khó trace.
- Dễ tạo event spaghetti.
- Khó biết trạng thái tổng thể nếu thiếu observability.

| | Orchestration | Choreography |
|-|---------------|--------------|
| Visibility | Tốt hơn | Khó hơn |
| Coupling | Orchestrator coupling | Event contract coupling |
| Workflow phức tạp | Dễ kiểm soát hơn | Dễ rối |
| Thêm side effect phụ | Cần sửa orchestrator hoặc subscribe event | Dễ hơn |

### Saga cần state machine

Đừng chỉ bắn event tự do. Workflow nên có state rõ.

```
PENDING
  -> INVENTORY_RESERVED
  -> PAYMENT_AUTHORIZED
  -> SHIPMENT_CREATED
  -> COMPLETED

FAILED_PAYMENT
  -> INVENTORY_RELEASED
  -> CANCELLED
```

State machine giúp retry, compensation và support/debug dễ hơn.

### 3. Outbox Pattern

Dual write là lỗi phổ biến:

```python
db.save(order)
kafka.publish("OrderCreated", order)
```

Nếu app crash sau `db.save` nhưng trước `publish`, order đã tồn tại nhưng event mất.

Outbox giải quyết bằng cách ghi business row và event row trong cùng DB transaction.

```sql
BEGIN;

INSERT INTO orders (id, status)
VALUES ('ord_123', 'created');

INSERT INTO outbox_events (event_id, aggregate_id, type, payload, created_at)
VALUES ('evt_123', 'ord_123', 'OrderCreated', '{...}', now());

COMMIT;
```

Relay process đọc outbox và publish ra broker.

```
Outbox table -> relay -> Kafka/RabbitMQ/SNS/SQS
```

Đảm bảo thực tế thường là at-least-once. Event có thể publish duplicate nếu relay crash sau publish nhưng trước khi mark published. Consumer phải idempotent theo `event_id`.

Outbox cần:

- `event_id`,
- aggregate id/type,
- payload,
- created_at,
- published_at/status,
- retry_count,
- last_error,
- alert khi event kẹt.

### 4. Inbox Pattern

Inbox lưu event đã nhận để consumer xử lý idempotent.

```
Consumer nhận event evt_123
INSERT INTO inbox(event_id) nếu chưa tồn tại
Process business logic
Commit
```

Nếu event đến lại, insert fail hoặc thấy đã processed -> bỏ qua/trả success.

Outbox bảo vệ producer không mất event. Inbox bảo vệ consumer khỏi duplicate side effect.

### 5. CDC — Change Data Capture

CDC đọc database log như WAL/binlog để phát hiện thay đổi đã commit.

```
PostgreSQL/MySQL
  -> WAL/binlog
  -> Debezium/CDC connector
  -> Kafka
  -> Elasticsearch/cache/warehouse
```

Hợp khi:

- Đồng bộ DB sang search index.
- Đưa thay đổi vào analytics.
- Tạo event stream từ legacy database.
- Tránh app dual write.

Đánh đổi:

- Schema change phải quản lý.
- Connector lag cần monitor.
- Consumer vẫn cần idempotent.
- CDC event thường gần với row-level change, có thể không giàu business meaning bằng domain event.

### Chọn pattern

| Tình huống | Gợi ý |
|------------|-------|
| Workflow nhiều bước, cần compensation | Saga |
| Workflow phức tạp cần visibility | Saga orchestration |
| Side effects phụ, nhiều consumer độc lập | Choreography/EDA |
| Ghi DB và publish event không được mất | Outbox |
| Consumer cần dedupe duplicate event | Inbox |
| Sync DB sang search/cache/analytics | CDC |
| Cần atomic commit trong boundary kiểm soát chặt | 2PC có thể cân nhắc |

### Checklist

- [ ] Workflow có những state nào?
- [ ] Bước nào có thể retry?
- [ ] Bước nào cần compensation?
- [ ] Compensation có thật sự đảo ngược được không?
- [ ] Event publish có outbox không?
- [ ] Consumer có idempotent/inbox không?
- [ ] Có DLQ và replay tooling không?
- [ ] Có trace/correlation id qua cả workflow không?
- [ ] CDC lag/event kẹt có alert không?

### Kết luận

Distributed transaction trong microservices hiếm khi có rollback đẹp như một database transaction. Thiết kế thực tế thường là local transaction + event + retry + compensation + idempotency. Saga, Outbox, Inbox và CDC là các mảnh ghép để làm điều đó có kiểm soát.

---

[← 21. EDA, CQRS & Event Sourcing](./21-eda-cqrs-event-sourcing.md) | [23. API Gateway & Service Mesh →](./23-api-gateway-service-mesh.md)
