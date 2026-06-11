[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 12. Nhất quán: Consistency Models thực chiến

> **TL;DR:** Có ba nhóm consistency thường gặp: Strong/Linearizable (read sau write đã commit phải thấy dữ liệu mới), Eventual (tạm stale nhưng sẽ hội tụ nếu replication chạy ổn) và Weak (ít hoặc không có cam kết rõ về read sẽ thấy gì). Việc chọn mức nào phụ thuộc vào business requirement — tiền, inventory, lock cần chặt; feed, like/view count thường chấp nhận stale. CAP Theorem cho thấy khi có partition, buộc phải chọn giữa Consistency và Availability cho từng operation.

> CAP Theorem, PACELC, Linearizability chi tiết → [Phần 9](../part2-distributed/09-consistency-consensus.md). Phần này tập trung vào **khi nào chọn consistency level nào** trong thiết kế thực tế.

### Ba mức Consistency

**Strong Consistency (Linearizable):** Sau khi write hoàn thành, mọi read bắt đầu sau đó phải thấy giá trị mới, như thể hệ thống chỉ có một bản sao dữ liệu.
- Phù hợp: ngân hàng, inventory check trước payment, leader election
- Cost: latency tăng (phải đợi quorum ACK), availability giảm khi partition

**Eventual Consistency:** Tạm thời có data lệch giữa nodes; nếu không có update mới và replication tiếp tục chạy, các bản sao sẽ hội tụ về cùng giá trị.
- Phù hợp: mạng xã hội, feed, like/view counts, shopping cart
- Ví dụ: đổi avatar Facebook → bạn bè thấy avatar cũ vài giây — chấp nhận được

**Weak Consistency:** Không đảm bảo rõ ràng rằng read sẽ thấy write nào, hoặc thứ tự update nào.
- Phù hợp: telemetry, presence indicator, số liệu thống kê xấp xỉ

Ngoài ba nhóm lớn này còn có các mức thực dụng hơn:
- **Read-your-writes:** user đọc lại dữ liệu mình vừa ghi thì phải thấy bản mới.
- **Monotonic reads:** một user đã thấy version mới thì các lần đọc sau không được quay về version cũ hơn.
- **Consistent prefix:** nếu B phụ thuộc A, người đọc không được thấy B trước A.

### Các lỗi người dùng thật sự nhìn thấy

Consistency bug thường không hiện ra như exception, mà hiện ra như trải nghiệm "sao hệ thống kỳ vậy?".

```
Read-your-writes bị vi phạm:
  User đổi avatar thành ảnh mới
  Reload profile lại thấy ảnh cũ

Monotonic reads bị vi phạm:
  Lần đọc 1 thấy comment mới
  Lần đọc 2 lại không thấy comment đó

Consistent prefix bị vi phạm:
  Người đọc thấy "Câu trả lời" trước khi thấy "Câu hỏi"
```

Các lỗi này không nghiêm trọng như mất tiền, nhưng làm user mất niềm tin nếu xuất hiện ở flow quan trọng.

### Chọn Consistency level nào?

| Use case | Consistency cần | Lý do |
|---------|-----------------|-------|
| Chuyển tiền, ghi nợ tài khoản | **Strong** | Mất/nhân đôi tiền = thảm họa |
| Inventory check trước checkout | **Strong** | Oversell → hủy đơn → mất trust |
| Hiển thị số like, view | **Eventual** | Lệch vài giây không ai để ý |
| Social media feed, timeline | **Eventual** | Delay vài giây chấp nhận được |
| Shopping cart (add/remove item) | **Eventual + Merge** | Mất item = bad UX → dùng CRDT merge |
| Game leaderboard | **Eventual/Strong tùy giải thưởng** | Bảng vui có thể stale; giải có tiền thưởng cần chặt hơn |
| Distributed lock | **Strong (Linearizable)** | Hai processes cùng có lock = data corruption |

### Ví dụ thực tế — Hai kho hàng kết nối chậm

Sản phẩm tồn kho 10 đơn vị, hai kho hàng sync qua đường mạng không ổn định:
- **Chọn CP:** Khi mạng chậm → một kho ngừng nhận đơn → không bán vượt tồn kho, nhưng giảm availability
- **Chọn AP:** Cả hai kho vẫn bán → có thể oversell → phải xử lý hoàn trả, ảnh hưởng UX

*Quyết định phụ thuộc business:* Hàng vật lý khan hiếm → chọn CP. Hàng digital (ebook, voucher) có thể tái tạo → chọn AP.

**Replication và Consistency:** Synchronous replication giúp giảm nguy cơ mất dữ liệu và stale read, nhưng không tự động đảm bảo linearizability nếu read vẫn đi vào replica cũ hoặc failover xử lý sai. Asynchronous replication thường dẫn đến eventual consistency, latency thấp hơn nhưng có replication lag. Quorum `W + R > N` giúp tăng khả năng đọc thấy version mới trong hệ thống quorum, nhưng vẫn cần version resolution đúng — xem [Phần 5](../part2-distributed/05-replication.md).

### Checklist khi chọn consistency

1. Nếu user đọc lại ngay sau khi ghi, có bắt buộc thấy dữ liệu mới không?
2. Nếu dữ liệu stale 5 giây, hậu quả là khó chịu hay sai tiền/sai hàng?
3. Có conflict khi hai nơi cùng ghi không, và merge thế nào?
4. Khi network partition, nên từ chối request hay chấp nhận stale data?
5. Consistency cần mạnh cho toàn hệ thống hay chỉ vài operation quan trọng?

---

[← 11. Chỉ số nền tảng](./11-metrics-architecture.md) | [13. Cơ sở dữ liệu →](./13-database-selection.md)
