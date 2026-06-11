[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 12. Nhất quán: Consistency Models thực chiến

> **TL;DR:** Trong system design, consistency không phải lựa chọn toàn hệ thống một lần duy nhất. Mỗi operation có yêu cầu khác nhau: tiền, inventory, lock và permission thường cần consistency mạnh; feed, like, view count và notification thường chấp nhận eventual consistency. Câu hỏi quan trọng là: nếu user thấy dữ liệu stale vài giây, hậu quả là khó chịu hay sai nghiệp vụ nghiêm trọng?

Lý thuyết CAP, PACELC và consensus nằm ở [Phần 9](../part2-distributed/09-consistency-consensus.md). Mục này tập trung vào cách chọn consistency trong bài system design.

### Ba nhóm thực dụng

| Nhóm | Nghĩa | Hợp khi | Đánh đổi |
|------|------|---------|----------|
| **Strong / Linearizable** | Read sau write đã hoàn thành phải thấy write mới | tiền, inventory, lock, unique constraint | latency cao hơn, availability giảm khi partition |
| **Eventual** | Replica có thể lệch tạm thời nhưng sẽ hội tụ nếu hệ ổn định | feed, like, comment count, search index | user có thể thấy stale data |
| **Weak / Best-effort** | Ít cam kết về read sẽ thấy gì | telemetry, presence, approximate analytics | dễ mất/update lệch nếu không chấp nhận được |

Không nên nói "database này strong" hoặc "service này eventual" quá chung. Một hệ thống có thể dùng strong consistency cho checkout, nhưng eventual consistency cho recommendation.

### Các guarantee user thật sự cảm nhận

**Read-your-writes**

```
User đổi avatar
Reload profile
Phải thấy avatar mới
```

Cách làm:

- Đọc từ leader sau khi user vừa write.
- Gắn session/version token.
- Route user tới replica đã bắt kịp version đó.

**Monotonic reads**

```
Lần 1 thấy comment mới
Lần 2 không được quay lại trạng thái chưa có comment
```

Cách làm:

- Sticky session tới replica.
- Track version/LSN đã thấy.

**Consistent prefix**

```
Nếu message B là câu trả lời cho message A,
người đọc không nên thấy B trước A.
```

Cách làm:

- Ghi dữ liệu có quan hệ nhân quả vào cùng partition/log.
- Dùng causal metadata nếu cần.

### Decision table

| Use case | Consistency gợi ý | Vì sao |
|----------|-------------------|--------|
| Chuyển tiền | Strong + audit/reconciliation | Sai tiền không chấp nhận được |
| Payment charge | Strong cho idempotency/order state | Tránh double charge |
| Inventory trước checkout | Strong hoặc reservation rõ ràng | Tránh oversell nếu hàng khan hiếm |
| Unique username/email | Strong/linearizable constraint | Hai user không được có cùng key |
| Distributed lock | Linearizable + fencing token | Hai holder cùng lúc gây corruption |
| Social feed | Eventual | Delay vài giây thường chấp nhận được |
| Like/view count | Eventual hoặc approximate | Sai lệch tạm thời ít ảnh hưởng |
| Notification | At-least-once + dedupe | Gửi chậm tốt hơn mất, nhưng tránh trùng quá nhiều |
| Search index | Eventual | Index lag vài giây thường chấp nhận được |
| Analytics dashboard | Batch/eventual | Số liệu có thể có watermark/lag |

### Ví dụ: Inventory

Sản phẩm còn 10 cái. Hai region cùng nhận order.

**Chọn consistency mạnh**

```
Mọi order phải reserve inventory qua một source of truth/quorum.
Nếu partition, region không đủ quyền sẽ từ chối checkout.
```

Được: khó oversell.

Mất: availability/latency thấp hơn khi region xa hoặc network lỗi.

**Chọn eventual + compensation**

```
Mỗi region nhận order local.
Sau đó reconcile inventory.
Nếu oversell, hủy/đền/bù đơn.
```

Được: availability cao.

Mất: phải xử lý oversell, ảnh hưởng trust nếu hàng khan hiếm.

Quyết định phụ thuộc business. Vé máy bay ghế cuối khác ebook tải vô hạn.

### Ví dụ: Feed và Like Count

Feed thường không cần linearizable.

```
User A đăng post
Follower B thấy sau 1-3 giây
Like count từ 100 -> 104 -> 103 rồi ổn định
```

Nếu UX chấp nhận được, eventual consistency giúp giảm latency, giảm coordination và scale tốt hơn. Nhưng với action của chính user, read-your-writes vẫn thường cần: user vừa post thì phải thấy post của mình.

### Replication mode ảnh hưởng consistency

| Cách đọc/ghi | Hệ quả |
|--------------|-------|
| Read từ leader | Fresh hơn, nhưng tải leader cao |
| Read từ async replica | Scale read, nhưng có lag |
| Synchronous replication | Giảm nguy cơ mất write, tăng latency |
| Quorum read/write | Có overlap nếu cấu hình đúng, nhưng vẫn cần version resolution |
| Cache trước DB | Có thể stale nếu invalidation không chặt |

Quorum `W + R > N` chỉ là điều kiện overlap. Nó không tự đảm bảo correctness nếu conflict resolution, sloppy quorum hoặc stale replica được xử lý sai.

### Pattern chọn consistency theo operation

1. Liệt kê các operation quan trọng.
2. Với mỗi operation, hỏi stale data gây hậu quả gì.
3. Xác định invariant bắt buộc.
4. Chọn source of truth.
5. Chọn read path/write path.
6. Thiết kế fallback khi partition/downstream lỗi.

Ví dụ:

| Operation | Có thể stale? | Chọn |
|-----------|---------------|------|
| `GET /feed` | Có | eventual/cache |
| `POST /orders` | Không với inventory/payment | strong transaction/reservation |
| `GET /orders/{id}` ngay sau khi tạo | Không với chính user | read-your-writes |
| `GET /analytics/daily-sales` | Có lag | batch/OLAP |

### Checklist

- [ ] Operation nào thật sự cần strong consistency?
- [ ] Operation nào chỉ cần read-your-writes?
- [ ] Nếu stale 5 giây thì hậu quả là gì?
- [ ] Nếu conflict xảy ra, merge được không?
- [ ] Khi partition, nên reject request hay accept rồi reconcile?
- [ ] Cache/replica có thể trả stale data ở flow quan trọng không?
- [ ] Có metric đo replication lag/cache stale/consumer lag không?

### Kết luận

Consistency là quyết định theo từng operation. Strong consistency bảo vệ correctness nhưng tốn latency/availability. Eventual consistency giúp scale và giảm coordination nhưng đòi hỏi UX, merge và reconciliation rõ ràng.

---

[← 11. Chỉ số nền tảng](./11-metrics-architecture.md) | [13. Cơ sở dữ liệu →](./13-database-selection.md)
