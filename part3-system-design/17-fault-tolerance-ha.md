[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 17. Fault Tolerance & High Availability

> **TL;DR:** High Availability giảm downtime; Fault Tolerance giữ hệ thống phục vụ đúng trong một fault model đã định nghĩa. Các pattern quan trọng gồm timeout, retry với backoff+jitter, circuit breaker, bulkhead, graceful degradation, failover và redundancy. Retry không đúng có thể tạo retry storm hoặc side effect trùng. HA không chỉ là chạy nhiều instance; phải test failover, backup restore, dependency failure và partial outage.

Không có hệ thống nào chịu được mọi lỗi. Thiết kế tốt bắt đầu bằng fault model:

- Chịu được 1 instance app chết?
- Chịu được 1 AZ down?
- Chịu được database primary failover?
- Chịu được external payment gateway chậm?
- Chấp nhận mất bao nhiêu dữ liệu?

### HA vs Fault Tolerance

| | High Availability | Fault Tolerance |
|-|-------------------|-----------------|
| Mục tiêu | Giảm downtime | Tiếp tục phục vụ đúng khi lỗi đã dự đoán xảy ra |
| Cách tiếp cận | redundancy + failover + recovery nhanh | redundancy + isolation + correctness under fault |
| Ví dụ | Web app có nhiều instances và DB failover | Hệ thống critical có thể tiếp tục khi một thành phần lỗi |
| Câu hỏi chính | Phục hồi mất bao lâu? | Lỗi nào vẫn phục vụ đúng được? |

HA thường nói về uptime. Fault tolerance nói về correctness trong điều kiện lỗi.

### Chỉ số cần biết

| Chỉ số | Nghĩa |
|--------|------|
| **MTBF** | Mean Time Between Failures |
| **MTTR** | Mean Time To Recovery |
| **RTO** | Business chịu downtime tối đa bao lâu |
| **RPO** | Business chịu mất tối đa bao nhiêu dữ liệu |
| **SLA/SLO/SLI** | Cam kết, mục tiêu và chỉ số đo chất lượng |

RTO/RPO là quyết định business, không chỉ là quyết định kỹ thuật.

### 1. Timeout

Mọi network call cần timeout.

```
API -> Payment Gateway
```

Nếu không timeout, thread/request có thể treo đến khi pool cạn.

Timeout nên được thiết kế theo chain:

```
Client timeout: 3s
API timeout toàn request: 2.5s
Payment call timeout: 1s
Inventory call timeout: 500ms
```

Caller timeout phải lớn hơn timeout của dependency một cách có chủ đích, nếu không retry/cancel sẽ rối.

### 2. Retry với backoff và jitter

Retry chỉ hợp với lỗi tạm thời:

- network timeout ngắn,
- 503/429 có thể retry,
- leader failover tạm thời,
- optimistic conflict có thể retry.

Retry nguy hiểm khi:

- operation không idempotent,
- dependency đang quá tải,
- mọi client retry cùng lúc.

Pattern:

```
retry 1: chờ 100ms + jitter
retry 2: chờ 200ms + jitter
retry 3: chờ 400ms + jitter
stop
```

Luôn có max retry, max elapsed time và idempotency cho mutating operation.

### 3. Circuit Breaker

Circuit breaker tránh cascade failure bằng cách ngừng gọi dependency đang lỗi nặng.

```
CLOSED:
  gọi bình thường
  lỗi vượt ngưỡng -> OPEN

OPEN:
  fail fast, không gọi downstream
  sau một thời gian -> HALF_OPEN

HALF_OPEN:
  thử một ít request
  thành công -> CLOSED
  thất bại -> OPEN
```

Circuit breaker không sửa dependency. Nó bảo vệ caller và phần còn lại của hệ thống khỏi bị kéo sập.

### 4. Bulkhead

Bulkhead cô lập tài nguyên giữa các dependency/feature.

```
Thread pool A: payment
Thread pool B: recommendation
Thread pool C: email
```

Nếu recommendation chậm, nó không được chiếm hết thread khiến checkout chết.

Các dạng bulkhead:

- thread pool riêng,
- connection pool riêng,
- queue riêng,
- rate limit riêng,
- service/resource quota theo tenant.

### 5. Graceful Degradation

Không phải dependency nào cũng quan trọng như nhau.

Ví dụ checkout:

```
Critical:
  inventory
  payment
  order database

Non-critical:
  recommendation
  analytics event
  marketing banner
```

Nếu recommendation lỗi, checkout vẫn nên chạy. Nếu payment lỗi, không nên tạo order thành công giả.

Graceful degradation cần product decision rõ: tắt gì, giữ gì, hiển thị gì cho user.

### 6. Redundancy và Failover

Redundancy chỉ hữu ích nếu failover thật sự hoạt động.

Ví dụ:

- nhiều app instances sau load balancer,
- database primary/standby,
- replicas ở nhiều AZ,
- queue cluster,
- DNS/traffic manager cho multi-region.

Rủi ro thường gặp:

- standby không bắt kịp,
- failover split-brain,
- app không reconnect sau failover,
- backup không restore được,
- health check sai khiến traffic vào node lỗi.

### 7. Retry storm và overload

Khi service chậm, retry có thể làm nó chết nhanh hơn.

```
Service B chậm
Service A timeout và retry 3 lần
Traffic tới B tăng gấp nhiều lần
B càng chậm hơn
```

Cách giảm:

- timeout hợp lý,
- retry budget,
- exponential backoff + jitter,
- circuit breaker,
- rate limiting,
- load shedding,
- queue/backpressure.

### 8. DLQ và poison message

Trong queue, một message lỗi mãi có thể block consumer hoặc tạo retry loop.

Cần:

- retry limit,
- dead-letter queue,
- lý do lỗi,
- tooling replay sau khi fix,
- alert khi DLQ tăng.

### Checklist HA/FT

- [ ] Single point of failure ở đâu?
- [ ] Health check có phản ánh readiness không?
- [ ] Mọi network call có timeout không?
- [ ] Retry có backoff, jitter, max retry không?
- [ ] Mutating retry có idempotency không?
- [ ] Circuit breaker có fallback/fail-fast không?
- [ ] Dependency nào critical, dependency nào degrade được?
- [ ] Queue có DLQ và lag alert không?
- [ ] Failover đã được test thật chưa?
- [ ] Backup đã restore test chưa?
- [ ] RTO/RPO đã được business chấp nhận chưa?

### Kết luận

HA không nằm trên diagram; nó nằm ở cách hệ thống phản ứng khi dependency chậm, node chết, queue lag, DB failover hoặc backup cần restore. Fault tolerance tốt luôn bắt đầu bằng fault model rõ và kết thúc bằng test thật.

---

[← 16. Idempotency & Locking](./16-idempotency-locking.md) | [18. Bảo mật →](./18-security.md)
