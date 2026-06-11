[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 19. Monitoring & Observability

> **TL;DR:** Monitoring phát hiện vấn đề đã biết qua metrics và ngưỡng; Observability giúp khám phá và hiểu nguyên nhân các vấn đề chưa biết qua ba trụ cột Logs, Metrics và Traces. SLI/SLO/SLA là khung đặt mục tiêu và cam kết về chất lượng dịch vụ. Error Budget từ SLO giúp team cân bằng giữa tốc độ phát triển và độ ổn định. Chaos Engineering chủ động tìm điểm yếu trước khi production tìm thấy.

| | Monitoring | Observability |
|-|-----------|--------------|
| Câu hỏi | "Chuyện gì đang xảy ra?" | "Tại sao điều này xảy ra?" |
| Dựa trên | Metrics và ngưỡng cảnh báo đã biết | Logs, metrics, traces — khám phá vấn đề mới |

**Cả hai đều cần:** Monitoring phát hiện vấn đề, Observability giải thích nguyên nhân.

### Ba trụ cột của Observability

**Logs:** Bản ghi sự kiện chi tiết.
```
2024-01-15 10:23:45 ERROR [PaymentService] Transaction timeout after 5000ms
  userId=12345, amount=500000, correlationId=abc-123
```

**Metrics:** Số liệu time-series — CPU, memory, request rate, error rate, latency (P50/P95/P99).

**Distributed Traces:** Theo dõi request qua nhiều services.
```
Request abc-123:
  → API Gateway (5ms)
    → Order Service (120ms)
      → Inventory Service (85ms)  ← Bottleneck!
      → Payment Service (25ms)
```

### Công cụ

| Mục đích | Công cụ |
|---------|---------|
| Metrics collection | Prometheus |
| Visualization & Alerting | Grafana |
| Distributed tracing | Jaeger, Zipkin, AWS X-Ray |
| Log aggregation | ELK Stack, Loki |
| All-in-one (SaaS) | Datadog, New Relic, Dynatrace |

**Alerting best practices:**
- Alert khi **tỉ lệ lỗi** vượt ngưỡng, không phải mỗi lỗi đơn lẻ
- Dùng **P95/P99**, không dùng average
- Tránh alert fatigue: quá nhiều noise → team bỏ qua tất cả
- Alert theo **symptom người dùng thấy** trước, cause-level alert để debug sau

Ví dụ tốt:
```
Checkout success rate < 99% trong 10 phút
P99 latency /api/orders > 1s trong 15 phút
Consumer lag payment-events > 5 phút
```

Ví dụ dễ noise:
```
CPU > 80% trong 1 phút
Một request đơn lẻ trả 500
Một pod restart nhưng service vẫn healthy
```

**SLO, SLA, SLI — ba khái niệm liên quan:**
```
SLI (Service Level Indicator): Metric đo được thực tế
  Ví dụ: "P99 latency của /api/orders trong 5 phút gần nhất = 250ms"

SLO (Service Level Objective): Target nội bộ team đặt ra
  Ví dụ: "P99 latency /api/orders < 500ms, 99.9% time"

SLA (Service Level Agreement): Cam kết ký kết với khách hàng
  Ví dụ: "Uptime ≥ 99.9%; penalty nếu vi phạm"

Error Budget: SLO 99.9% → được phép downtime 8.7 giờ/năm
  → Dùng để quyết định: có thể deploy risky change không?
  → Nếu còn budget → deploy
  → Nếu hết budget → freeze risky changes, focus on reliability
```

### Chaos Engineering — Tìm lỗi trước khi production tìm thấy

**Nguyên tắc:** Chủ động inject failures vào system (trong môi trường kiểm soát) → phát hiện điểm yếu trước khi chúng gây incident thực.

```
Ví dụ Chaos Experiments:
- Kill random containers (Netflix Chaos Monkey)
- Inject network latency: service A → service B thêm 500ms
- Drop X% của packets giữa 2 services
- Kill database leader, kiểm tra failover
- Simulate AZ outage: tắt tất cả nodes trong 1 datacenter

Quy trình:
1. Đặt hypothesis: "Nếu DB replica fail, system vẫn phục vụ được"
2. Inject failure trong môi trường staging (hoặc production nhẹ)
3. Observe: rollback ngay nếu metrics xấu
4. Phân tích kết quả → fix điểm yếu tìm được
```

Không bắt đầu chaos engineering bằng cách phá production ngẫu nhiên. Trước đó cần monitoring, rollback, owner rõ ràng, blast radius nhỏ, và stop condition cụ thể.

---

## Tổng kết Phần III — Quy trình phỏng vấn System Design (Senior)

1. **Clarify requirements** — Scale bao nhiêu users? Latency yêu cầu? Consistency level?
2. **Estimate scale** — Back-of-envelope: QPS, storage, bandwidth
3. **High-level design** — Vẽ kiến trúc tổng quan
4. **Deep dive** — Đi sâu vào component quan trọng nhất
5. **Bottlenecks** — Điểm yếu và giải pháp

*Luôn nói rõ trade-off:* "Nếu chọn X, ta được A nhưng mất B. Với yêu cầu này, tôi chọn X vì..."

---

[← 18. Bảo mật](./18-security.md) | [← Trang chủ](../README.md)
