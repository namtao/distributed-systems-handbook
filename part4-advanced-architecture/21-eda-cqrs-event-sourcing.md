[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 21. Event-Driven Architecture, CQRS & Event Sourcing

> **TL;DR:** EDA giúp services giao tiếp qua events thay vì gọi trực tiếp — loose coupling nhưng khó debug. CQRS tách luồng đọc/ghi để tối ưu riêng từng chiều — hữu ích khi read/write có yêu cầu rất khác nhau. Event Sourcing lưu toàn bộ lịch sử events thay vì state hiện tại — audit log miễn phí nhưng schema evolution phức tạp. Ba patterns này thường dùng cùng nhau nhưng cũng có thể dùng độc lập.

### Event-Driven Architecture (EDA)

Services giao tiếp bằng **events** thay vì gọi trực tiếp.
```
OrderService ──[OrderPlaced]──→ Message Broker
                                    ├──→ InventoryService (giảm tồn kho)
                                    ├──→ NotificationService (gửi email)
                                    └──→ AnalyticsService (ghi thống kê)
```

**Ưu điểm:** Loose coupling, dễ thêm consumer mới, resilient.
**Thách thức:** Khó debug, eventual consistency, khó đảm bảo ordering.

### Khi nào KHÔNG dùng EDA

- Team nhỏ, chưa có infrastructure cho message broker
- Business logic cần strong consistency ngay lập tức
- Debugging khó khi không có distributed tracing tốt

### CQRS (Command Query Responsibility Segregation)

Tách hoàn toàn luồng **ghi** (Command) và **đọc** (Query).
```
Client ─── Command (ghi) → Command Handler → Write DB (SQL, normalized)
        └── Query  (đọc) → Query Handler  → Read DB  (NoSQL/cache, denormalized)
                                                    ↑ sync bằng events
```

**Tại sao hữu ích:**
- Read và write có yêu cầu khác nhau: đọc cần nhanh + flexible, ghi cần ACID
- Scale read và write độc lập
- Read model tối ưu riêng (denormalized, pre-aggregated)

**Cost:** Phức tạp hơn, eventual consistency giữa models.

### Khi nào KHÔNG dùng CQRS

- Hệ thống CRUD đơn giản — CQRS thêm 2x complexity
- Team nhỏ chưa quen eventual consistency
- Read/write requirements giống nhau, không cần tách

### Event Sourcing

Thay vì lưu **state**, lưu **tất cả events** tạo ra state đó.

```
Truyền thống:  accounts: { id: 1, balance: 1500 }

Event Sourcing: events: [
  AccountOpened   { accountId: 1, initialBalance: 0   }
  MoneyDeposited  { accountId: 1, amount: 2000         }
  MoneyWithdrawn  { accountId: 1, amount: 500          }
]
Balance = replay: 0 + 2000 - 500 = 1500
```

**Ưu điểm:**
- Audit log miễn phí — biết toàn bộ lịch sử
- Time travel — tái tạo state tại bất kỳ thời điểm nào
- Multiple read models từ cùng event stream

**Nhược điểm:** Đọc chậm hơn (replay events), schema evolution khó.

### Khi nào KHÔNG dùng Event Sourcing

- Domain đơn giản, không cần audit log
- Team chưa quen với rebuild-from-events pattern
- Schema evolution phức tạp nếu events thay đổi

---

[← 20. Monolith → Microservices](./20-monolith-microservices.md) | [22. Distributed Patterns →](./22-distributed-patterns.md)
