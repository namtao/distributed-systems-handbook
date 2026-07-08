[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 19. Monitoring & Observability

> **TL;DR:** Monitoring giúp phát hiện vấn đề đã biết bằng metrics và alert. Observability giúp điều tra vấn đề chưa biết bằng logs, metrics, traces và context liên kết. Alert tốt nên dựa trên triệu chứng user thấy, không chỉ CPU cao. SLI/SLO/error budget giúp team cân bằng tốc độ phát triển và độ ổn định. Chaos engineering chỉ nên làm khi đã có monitoring, rollback, owner và blast radius kiểm soát.

Monitoring và observability liên quan nhưng không giống nhau.

| | Monitoring | Observability |
|-|------------|---------------|
| Câu hỏi | "Có vấn đề không?" | "Vì sao vấn đề xảy ra?" |
| Dựa trên | Metrics, dashboard, alert đã biết | Logs, metrics, traces, events, metadata |
| Hợp cho | Phát hiện symptom | Điều tra nguyên nhân |

Một hệ thống tốt cần cả hai: alert để gọi người đúng lúc, và dữ liệu đủ sâu để debug nhanh.

### 1. Ba tín hiệu chính

**Metrics**

Số liệu dạng time-series.

```
request_count
request_latency_p99
error_rate
cpu_utilization
queue_lag
db_connections_active
```

Metrics rẻ để lưu lâu, tốt cho dashboard/alert, nhưng thiếu chi tiết từng request.

**Logs**

Event chi tiết dạng text/structured.

```json
{
  "level": "ERROR",
  "service": "payment-api",
  "message": "payment provider timeout",
  "order_id": "ord_123",
  "request_id": "req_abc"
}
```

Nên dùng structured logs, có `request_id`/`trace_id`, không log secret/token/PII nhạy cảm.

**Traces**

Trace theo dõi một request qua nhiều service.

```
request req_abc
  API Gateway       5ms
  Order Service    80ms
  Inventory        45ms
  Payment          900ms  <- bottleneck
```

Trace hữu ích khi hệ thống có nhiều service và latency đến từ dependency chain.

### 2. Correlation ID / Trace ID

Mọi request nên có ID đi qua các service.

```
Client -> API Gateway -> Service A -> Service B -> DB
          trace_id=abc    trace_id=abc  trace_id=abc
```

Nếu thiếu correlation ID, debug incident sẽ phải tìm log bằng thời gian gần đúng, rất chậm và dễ sai.

### 3. Golden Signals

Với service online, bắt đầu từ:

| Signal | Ví dụ |
|--------|-------|
| **Latency** | P50/P95/P99 request latency |
| **Traffic** | RPS, QPS |
| **Errors** | 5xx, failed jobs, failed payments |
| **Saturation** | CPU, memory, thread pool, queue depth, connection pool |

Alert nên ưu tiên symptom:

```
Tốt:
  Checkout success rate giảm
  P99 latency vượt SLO
  Payment queue lag tăng liên tục

Dễ noise:
  CPU > 80% trong 1 phút
  Một pod restart
  Một request 500 đơn lẻ
```

Cause-level alert vẫn hữu ích, nhưng thường nên là cảnh báo phụ hoặc dashboard để debug.

### 4. SLI, SLO, SLA và Error Budget

| Khái niệm | Nghĩa |
|-----------|------|
| **SLI** | Metric đo được, ví dụ success rate |
| **SLO** | Mục tiêu nội bộ, ví dụ 99.9% request thành công |
| **SLA** | Cam kết với khách hàng, có thể có penalty |
| **Error budget** | Phần lỗi/downtime còn được phép theo SLO |

Ví dụ:

```
SLO: 99.9% checkout requests thành công trong 30 ngày
Error budget: 0.1% requests được phép lỗi trong cửa sổ đó
```

Nếu burn rate cao, team nên giảm thay đổi rủi ro và tập trung reliability.

SLO tốt nên:

- Gắn với user journey.
- Đo được từ góc nhìn gần user.
- Có window rõ ràng.
- Có action khi vi phạm.

### 5. Alerting

Alert tốt có owner và action rõ.

Checklist alert:

- Có ảnh hưởng user không?
- Có người chịu trách nhiệm không?
- Người nhận alert biết làm gì không?
- Có runbook không?
- Có tránh duplicate/noise không?
- Có phân cấp severity không?

Ví dụ severity:

| Severity | Nghĩa |
|----------|------|
| **SEV1** | Core flow down, mất tiền/data, nhiều user ảnh hưởng |
| **SEV2** | Một phần lớn degraded, workaround hạn chế |
| **SEV3** | Lỗi nhỏ, có thể xử lý trong giờ làm việc |

### 6. Logs cần tránh gì?

Không log:

- password,
- access token/refresh token,
- full credit card number,
- secret/API key,
- dữ liệu cá nhân không cần thiết.

Nếu cần debug, log ID hoặc masked value.

```
email: n***@example.com
card: **** **** **** 4242
```

### 7. Dashboard hữu ích

Dashboard nên trả lời một câu hỏi cụ thể.

**Service dashboard:**

- RPS.
- Error rate.
- P50/P95/P99 latency.
- Saturation: CPU, memory, thread/connection pool.
- Dependency latency/error.

**Queue dashboard:**

- Producer rate.
- Consumer rate.
- Lag.
- Retry count.
- DLQ size.

**Database dashboard:**

- QPS.
- slow queries.
- active connections.
- lock wait.
- replication lag.
- disk/IOPS.

### 8. Chaos Engineering

Chaos engineering là chủ động inject failure để kiểm chứng giả thuyết.

Ví dụ:

- Kill một app instance.
- Tăng latency giữa service A và B.
- Tắt một consumer.
- Failover database replica trong môi trường kiểm soát.
- Chặn external dependency giả lập.

Quy trình an toàn:

1. Đặt hypothesis rõ.
2. Chọn blast radius nhỏ.
3. Đảm bảo monitoring/alert/rollback sẵn sàng.
4. Có owner theo dõi.
5. Có stop condition.
6. Ghi lại kết quả và fix.

Không bắt đầu bằng phá production ngẫu nhiên. Nếu chưa có observability và rollback tốt, chaos engineering sẽ chỉ tạo incident khó debug.

### Checklist observability

- [ ] Mọi request có trace/correlation ID không?
- [ ] Metrics có đủ latency, traffic, errors, saturation không?
- [ ] Alert có dựa trên user symptom không?
- [ ] SLO có gắn với user journey không?
- [ ] Log có structured và không chứa secret không?
- [ ] Queue lag, retry, DLQ có đo không?
- [ ] Database slow query/lock/replication lag có dashboard không?
- [ ] Có runbook cho alert quan trọng không?
- [ ] Incident review có tạo action item không?

### Tổng kết Phần III — Quy trình phỏng vấn System Design

1. **Clarify requirements:** user, feature, latency, availability, consistency.
2. **Estimate scale:** QPS, read/write ratio, storage, bandwidth.
3. **Define data model:** entity, source of truth, access pattern.
4. **High-level design:** client, API, services, storage, cache, queue.
5. **Deep dive:** component quan trọng nhất và bottleneck.
6. **Failure modes:** timeout, retry, cache stale, DB failover, queue lag.
7. **Trade-off:** nói rõ chọn gì, được gì, mất gì.

### Kết luận

Observability tốt giúp giảm thời gian phát hiện và thời gian hiểu sự cố. Nó không thay thế thiết kế chịu lỗi, nhưng nếu thiếu nó, mọi incident đều trở thành đoán mò.

---

[← 18. Security & Authorization](./18-security.md) | [20. Monolith → Microservices →](../part4-advanced-architecture/20-monolith-microservices.md)
