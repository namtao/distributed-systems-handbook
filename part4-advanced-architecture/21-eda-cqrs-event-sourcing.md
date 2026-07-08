[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 21. Event-Driven Architecture, CQRS & Event Sourcing

> **TL;DR:** Event-Driven Architecture dùng event để tách producer khỏi consumer, nhưng đổi bằng eventual consistency, duplicate message, ordering và observability khó hơn. CQRS tách read model và write model khi hai phía có nhu cầu rất khác nhau. Event Sourcing lưu event như source of truth thay vì chỉ lưu state hiện tại. Ba pattern này hay đi cùng nhau nhưng không bắt buộc; dùng sai sẽ tăng complexity rất nhanh.

Ba khái niệm này thường bị trộn:

- **EDA:** services giao tiếp qua event.
- **CQRS:** tách command/write path khỏi query/read path.
- **Event Sourcing:** lưu lịch sử event làm source of truth.

Bạn có thể dùng EDA mà không dùng Event Sourcing. Bạn cũng có thể dùng CQRS trong một monolith.

### 1. Event-Driven Architecture

EDA gửi event khi chuyện gì đó đã xảy ra.

```
Order Service
  -> OrderPlaced event
      -> Inventory Service
      -> Notification Service
      -> Analytics Consumer
```

Producer không cần biết có bao nhiêu consumer.

**Hợp khi:**

- Nhiều consumer cần phản ứng với cùng sự kiện.
- Producer không cần response ngay.
- Muốn giảm coupling trực tiếp giữa services.
- Cần audit/replay hoặc stream processing.

**Đánh đổi:**

- Eventual consistency.
- Message có thể duplicate.
- Ordering thường chỉ đảm bảo trong một partition/key.
- Debug khó hơn request/response.
- Schema evolution phải được quản lý.
- Consumer lag/DLQ cần monitoring.

### Event design

Event nên là fact trong domain, không phải command trá hình.

Tốt:

```json
{
  "event_id": "evt_123",
  "type": "OrderPlaced",
  "schema_version": 1,
  "occurred_at": "2026-06-11T10:00:00Z",
  "correlation_id": "req_abc",
  "order_id": "ord_123",
  "customer_id": "cus_456"
}
```

Kém hơn:

```json
{"type": "UpdateInventoryNow"}
```

Tên event nên mô tả chuyện đã xảy ra: `OrderPlaced`, `PaymentCaptured`, `ShipmentDispatched`.

Consumer phải idempotent vì at-least-once delivery là thực tế phổ biến.

### Khi không nên dùng EDA

- Logic cần response đồng bộ ngay.
- Transaction cần strong consistency trong một boundary nhỏ.
- Team chưa có observability, retry, DLQ.
- Event schema thay đổi liên tục nhưng chưa có governance.
- Dùng event chỉ để né thiết kế API rõ ràng.

### 2. CQRS

CQRS tách:

- **Command/write model:** validate invariant, ghi dữ liệu.
- **Query/read model:** tối ưu đọc, có thể denormalized.

```
Command:
  POST /orders -> Order aggregate -> Write DB

Query:
  GET /orders/{id} -> Read model/cache/search
```

**Hợp khi:**

- Read và write có shape rất khác nhau.
- Read traffic lớn hơn write nhiều.
- Cần nhiều read model cho UI/report/search.
- Write model cần giữ invariant chặt, read model cần nhanh.

**Đánh đổi:**

- Read model có thể stale.
- Cần sync pipeline từ write sang read.
- Debug "vừa ghi xong chưa thấy" cần UX/API xử lý.
- Tăng số component.

CQRS không nhất thiết cần microservices. Một app đơn cũng có thể tách command handler và query handler.

### Khi không nên dùng CQRS

- CRUD đơn giản.
- Read/write model gần giống nhau.
- Team chưa xử lý được eventual consistency.
- Không có bottleneck đọc/ghi rõ.

### 3. Event Sourcing

Event Sourcing lưu event làm source of truth.

Truyền thống:

```json
{"account_id": "a1", "balance": 1500}
```

Event sourcing:

```text
AccountOpened(initial_balance=0)
MoneyDeposited(amount=2000)
MoneyWithdrawn(amount=500)
```

State hiện tại được tính bằng replay event:

```
0 + 2000 - 500 = 1500
```

**Hợp khi:**

- Audit log là yêu cầu cốt lõi.
- Cần biết "vì sao state thành như vậy".
- Cần rebuild nhiều read model từ lịch sử.
- Domain có event rõ và ổn định.

**Đánh đổi:**

- Event schema evolution khó.
- Replay lâu nếu không snapshot.
- Event đã ghi thường không sửa/xóa tùy tiện.
- Query current state cần projection/read model.
- Team phải hiểu event versioning, replay, idempotency.

### Event Sourcing không phải audit log đơn giản

Audit log ghi lại thay đổi để xem lại. Event sourcing dùng event để tái tạo state. Nếu event thiếu thông tin hoặc semantics không ổn định, replay sẽ sai.

Event trong event sourcing nên mang business meaning:

- `MoneyDeposited`
- `OrderConfirmed`
- `ReservationExpired`

Không nên chỉ là:

- `RowUpdated`
- `StatusChanged`

### Snapshot và projection

Replay từ đầu có thể chậm, nên thường cần snapshot.

```
events 1..1,000,000
snapshot tại event 900,000
rebuild = load snapshot + replay 900,001..1,000,000
```

Projection là read model xây từ event stream:

```
events -> account_balance_view
events -> monthly_statement_view
events -> fraud_features
```

Projection phải idempotent và có thể rebuild.

### So sánh nhanh

| Pattern | Giải quyết | Chi phí chính |
|---------|------------|---------------|
| **EDA** | Decouple producer/consumer | Duplicate, ordering, observability |
| **CQRS** | Tối ưu read/write riêng | Read model stale, sync pipeline |
| **Event Sourcing** | Lưu lịch sử làm source of truth | Schema evolution, replay, snapshot |

### Checklist

- [ ] Event là fact hay command trá hình?
- [ ] Consumer có idempotent không?
- [ ] Có DLQ/retry/lag alert không?
- [ ] Event schema evolution quản lý thế nào?
- [ ] Read model stale bao lâu thì chấp nhận?
- [ ] Projection rebuild được không?
- [ ] Event sourcing có thật sự cần để audit/replay không?
- [ ] Có strategy cho snapshot và event versioning không?

### Kết luận

EDA, CQRS và Event Sourcing rất mạnh khi domain cần chúng. Nhưng nếu dùng để "hiện đại hóa" CRUD đơn giản, chúng thường làm hệ thống khó debug hơn. Bắt đầu từ requirement: decoupling, read scaling, audit/replay hay invariant.

---

[← 20. Monolith → Microservices](./20-monolith-microservices.md) | [22. Distributed Patterns →](./22-distributed-patterns.md)
