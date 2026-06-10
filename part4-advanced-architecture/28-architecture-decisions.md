[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 28. Architecture Decision Making

> **TL;DR:** ADR (Architecture Decision Record) document hóa mọi quyết định kiến trúc quan trọng — context, lựa chọn, lý do, và hậu quả — để team tương lai hiểu tại sao hệ thống được xây dựng như vậy. Trade-off framework buộc bạn liệt kê options, criteria, evaluation trước khi quyết định. NFR checklist đảm bảo không bỏ sót yêu cầu phi chức năng. Nhận biết và tránh các anti-pattern kiến trúc phổ biến — đặc biệt Distributed Monolith và Premature Optimization.

### ADR (Architecture Decision Record)

Document hóa mọi quyết định kiến trúc quan trọng.

```markdown
# ADR-001: Chọn PostgreSQL làm primary database

## Status: Accepted

## Context
Cần lưu trữ giao dịch tài chính: ACID, JOIN phức tạp, schema ổn định.

## Decision
PostgreSQL thay vì MongoDB.

## Consequences
+ ACID đảm bảo nhất quán giao dịch
+ Schema enforcement tránh data sai format
- Cần thiết kế schema trước, ít flexible
- Khó scale horizontal hơn MongoDB
```

**Khi nào viết ADR:** Quyết định ảnh hưởng nhiều team, hard-to-reverse, dùng công nghệ/pattern mới.

### ADR thêm ví dụ

**ADR-002: Dùng Kafka cho async communication**
```markdown
## Context
OrderService cần notify InventoryService và NotificationService khi có order mới.
Sync HTTP calls tạo temporal coupling — nếu downstream down, order fail.

## Decision
Kafka làm message broker cho tất cả inter-service async communication.

## Consequences
+ Loose coupling — OrderService không biết consumers
+ At-least-once delivery với retention để replay
- Cần maintain Kafka cluster (Confluent Cloud giảm operational burden)
- Consumer phải idempotent
- Thêm complexity cho local development (docker-compose)
```

**ADR-003: Chọn Saga Orchestration thay vì Choreography**
```markdown
## Context
Order flow span 4 services: Inventory, Payment, Shipping, Notification.
Choreography khó trace khi có lỗi ở bước 3/4.

## Decision
Saga Orchestration với Temporal workflow engine.

## Consequences
+ Visibility đầy đủ: biết order đang ở bước nào
+ Centralized compensation logic
- Orchestrator là single point of failure (giảm bằng Temporal's durability)
- Phụ thuộc vào Temporal SDK
```

### Trade-off Framework

```
1. Options:    Có những lựa chọn nào?
2. Criteria:   Đánh giá theo tiêu chí gì? (cost, performance, complexity, skill)
3. Evaluation: Từng option đáp ứng criteria đến đâu?
4. Decision:   Chọn gì và tại sao?
5. Risk:       Rủi ro và cách giảm thiểu?
```

### NFR Checklist (Non-Functional Requirements)

| NFR | Câu hỏi |
|-----|---------|
| **Performance** | Latency P99 cho phép? Peak QPS? |
| **Scalability** | Users hiện tại? Dự kiến 1 năm? 5 năm? |
| **Availability** | SLA? Downtime/năm cho phép? |
| **Durability** | RPO — mất tối đa bao nhiêu data? |
| **Recovery** | RTO — phục hồi trong bao lâu? |
| **Security** | GDPR? PCI-DSS? SOC2? |
| **Cost** | Budget hạ tầng? |
| **Maintainability** | Team size, skill set? |

### Common Architecture Anti-patterns

**1. Distributed Monolith:**
Microservices trên danh nghĩa nhưng thực tế phụ thuộc nhau chặt chẽ:
- Services deploy cùng lúc vì A cần API của B version cụ thể
- Database sharing giữa services
- Sync gRPC calls dây chuyền: A → B → C → D

**2. Service per Table:**
Mỗi bảng DB = 1 service → không có cohesion, JOIN bất khả thi.

**3. Wrong Boundaries:**
Tách service theo technical layer (data-service, logic-service, api-service) thay vì business domain → deployment coupling cao.

**4. Premature Optimization:**
Implement microservices, Kafka, distributed tracing cho startup 5 người, 1,000 users.

---

[← 27. Capacity Planning](./27-capacity-planning.md) | [Trang chủ →](../README.md)
