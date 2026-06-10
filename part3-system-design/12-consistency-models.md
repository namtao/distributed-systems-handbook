[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 12. Nhất quán: Consistency Models thực chiến

> **TL;DR:** Có ba mức consistency chính: Strong (đảm bảo đọc thấy write mới nhất ngay lập tức), Eventual (cuối cùng hội tụ, chấp nhận stale tạm thời) và Weak (không có đảm bảo gì). Việc chọn mức nào phụ thuộc hoàn toàn vào business requirement — ngân hàng cần Strong, mạng xã hội chấp nhận Eventual. CAP Theorem cho thấy khi có partition, buộc phải chọn giữa Consistency và Availability.

> CAP Theorem, PACELC, Linearizability chi tiết → [Phần 9](../part2-distributed/09-consistency-consensus.md). Phần này tập trung vào **khi nào chọn consistency level nào** trong thiết kế thực tế.

### Ba mức Consistency

**Strong Consistency (Linearizable):** Sau khi write hoàn thành, mọi read sau đó thấy giá trị mới — không ngoại lệ.
- Phù hợp: ngân hàng, inventory check trước payment, leader election
- Cost: latency tăng (phải đợi quorum ACK), availability giảm khi partition

**Eventual Consistency:** Tạm thời có data lệch giữa nodes; sau một khoảng thời gian hội tụ về nhau.
- Phù hợp: mạng xã hội, feed, like/view counts, shopping cart
- Ví dụ: đổi avatar Facebook → bạn bè thấy avatar cũ vài giây — chấp nhận được

**Weak Consistency:** Không đảm bảo thứ tự hay thời gian sync.
- Phù hợp: game leaderboard, telemetry, số liệu thống kê xấp xỉ

### Chọn Consistency level nào?

| Use case | Consistency cần | Lý do |
|---------|-----------------|-------|
| Chuyển tiền, ghi nợ tài khoản | **Strong** | Mất/nhân đôi tiền = thảm họa |
| Inventory check trước checkout | **Strong** | Oversell → hủy đơn → mất trust |
| Hiển thị số like, view | **Eventual** | Lệch vài giây không ai để ý |
| Social media feed, timeline | **Eventual** | Delay vài giây chấp nhận được |
| Shopping cart (add/remove item) | **Eventual + Merge** | Mất item = bad UX → dùng CRDT merge |
| Game leaderboard | **Weak** | Stale 5s ổn |
| Distributed lock | **Strong (Linearizable)** | Hai processes cùng có lock = data corruption |

### Ví dụ thực tế — Hai kho hàng kết nối chậm

Sản phẩm tồn kho 10 đơn vị, hai kho hàng sync qua đường mạng không ổn định:
- **Chọn CP:** Khi mạng chậm → một kho ngừng nhận đơn → không bán vượt tồn kho, nhưng giảm availability
- **Chọn AP:** Cả hai kho vẫn bán → có thể oversell → phải xử lý hoàn trả, ảnh hưởng UX

*Quyết định phụ thuộc business:* Hàng vật lý khan hiếm → chọn CP. Hàng digital (ebook, voucher) có thể tái tạo → chọn AP.

**Replication và Consistency:** Synchronous replication → strong consistency (latency cao); Asynchronous → eventual consistency (latency thấp, risk mất data nếu leader crash). Quorum: W + R > N giúp giảm xác suất stale read trong hệ thống quorum — xem [Phần 5](../part2-distributed/05-replication.md).

---

[← 11. Chỉ số nền tảng](./11-metrics-architecture.md) | [13. Cơ sở dữ liệu →](./13-database-selection.md)
