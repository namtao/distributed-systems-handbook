[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 35. Technical Strategy

> **TL;DR:** Greenfield cho phép chọn tech stack tốt nhất nhưng dễ over-engineer (Second-System Effect). Brownfield bị giới hạn bởi legacy. Make/Buy/OSS: tự build cho core differentiator, mua SaaS cho commodity, OSS cho standard infra. Tech debt là khoản vay có lãi — phân loại để quản lý. Tách microservices chỉ khi có signal rõ ràng (deployment bottleneck, scale mismatch, data isolation).

### Greenfield vs Brownfield

| | Greenfield | Brownfield |
|-|-----------|-----------|
| Bắt đầu từ | Trang trắng | Hệ thống đang chạy |
| Cơ hội | Chọn tech stack tốt nhất | Không có |
| Thách thức | Không có feedback từ thực tế | Legacy constraints |
| Rủi ro | Second-system effect (over-engineer) | Không thể refactor tự do |

### Make vs Buy vs OSS

| | Make | Buy | OSS |
|-|------|-----|-----|
| Control | Cao | Thấp | Trung bình |
| Cost | Cao (engineering time) | License fees | Free (nhưng integration cost) |
| Phù hợp | Core differentiator | Commodity, SaaS | Standard infra (Kafka, Redis) |

### Technical Debt

**Không phải mọi tech debt đều xấu:** Tech debt là khoản vay — có thể hợp lý nếu lãi suất (cost của tương lai) thấp hơn lợi ích hiện tại.

**Phân loại:**
- **Reckless:** "Không có thời gian viết đúng" → trả lãi suất cao nhất
- **Prudent:** "Ship nhanh, biết sẽ refactor sau" → có thể chấp nhận
- **Inadvertent:** Không biết là nợ → sau này mới phát hiện

**Tech Radar:** Đánh giá kỹ thuật theo 4 vòng: Adopt, Trial, Assess, Hold.

### Quyết định Architecture — Framework Thực Tế

**Khi nào nên adopt microservices?**

Martin Fowler's rule: "Don't start with microservices." Nhưng biết khi nào cần:

```
Signal 1: Deployment bottleneck
  → Team A muốn deploy tính năng nhỏ, phải chờ Team B test xong
  → Giải pháp: Tách service của team A

Signal 2: Scale mismatch
  → Media processing cần 50 GPU servers, nhưng API chỉ cần 3 servers
  → Giải pháp: Tách media-processing service, scale riêng

Signal 3: Data isolation cần thiết
  → PCI-DSS: Payment data phải trong isolated zone
  → Giải pháp: Tách payment service với strict boundaries

KHÔNG tách khi:
  → Team < 5 người
  → Domain chưa ổn định (ranh giới sai → khó sửa)
  → Không có Kubernetes/service mesh/distributed tracing
```

**Second-System Effect (Fred Brooks):**
Khi rewrite từ đầu (Greenfield từ hệ thống legacy), engineer có xu hướng over-engineer — "lần này sẽ làm đúng hết." Kết quả: hệ thống phức tạp hơn, chậm hơn, tốn hơn dự kiến.

Giải pháp: Strangler Fig — migrate dần, not big bang rewrite.

**Hyrum's Law:**
Với đủ người dùng một API, mọi observable behavior (kể cả undocumented và accidental) sẽ có người phụ thuộc vào.
→ Implication: Không thể thay đổi "minor" behaviors mà không break ai đó.
→ Lesson: API design phải cẩn thận từ đầu. Semantic versioning và deprecation policy quan trọng.

---

[← 34. Consensus & Coordination](./34-consensus-coordination.md) | [Trang chủ](../README.md) | [36. Interview Checklist →](./36-interview-checklist.md)
