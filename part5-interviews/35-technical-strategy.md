[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 35. Technical Strategy

> **TL;DR:** Technical strategy là chọn hướng kỹ thuật phục vụ mục tiêu business trong constraint thật: team, thời gian, cost, risk, compliance và legacy. Greenfield dễ over-engineer vì thiếu feedback thực tế; brownfield khó vì constraint đang chạy. Make/Buy/OSS phải tính total cost, không chỉ license. Tech debt không phải lúc nào cũng xấu, nhưng debt không owner và không payback trigger sẽ tích lũy lãi rất nhanh.

Strategy khác tactical decision:

- Tactical: dùng Redis TTL bao lâu?
- Strategy: cache có phải capability core không, team có vận hành được không, nếu sai có rollback không?

### 1. Greenfield vs Brownfield

| | Greenfield | Brownfield |
|-|------------|------------|
| Bắt đầu từ | Hệ mới | Hệ đang chạy |
| Lợi thế | Ít legacy constraint | Có data/user/feedback thật |
| Rủi ro | Over-engineer, chọn sai vì chưa học đủ | Migration rủi ro, constraint cũ |
| Cách tiếp cận | Ship nhỏ, validate nhanh | Strangler, incremental migration |

Greenfield không có nghĩa được xây kiến trúc lớn ngay từ đầu. Thiếu feedback thật là rủi ro lớn.

Brownfield không có nghĩa chỉ vá lỗi. Nhưng thay đổi phải tôn trọng production, data migration và user đang dùng.

### 2. Make vs Buy vs OSS

| | Make | Buy | OSS |
|-|------|-----|-----|
| Control | Cao | Thấp hơn | Trung bình |
| Time to market | Chậm hơn | Nhanh hơn | Trung bình |
| Cost | Engineering + maintenance | License + integration | Integration + ops + security |
| Hợp khi | Core differentiator | Commodity capability | Standard infra team vận hành được |

Ví dụ:

- Build recommendation engine nếu đó là core differentiator.
- Buy email/SMS/payment/auth nếu đó là commodity và provider đáp ứng requirement.
- Dùng OSS như PostgreSQL/Redis/Kafka nếu team có năng lực vận hành hoặc dùng managed version.

Total cost gồm:

- license,
- integration,
- migration,
- operations,
- on-call,
- security patch,
- compliance,
- vendor lock-in,
- exit cost.

### 3. Core vs Context

Hỏi:

```
Capability này có làm sản phẩm khác biệt không?
Hay chỉ là thứ phải có để vận hành?
```

Core differentiator đáng đầu tư build sâu. Commodity nên mua hoặc dùng managed service nếu phù hợp.

Sai lầm thường gặp:

- Tự build billing/email/auth vì "không khó".
- Mua SaaS cho capability cốt lõi rồi bị khóa vào workflow của vendor.
- Dùng OSS nhưng không tính on-call/upgrade/security.

### 4. Technical debt

Tech debt là quyết định trade-off hiện tại đổi lấy chi phí tương lai.

Không phải debt nào cũng xấu. Debt xấu là debt:

- không ai biết,
- không có owner,
- không có trigger trả,
- làm chậm mọi thay đổi,
- tăng risk production.

Ghi debt item:

```text
Debt: Order service vẫn đọc trực tiếp bảng inventory.
Context: cần ship MVP nhanh.
Interest: mỗi thay đổi inventory phải regression order.
Risk: khó tách service, cross-team coupling.
Payback trigger: khi inventory team có roadmap riêng hoặc traffic checkout > X.
Owner: team commerce.
```

### 5. Tech radar

Tech radar giúp quản lý adoption công nghệ.

| Ring | Nghĩa |
|------|------|
| **Adopt** | Dùng rộng, team tự tin |
| **Trial** | Dùng trong project có kiểm soát |
| **Assess** | Đang nghiên cứu |
| **Hold** | Tránh dùng mới |

Mục tiêu là tránh mỗi team tự chọn một stack tùy hứng, nhưng vẫn cho phép học công nghệ mới có kiểm soát.

### 6. Khi nào tách microservices?

Signal tốt:

- Deployment bottleneck giữa nhiều team.
- Scale mismatch rõ.
- Data/security boundary rõ.
- SLA/fault domain khác nhau.
- Domain boundary đã ổn định.

Signal kém:

- "Sau này sẽ scale".
- "Microservices hiện đại hơn".
- "Mỗi bảng một service".
- Team chưa có CI/CD/observability.

Nếu chưa chắc, modular monolith thường là bước an toàn hơn.

### 7. Migration strategy

Big-bang rewrite hiếm khi là lựa chọn an toàn.

Strangler approach:

```
Legacy system
  -> route một flow nhỏ sang system mới
  -> validate
  -> mở rộng dần
  -> retire phần cũ
```

Migration cần:

- rollback,
- data sync strategy,
- dual-write hoặc CDC nếu cần,
- reconciliation,
- user impact plan,
- owner rõ.

### 8. Hyrum's Law

Khi API có đủ người dùng, sẽ có người phụ thuộc vào behavior quan sát được, kể cả behavior không document.

Implication:

- API change phải cẩn thận.
- Log/field/status code/order response có thể trở thành contract ngầm.
- Deprecation và compatibility quan trọng.
- Public API cần versioning policy rõ.

### Strategy checklist

- [ ] Quyết định này phục vụ business goal nào?
- [ ] Đây là core differentiator hay commodity?
- [ ] Team có vận hành được không?
- [ ] Nếu chọn sai, rollback/migration khó thế nào?
- [ ] TCO gồm những gì?
- [ ] Security/compliance constraint là gì?
- [ ] Debt tạo ra có owner và payback trigger không?
- [ ] Có cách validate bằng pilot/canary không?
- [ ] Khi nào cần review lại quyết định?

### Kết luận

Technical strategy tốt thường chọn ít thứ hơn nhưng vận hành tốt hơn. Đừng tối ưu cho diagram; tối ưu cho business outcome, team capacity và khả năng thay đổi khi học thêm từ production.

---

[← 34. Consensus & Coordination](./34-consensus-coordination.md) | [36. Interview Checklist →](./36-interview-checklist.md)
