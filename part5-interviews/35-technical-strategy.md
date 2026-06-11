[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 35. Technical Strategy

> **TL;DR:** Greenfield cho phép chọn tech stack phù hợp từ đầu nhưng dễ over-engineer (Second-System Effect). Brownfield bị giới hạn bởi legacy. Make/Buy/OSS: tự build cho core differentiator, mua SaaS cho commodity, OSS cho standard infra. Tech debt là khoản vay có lãi — phân loại để quản lý. Tách microservices chỉ khi có signal rõ ràng (deployment bottleneck, scale mismatch, data isolation).

### Greenfield vs Brownfield

| | Greenfield | Brownfield |
|-|-----------|-----------|
| Bắt đầu từ | Trang trắng | Hệ thống đang chạy |
| Cơ hội | Chọn tech stack phù hợp requirements | Tận dụng hệ thống và dữ liệu đang chạy |
| Thách thức | Không có feedback từ thực tế | Legacy constraints |
| Rủi ro | Second-system effect (over-engineer) | Không thể refactor tự do |

### Make vs Buy vs OSS

| | Make | Buy | OSS |
|-|------|-----|-----|
| Control | Cao | Thấp | Trung bình |
| Cost | Cao (engineering time) | License fees | Free (nhưng integration cost) |
| Phù hợp | Core differentiator | Commodity, SaaS | Standard infra (Kafka, Redis) |

**Rule thực dụng:**
- **Make** khi capability đó tạo lợi thế cạnh tranh hoặc yêu cầu quá đặc thù.
- **Buy** khi đó là commodity: billing, email, CRM, auth cơ bản, monitoring SaaS.
- **OSS** khi team có năng lực vận hành và công nghệ đó là hạ tầng chuẩn.

Đừng chỉ so license cost. Tổng chi phí gồm integration, vận hành, on-call, security patch, migration cost và vendor lock-in.

### Technical Debt

**Không phải mọi tech debt đều xấu:** Tech debt là khoản vay — có thể hợp lý nếu lãi suất (cost của tương lai) thấp hơn lợi ích hiện tại.

**Phân loại:**
- **Reckless:** "Không có thời gian viết đúng" → trả lãi suất cao nhất
- **Prudent:** "Ship nhanh, biết sẽ refactor sau" → có thể chấp nhận
- **Inadvertent:** Không biết là nợ → sau này mới phát hiện

**Tech Radar:** Đánh giá kỹ thuật theo 4 vòng: Adopt, Trial, Assess, Hold.

**Quản lý tech debt tốt:**
```
Debt item:
  Context: vì sao nợ này được tạo?
  Interest: nó làm chậm team thế nào?
  Risk: nếu không trả, hậu quả gì?
  Payback trigger: khi nào phải xử lý?
```

Nợ kỹ thuật nguy hiểm nhất là nợ không được ghi nhận. Nếu team biết rõ debt và có trigger trả nợ, đó là quyết định kỹ thuật có kiểm soát.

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
  → Chưa có CI/CD, monitoring, tracing/log correlation
```

**Second-System Effect (Fred Brooks):**
Khi rewrite từ đầu (Greenfield từ hệ thống legacy), engineer có xu hướng over-engineer — "lần này sẽ làm đúng hết." Kết quả: hệ thống phức tạp hơn, chậm hơn, tốn hơn dự kiến.

Giải pháp: Strangler Fig — migrate dần, not big bang rewrite.

**Hyrum's Law:**
Với đủ người dùng một API, mọi observable behavior (kể cả undocumented và accidental) sẽ có người phụ thuộc vào.
→ Implication: Không thể thay đổi "minor" behaviors mà không break ai đó.
→ Lesson: API design phải cẩn thận từ đầu. Semantic versioning và deprecation policy quan trọng.

### Checklist strategy

1. Quyết định này tối ưu cho business goal nào: speed, cost, reliability, compliance?
2. Team có đủ skill vận hành công nghệ này không?
3. Nếu chọn sai, rollback/migration khó đến mức nào?
4. Đây là core differentiator hay commodity?
5. Nợ kỹ thuật tạo ra có owner và payback trigger không?

---

[← 34. Consensus & Coordination](./34-consensus-coordination.md) | [Trang chủ](../README.md) | [36. Interview Checklist →](./36-interview-checklist.md)
