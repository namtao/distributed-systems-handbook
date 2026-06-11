[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 23. API Gateway & Service Mesh

> **TL;DR:** API Gateway nằm ở edge, xử lý traffic từ client vào hệ thống: auth, rate limit, routing, TLS, logging. BFF là gateway/API riêng cho từng loại client như web/mobile/admin. Service Mesh nằm bên trong cluster, xử lý service-to-service traffic: mTLS, retries, timeout, policy, telemetry. Gateway và mesh giải quyết hai boundary khác nhau; dùng mesh khi nhu cầu và năng lực vận hành đủ, không phải vì đang dùng Kubernetes.

Có hai loại traffic:

```
North-South:
  Client ngoài internet -> hệ thống

East-West:
  Service A -> Service B bên trong hệ thống
```

API Gateway thường xử lý north-south. Service mesh xử lý east-west.

### 1. API Gateway

Gateway là entry point cho client.

```
Mobile/Web/Partner
      -> API Gateway
          -> User Service
          -> Order Service
          -> Payment Service
```

Gateway nên làm:

- TLS termination.
- Authentication token verification.
- Rate limiting/throttling.
- Request routing.
- Request size limit.
- Header normalization.
- Correlation/request ID.
- Access log và metrics.

Gateway không nên làm quá nhiều:

- Business rule như tính giá/giữ hàng/refund.
- Workflow dài gọi nhiều service.
- Query tổng hợp phức tạp cho mọi client.
- Trở thành "monolith mới" trước các service.

Nếu gateway biết quá nhiều nghiệp vụ, mỗi thay đổi service đều phải sửa gateway, làm mất lợi ích tách service.

### 2. BFF — Backend for Frontend

BFF tạo API riêng cho từng loại client.

```
Mobile App -> Mobile BFF -> services
Web App    -> Web BFF    -> services
Admin      -> Admin BFF  -> services
```

**Hợp khi:**

- Mobile, web, admin cần data shape khác nhau.
- Release cadence khác nhau.
- Mobile cần payload nhỏ, ít round trip.
- Team frontend cần API gần với UI workflow.

**Không nên khi:**

- Chỉ có một client.
- API còn đơn giản.
- Team không đủ người maintain thêm service.
- BFF chỉ copy logic giống nhau giữa các client.

BFF có thể aggregate data cho UI, nhưng vẫn nên tránh chứa domain rule quan trọng.

### 3. Service Mesh

Service mesh dùng proxy để xử lý traffic giữa services.

```
Service A -> Sidecar/Proxy A -> Sidecar/Proxy B -> Service B
```

Các mesh phổ biến thường dùng data plane proxy như Envoy hoặc proxy riêng tùy dự án. Istio và Linkerd là ví dụ phổ biến.

Mesh có thể cung cấp:

- mTLS giữa services.
- Traffic policy.
- Retry/timeout/circuit breaking ở layer proxy.
- Telemetry/tracing.
- Canary/traffic splitting.
- Authorization policy giữa services.

### Mesh trade-off

| Được | Mất |
|------|-----|
| Chính sách network đồng nhất | Complexity vận hành |
| mTLS/service identity | Debug khó hơn vì có proxy |
| Traffic shifting mạnh | Latency/overhead thêm |
| Telemetry chuẩn hơn | Cần team hiểu mesh/control plane |

Mesh không sửa được service không idempotent, timeout sai, retry bừa hoặc business transaction sai. Nó chỉ cung cấp hạ tầng để áp policy nhất quán hơn.

### Khi nào cần service mesh?

Cân nhắc mesh khi:

- Có nhiều service-to-service call.
- Cần mTLS/service identity nhất quán.
- Cần traffic policy/canary phức tạp.
- Nhiều team cần một lớp policy chung.
- Observability east-west traffic là pain lớn.

Chưa nên dùng mesh khi:

- Ít service.
- Chưa có metrics/tracing cơ bản.
- Team chưa vận hành tốt Kubernetes/networking.
- Vấn đề hiện tại chỉ là thiếu timeout/retry trong app.

### Gateway vs Mesh

| Câu hỏi | API Gateway | Service Mesh |
|---------|-------------|--------------|
| Traffic nào? | Client -> hệ thống | Service -> service |
| Vị trí | Edge | Nội bộ cluster |
| Auth | User/client auth | Service identity/mTLS |
| Rate limit | Theo user/API key/IP | Theo service/workload |
| Routing | Host/path/client | Service/version/policy |
| Dùng bởi | Client bên ngoài | Platform/service teams |

### Checklist

- [ ] Boundary đang xử lý là external hay internal?
- [ ] Gateway có chứa business logic quá nhiều không?
- [ ] BFF có thực sự khác nhau theo client không?
- [ ] Service-to-service auth có cần mTLS không?
- [ ] Retry ở proxy có an toàn với operation không idempotent không?
- [ ] Mesh failure/debug plan đã rõ chưa?
- [ ] Team có đủ năng lực vận hành control plane/proxy không?

### Kết luận

API Gateway giúp quản lý biên hệ thống. BFF giúp tối ưu API theo client. Service Mesh giúp chuẩn hóa traffic nội bộ. Cả ba đều là công cụ giảm lặp và tăng kiểm soát, nhưng nếu đặt sai trách nhiệm, chúng dễ thành bottleneck mới.

---

[← 22. Distributed Patterns](./22-distributed-patterns.md) | [24. Deployment & Infrastructure →](./24-deployment-infrastructure.md)
