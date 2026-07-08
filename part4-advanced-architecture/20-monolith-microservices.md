[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 20. Kiến trúc ứng dụng: Monolith → Microservices

> **TL;DR:** Monolith không xấu; microservices không tự động tốt hơn. Bắt đầu với monolith hoặc modular monolith thường hợp cho team nhỏ và domain chưa rõ. Tách microservices khi có lý do cụ thể: team cần deploy độc lập, phần hệ thống cần scale/SLA khác nhau, hoặc domain boundary đã rõ. Microservices đổi coupling trong code thành coupling qua network, dữ liệu, deployment và observability.

Kiến trúc nên đi theo nhu cầu thật, không theo trend.

```
Monolith
  -> Modular Monolith
  -> Services theo business capability
  -> Microservices khi team/scale/operational maturity đủ
```

### So sánh nhanh

| Kiến trúc | Hợp khi | Điểm đau |
|-----------|---------|----------|
| **Monolith** | Team nhỏ, MVP, domain chưa rõ | Codebase có thể rối nếu không module hóa |
| **Modular Monolith** | Muốn boundary rõ nhưng deploy đơn giản | Cần kỷ luật dependency trong code |
| **Microservices** | Team lớn, deploy/scale độc lập | Distributed complexity, observability, data consistency |
| **Serverless** | Event-driven, traffic không đều, vận hành infra ít | Cold start, vendor coupling, local/debug/test khó hơn |

### Monolith

Monolith là một deployable unit.

```
UI/API + business logic + data access
deploy cùng nhau
```

**Hợp khi:**

- Team nhỏ.
- Sản phẩm đang tìm product-market fit.
- Domain còn thay đổi nhiều.
- Traffic chưa cần scale từng phần riêng.
- Team chưa có CI/CD/observability tốt.

Monolith chỉ tệ khi code bên trong không có ranh giới. Một monolith module hóa tốt thường dễ vận hành hơn nhiều microservice tách sớm.

### Modular Monolith

Modular monolith giữ một deployment nhưng chia code theo module/domain rõ.

```
modules/
  ordering/
  payment/
  inventory/
  shipping/
```

Rule:

- Module giao tiếp qua interface rõ.
- Không query thẳng bảng của module khác nếu muốn giữ boundary.
- Dependency một chiều hoặc được kiểm soát.
- Test contract giữa module quan trọng.

Modular monolith là bước tốt trước khi tách service, vì nó giúp tìm boundary thật mà chưa chịu network complexity.

### Khi nào nên tách microservices?

Dấu hiệu hợp lý:

- Nhiều team cần deploy độc lập.
- Một domain có lifecycle/release cadence riêng.
- Một phần cần scale khác hẳn phần còn lại.
- SLA/fault isolation khác nhau rõ.
- Security/compliance boundary khác nhau.
- Boundary business đã ổn định.

Dấu hiệu chưa nên:

- Team nhỏ nhưng muốn "scale sau này".
- Chưa có logging/tracing/metrics tốt.
- Chưa có CI/CD và rollback tốt.
- Business domain chưa rõ.
- Tách service chỉ theo bảng hoặc technical layer.

### Trade-off của microservices

| Được | Mất |
|------|-----|
| Deploy độc lập | Distributed transactions khó |
| Scale từng service | Network latency/failure |
| Team ownership rõ | Observability phức tạp |
| Fault isolation tốt hơn nếu thiết kế đúng | Data duplication/eventual consistency |
| Tech stack linh hoạt | Operational overhead |

Microservices giải quyết một số vấn đề tổ chức, nhưng tạo thêm vấn đề distributed systems. Nếu team chưa vận hành tốt một service, nhiều service sẽ làm mọi thứ khó hơn.

### Decomposition strategies

**Theo business capability**

```
Order Service
Payment Service
Inventory Service
Shipping Service
Notification Service
```

Đây thường là hướng tốt hơn tách theo technical layer.

**Theo bounded context**

Tách theo ranh giới domain nơi ngôn ngữ/model khác nhau, ví dụ `Catalog Product` khác `Inventory Stock Item`.

**Theo change rate**

Phần thay đổi/deploy thường xuyên có thể tách khỏi phần ổn định.

**Theo scalability/fault domain**

Image processing có thể cần CPU/queue riêng; payment cần reliability/security cao hơn recommendation.

### Strangler Fig Pattern

Không rewrite toàn bộ legacy cùng lúc. Bọc hệ thống cũ và thay từng phần.

```
Client
  -> Gateway/Router
      -> New Service cho flow đã migrate
      -> Legacy Monolith cho flow còn lại
```

Các bước:

1. Đặt routing layer trước monolith.
2. Chọn một capability nhỏ, ít rủi ro.
3. Tách dữ liệu/API cần thiết.
4. Route traffic một phần sang service mới.
5. Monitor, rollback nếu cần.
6. Lặp lại.

### Sync vs Async communication

| | Sync REST/gRPC | Async event/queue |
|-|----------------|-------------------|
| Hợp khi | Cần response ngay | Có thể xử lý sau |
| Debug | Dễ hơn | Khó hơn |
| Coupling | Temporal coupling cao | Loose coupling hơn |
| Failure | Downstream chậm làm caller chậm | Lag/retry/DLQ cần quản lý |
| Consistency | Dễ reason trong request | Eventual consistency |

Không phải mọi call giữa service đều nên async. Validation cần trả lời ngay thường sync. Email, analytics, search indexing thường async.

### Data ownership

Microservice boundary không rõ nếu các service share cùng database schema.

Rule:

- Mỗi service sở hữu dữ liệu của mình.
- Service khác truy cập qua API/event, không query table trực tiếp.
- Nếu cần read model chung, dùng event/CDC để tạo derived data.

Shared database có thể là bước migration tạm thời, nhưng nếu kéo dài, hệ thống dễ thành distributed monolith.

### Service discovery

Trong môi trường dynamic, instance IP thay đổi.

Kubernetes thường cung cấp service discovery qua Service/DNS:

```
Order Service -> http://payment-service
Kubernetes route tới pod healthy
```

Ngoài Kubernetes có thể dùng registry như Consul/Eureka hoặc load balancer/service registry của nền tảng.

### Checklist trước khi tách service

- [ ] Boundary business đã rõ chưa?
- [ ] Service mới có owner/team rõ không?
- [ ] Có CI/CD độc lập không?
- [ ] Có logging/tracing/metrics không?
- [ ] Data ownership đã rõ chưa?
- [ ] Có cần transaction với monolith/service khác không?
- [ ] Failure mode khi service mới down là gì?
- [ ] Rollback/routing strategy là gì?

### Kết luận

Microservices là công cụ để giải quyết scale tổ chức, deployment và fault domain. Nếu dùng trước khi domain và vận hành đủ trưởng thành, nó thường biến thành distributed monolith. Modular monolith là lựa chọn mặc định tốt hơn cho nhiều team.

---

[← 19. Monitoring & Observability](../part3-system-design/19-monitoring-observability.md) | [21. EDA, CQRS & Event Sourcing →](./21-eda-cqrs-event-sourcing.md)
