[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 20. Kiến trúc ứng dụng: Monolith → Microservices

> **TL;DR:** Bắt đầu với monolith, chỉ tách microservices khi có lý do cụ thể (team lớn dẫm chân nhau, cần scale từng phần độc lập, SLA khác nhau giữa các phần). Microservices giải quyết vấn đề tổ chức và scale nhưng đánh đổi bằng distributed systems complexity. Dùng Strangler Fig để migrate dần, không rewrite toàn bộ.

### Tiến trình tự nhiên

```
Monolith → Modular Monolith → SOA → Microservices → Serverless
(1 app)    (tách module rõ)  (services lớn)  (services nhỏ)  (functions)
```

| Kiến trúc | Phù hợp khi |
|-----------|------------|
| **Monolith** | Startup, team nhỏ, MVP |
| **Modular Monolith** | Muốn tổ chức code tốt, chưa cần microservices |
| **Microservices** | Team lớn, cần scale từng phần độc lập |
| **Serverless** | Event-driven, tải không đều, không muốn quản lý server |

### Khi nào nên tách Microservices?

**Dấu hiệu nên tách:**
- Deploy 1 tính năng nhỏ phải deploy toàn bộ app → rủi ro cao
- Team lớn "dẫm chân nhau" trong cùng codebase
- Một phần cần scale riêng (ảnh xử lý cần nhiều CPU hơn phần còn lại)
- Các phần cần SLA khác nhau (payment cần 99.99%, recommendation 99%)

**Đừng tách sớm khi:**
- Team nhỏ (< 10 người)
- Domain chưa được hiểu rõ (ranh giới service sai rất khó sửa)
- Chưa có operational maturity (logging, tracing, CI/CD)

> **Martin Fowler:** "Don't start with microservices. Start with a monolith, then break it apart when you have proven the need."

### Trade-offs của Microservices

| Lợi ích | Chi phí |
|---------|---------|
| Scale độc lập từng service | Distributed systems complexity |
| Deploy độc lập | Network latency giữa services |
| Tự do chọn tech stack | Data consistency khó khăn hơn |
| Fault isolation tốt hơn | Operational overhead (logging, tracing, K8s) |

### Decomposition Strategies

**By Business Capability:**
```
OrderService | PaymentService | InventoryService | NotificationService
```

**Strangler Fig Pattern:** Không rewrite từ đầu — bọc monolith, dần dần thay thế từng phần.
```
Request → [API Gateway] → [New Service] (phần đã migrate)
                        → [Legacy Monolith] (phần chưa migrate)
```

### Inter-service Communication

**Synchronous (REST/gRPC):**
```
OrderService → PaymentService (HTTP call)
             ← response (thành công/lỗi)
```
- Đơn giản, dễ debug
- **Vấn đề:** Nếu PaymentService down → OrderService cũng fail (temporal coupling)
- **Giải pháp:** Circuit Breaker + timeout + retry

**Asynchronous (Message Queue/Events):**
```
OrderService → [Kafka: order_created] → PaymentService (process sau)
```
- Loose coupling: OrderService không cần PaymentService online
- **Vấn đề:** Khó trace, eventual consistency

**Khi nào dùng sync vs async:**
| Sync | Async |
|------|-------|
| Cần response ngay (validation, checkout) | Background jobs (email, analytics) |
| Đơn giản, ít services | Nhiều consumers, decoupled |
| Latency requirement thấp | Cao availability, chịu được delay |

### Service Discovery

**Vấn đề:** Trong Kubernetes, pods thay đổi IP liên tục — làm sao service A biết service B đang ở đâu?

**Client-side discovery (Eureka):**
```
Service B đăng ký → Registry (Eureka)
Service A hỏi Registry: "B đang ở đâu?"
Registry trả về: [B1:8080, B2:8080, B3:8080]
Service A tự load balance
```

**Server-side discovery (Kubernetes Service):**
```
Service A → [K8s Service (stable DNS)] → Pod B1/B2/B3
K8s Service tự handle discovery + load balancing
→ Service A chỉ cần biết: "payment-service:8080"
```
→ Kubernetes native → không cần library riêng, DNS-based.

---

[← Trang chủ](../README.md) | [21. EDA, CQRS & Event Sourcing →](./21-eda-cqrs-event-sourcing.md)
