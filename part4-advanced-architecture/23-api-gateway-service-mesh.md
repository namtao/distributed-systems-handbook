[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 23. API Gateway & Service Mesh

> **TL;DR:** API Gateway là single entry point cho client requests — tập trung auth, rate limiting, routing, logging. BFF (Backend for Frontend) tạo gateway riêng cho từng loại client để tối ưu data shape. Service Mesh (Istio/Linkerd) dùng sidecar proxy để xử lý tất cả network concerns (mTLS, retry, circuit breaker, tracing) ở tầng infrastructure, giúp application code không cần lo về chúng — nhưng đánh đổi bằng thêm complexity và latency.

### API Gateway

Single entry point cho tất cả client requests. Tập trung:
- Authentication/Authorization
- Rate limiting
- Request routing
- SSL termination
- Logging & monitoring

Gateway nên xử lý cross-cutting concerns ở biên hệ thống, nhưng không nên chứa quá nhiều business logic. Nếu gateway bắt đầu biết chi tiết nghiệp vụ của từng service, nó dễ thành bottleneck tổ chức và kỹ thuật.

```
Mobile App  →┐
Web Browser →┤→ [API Gateway] → OrderService
3rd Party   →┘               → UserService
                             → PaymentService
```

**Gateway nên làm:**
- Verify token, rate limit, request routing
- Normalize headers, correlation ID, logging
- TLS termination, request size limit

**Gateway không nên làm quá nhiều:**
- Chứa business rule như tính giá, giữ tồn kho, quyết định refund
- Gọi dây chuyền quá nhiều services để "tổng hợp mọi thứ"
- Biến thành một monolith mới nằm trước microservices

### BFF (Backend for Frontend)

Mỗi loại client có API Gateway riêng, tối ưu cho từng client.
```
Mobile App → [Mobile BFF] → microservices (lọc data cho mobile)
Web App    → [Web BFF]    → microservices (data đầy đủ hơn)
```

**Tại sao:** Mobile cần data nhỏ (tiết kiệm bandwidth), Web cần rich data. Một API chung khó tối ưu cho cả hai.

**Khi dùng BFF:** mobile/web/admin có nhu cầu data rất khác nhau, release cadence khác nhau, hoặc team frontend cần API shape riêng.

**Khi chưa cần:** chỉ có một loại client, API còn đơn giản, hoặc team chưa đủ người maintain thêm service.

### Service Mesh (Istio, Linkerd)

**Vấn đề:** Mỗi microservice phải tự handle: retry, timeout, mTLS, circuit breaker, tracing... → duplicate code khắp nơi.

**Giải pháp:** **Sidecar proxy** (Envoy) inject vào mỗi pod. Proxy handle tất cả network concerns.
```
[Service A] ←→ [Envoy Sidecar A] ←→ [Envoy Sidecar B] ←→ [Service B]
                     ↑ mTLS, retry, circuit break, trace
```

**Ưu điểm:** Application code ít phải lặp lại logic network như mTLS, retry, timeout, tracing.
**Nhược điểm:** Complexity tăng, latency tăng nhẹ (extra hop), debug khó hơn vì traffic đi qua proxy. Service mesh thường phổ biến nhất trên Kubernetes, nhưng vấn đề chính không phải "có Kubernetes hay không" mà là team có đủ nhu cầu và năng lực vận hành mesh không.

**Khi chưa nên dùng service mesh:** ít services, traffic đơn giản, chưa có tracing/metrics cơ bản, hoặc team chưa vận hành tốt timeout/retry ở application level.

### Chọn gì?

| Tình huống | Chọn |
|-----------|------|
| Client từ ngoài internet gọi vào hệ thống | API Gateway |
| Mobile và Web cần response shape khác nhau | BFF |
| Nhiều service-to-service calls cần mTLS/tracing/policy đồng nhất | Service Mesh |
| Ít services, traffic đơn giản | Gateway + library timeout/retry là đủ |

---

[← 22. Distributed Patterns](./22-distributed-patterns.md) | [24. Deployment & Infrastructure →](./24-deployment-infrastructure.md)
