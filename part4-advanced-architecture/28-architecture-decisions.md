[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 28. Architecture Decision Making

> **TL;DR:** Architecture tốt là chuỗi quyết định có context, trade-off và hậu quả rõ ràng. ADR ghi lại quyết định quan trọng để người sau hiểu vì sao hệ thống được xây như vậy. Decision framework giúp so sánh option theo tiêu chí thay vì cảm tính. NFR checklist đảm bảo không bỏ sót latency, availability, durability, security, cost và maintainability. Anti-pattern lớn nhất là quyết định công nghệ trước khi hiểu requirement.

Kiến trúc không chỉ là diagram. Nó là tập quyết định khó đảo ngược.

Ví dụ:

- Chọn PostgreSQL hay Dynamo-style store?
- Tách service hay giữ modular monolith?
- Dùng Kafka hay queue đơn giản?
- Multi-region active-active hay active-passive?
- Strong consistency hay eventual consistency?

Mỗi quyết định đều có context. Nếu context biến mất, người sau dễ "sửa" sai.

### 1. ADR — Architecture Decision Record

ADR là tài liệu ngắn ghi lại một quyết định kiến trúc.

Template:

```markdown
# ADR-001: Chọn PostgreSQL làm primary database

## Status
Accepted

## Context
Hệ thống cần lưu order/payment với transaction, unique constraint,
query linh hoạt và audit rõ.

## Decision
Dùng PostgreSQL làm primary database cho core transaction data.

## Consequences
Positive:
- ACID transaction và constraint mạnh.
- Query linh hoạt cho nghiệp vụ ban đầu.
- Team đã có kinh nghiệm vận hành.

Negative:
- Scale ngang cần thiết kế shard/partition cẩn thận nếu data lớn.
- Một số workload search/analytics cần storage phụ.

## Alternatives Considered
- MongoDB: linh hoạt document, nhưng invariant/order/payment phức tạp hơn.
- Dynamo-style key-value: scale theo key tốt, nhưng query linh hoạt kém hơn.
```

### Khi nào viết ADR?

Viết ADR khi quyết định:

- khó đảo ngược,
- ảnh hưởng nhiều team,
- thay đổi data model,
- thêm technology/pattern mới,
- ảnh hưởng security/compliance,
- tạo operational burden,
- thay đổi public API/contract.

Không cần ADR cho mọi config nhỏ.

### 2. Status của ADR

| Status | Nghĩa |
|--------|------|
| **Proposed** | Đang đề xuất |
| **Accepted** | Đã chọn |
| **Deprecated** | Không còn khuyến nghị, nhưng vẫn tồn tại |
| **Superseded** | Bị thay thế bởi ADR khác |

Không sửa lịch sử để làm quyết định cũ "đúng hơn". Nếu context đổi, tạo ADR mới supersede ADR cũ.

### 3. Decision framework

Quy trình:

1. **Context:** vấn đề và constraint là gì?
2. **Options:** có những lựa chọn nào?
3. **Criteria:** đánh giá theo tiêu chí gì?
4. **Evaluation:** từng option được/mất gì?
5. **Decision:** chọn gì và vì sao?
6. **Risks:** rủi ro và mitigation?
7. **Review trigger:** khi nào cần xem lại?

Ví dụ criteria:

| Tiêu chí | Câu hỏi |
|----------|---------|
| Correctness | Có giữ invariant không? |
| Latency | Có đạt P95/P99 mục tiêu không? |
| Availability | Khi dependency lỗi thì sao? |
| Scalability | Tải tăng 10x thì bottleneck ở đâu? |
| Operability | Team có vận hành được không? |
| Security | Threat model có được xử lý không? |
| Cost | Infra và complexity cost ra sao? |
| Reversibility | Đổi ý sau này có khó không? |

### 4. Ví dụ: Kafka hay queue đơn giản?

| Criteria | Queue đơn giản | Kafka/event log |
|----------|----------------|-----------------|
| Background jobs | Tốt | Tốt nhưng có thể dư |
| Replay lịch sử | Hạn chế | Mạnh |
| Nhiều consumer độc lập | Tùy hệ | Mạnh |
| Vận hành | Đơn giản hơn | Phức tạp hơn |
| Ordering theo key | Tùy queue | Theo partition |
| Local dev | Dễ hơn | Nặng hơn |

Decision có thể là:

> Hiện tại chỉ cần background jobs và retry, chưa cần replay hay nhiều consumer độc lập. Chọn managed queue. Review lại nếu xuất hiện CDC/event streaming hoặc nhiều consumer cần replay.

Quyết định này tốt hơn "Kafka scale hơn".

### 5. NFR Checklist

Non-functional requirements phải được hỏi sớm.

| NFR | Câu hỏi |
|-----|---------|
| **Performance** | Latency mục tiêu P95/P99 là gì? |
| **Scalability** | Peak QPS/storage growth trong 1-2 năm? |
| **Availability** | Downtime chấp nhận được? |
| **Durability** | RPO là bao nhiêu? |
| **Recovery** | RTO là bao nhiêu? |
| **Consistency** | Operation nào cần strong consistency? |
| **Security** | Authn/authz, secrets, compliance? |
| **Privacy** | PII, retention, deletion? |
| **Operability** | Monitoring, alert, runbook, on-call? |
| **Cost** | Budget và cost driver? |
| **Maintainability** | Team skill, complexity, ownership? |

Nếu NFR không rõ, kiến trúc chỉ là phỏng đoán.

### 6. Reversibility

Không phải quyết định nào cũng nặng như nhau.

| Loại | Ví dụ | Cách xử lý |
|------|-------|------------|
| **Dễ đảo ngược** | đổi library nhỏ, config | quyết nhanh, đo kết quả |
| **Khó đảo ngược** | database chính, public API, service boundary | ADR, review kỹ, migration plan |

Quyết định khó đảo ngược cần nhiều evidence hơn.

### 7. Common anti-patterns

**Distributed Monolith**

Service tách deploy nhưng vẫn phụ thuộc chặt:

- deploy phải cùng lúc,
- sync call dây chuyền,
- share database,
- schema đổi một service làm service khác vỡ.

**Service per Table**

Mỗi bảng thành một service. Kết quả: không có business cohesion, query nghiệp vụ phải gọi nhiều service.

**Technology-first Architecture**

Chọn Kafka/Kubernetes/microservices trước khi hiểu requirement.

**Premature Optimization**

Tối ưu scale 100x khi chưa có user, làm chậm learning.

**No Owner**

Component quan trọng nhưng không team nào sở hữu rõ.

**No Rollback**

Thiết kế deploy/migration mà không có đường quay lại.

### 8. Architecture review questions

- Requirement nào là hard requirement, requirement nào là nice-to-have?
- Option đơn giản nhất là gì?
- Quyết định nào khó đảo ngược nhất?
- Failure mode lớn nhất là gì?
- Data source of truth ở đâu?
- Khi stale/duplicate/lost message xảy ra thì sao?
- Team có vận hành được không?
- Làm sao đo thành công sau khi deploy?
- Khi nào cần xem lại quyết định?

### Checklist ADR

- [ ] Context có đủ rõ không?
- [ ] Alternatives có được ghi lại không?
- [ ] Criteria có gắn với NFR không?
- [ ] Consequences có cả positive và negative không?
- [ ] Risk/mitigation có rõ không?
- [ ] Owner và review trigger có không?
- [ ] ADR cũ có bị supersede đúng cách không?

### Kết luận

Kiến trúc tốt không phải chọn công nghệ "xịn". Nó là quyết định phù hợp với context hiện tại, có trade-off rõ và có đường xem lại khi context đổi. ADR giúp team giữ lại reasoning, không chỉ giữ lại kết quả.

---

[← 27. Capacity Planning](./27-capacity-planning.md) | [29. Rate Limiting →](../part5-interviews/29-rate-limiting.md)
