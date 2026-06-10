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

```
Mobile App  →┐
Web Browser →┤→ [API Gateway] → OrderService
3rd Party   →┘               → UserService
                             → PaymentService
```

### BFF (Backend for Frontend)

Mỗi loại client có API Gateway riêng, tối ưu cho từng client.
```
Mobile App → [Mobile BFF] → microservices (lọc data cho mobile)
Web App    → [Web BFF]    → microservices (data đầy đủ hơn)
```

**Tại sao:** Mobile cần data nhỏ (tiết kiệm bandwidth), Web cần rich data. Một API chung khó tối ưu cho cả hai.

### Service Mesh (Istio, Linkerd)

**Vấn đề:** Mỗi microservice phải tự handle: retry, timeout, mTLS, circuit breaker, tracing... → duplicate code khắp nơi.

**Giải pháp:** **Sidecar proxy** (Envoy) inject vào mỗi pod. Proxy handle tất cả network concerns.
```
[Service A] ←→ [Envoy Sidecar A] ←→ [Envoy Sidecar B] ←→ [Service B]
                     ↑ mTLS, retry, circuit break, trace
```

**Ưu điểm:** Application code không cần lo về network concerns.
**Nhược điểm:** Complexity tăng, latency tăng nhẹ (extra hop), Kubernetes required.

---

[← 22. Distributed Patterns](./22-distributed-patterns.md) | [24. Deployment & Infrastructure →](./24-deployment-infrastructure.md)
