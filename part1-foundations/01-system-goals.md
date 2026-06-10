[← Trang chủ](../README.md) | **Phần I — Nền tảng**

## 1. Ba mục tiêu của mọi hệ thống

> **TL;DR:** Mục này giải thích ba thuộc tính cốt lõi mà mọi hệ thống dữ liệu đều phải đạt được: Reliability (hoạt động đúng khi có sự cố), Scalability (đáp ứng khi tải tăng), và Maintainability (dễ vận hành và phát triển về lâu dài). Hiểu ba mục tiêu này giúp bạn đưa ra quyết định thiết kế có lý do rõ ràng thay vì đoán mò. Đây là nền tảng tư duy trước khi đi vào chi tiết kỹ thuật.

Mọi hệ thống dữ liệu — dù là website đơn giản hay hệ thống xử lý tỉ giao dịch — đều cần đạt 3 mục tiêu này.

### Reliability — Đáng tin cậy

**Là:** Hệ thống hoạt động đúng kể cả khi có sự cố.

**Phân biệt quan trọng:**
- **Fault (lỗi bộ phận):** Một server hỏng, một ổ cứng chết, một bug xảy ra
- **Failure (thất bại toàn hệ thống):** App không phục vụ được người dùng

Mục tiêu là **tolerant of faults** — thiết kế để fault KHÔNG dẫn đến failure.

**3 loại fault:**

| Loại | Ví dụ | Giải pháp |
|------|-------|-----------|
| **Hardware** | Ổ cứng hỏng (MTTF ~10 năm; 10,000 ổ → 1 cái hỏng/ngày) | RAID, dual power, redundant servers |
| **Software** | Bug nằm im hàng tháng, bùng phát khi đủ điều kiện | Testing, canary deployment, circuit breaker |
| **Human** | Nguyên nhân #1 của outage thực tế | Sandbox, rollback easy, monitoring tốt |

### Scalability — Khả năng mở rộng

**Quan trọng:** "Scalable" không phải có/không. Phải hỏi: *"Nếu tải tăng theo cách X, hệ thống phản ứng thế nào?"*

**Case study Twitter (2012):**
- Post tweet: 4,600 req/s (peak 12,000)
- Đọc home timeline: 300,000 req/s

*Vấn đề fan-out:* User bình thường có 75 followers → 1 tweet → 75 writes. Nhưng Lady Gaga có 30M followers → 1 tweet → 30M writes. Không thể ghi kịp!

**Giải pháp Twitter (hybrid):**
```
99% users → Pre-compute timeline khi post (write nhiều hơn, read nhanh)
Celebrities → Không fan-out; merge tweets khi read timeline
```

**Đo hiệu năng đúng cách — Dùng Percentiles:**

| Chỉ số | Nghĩa |
|--------|-------|
| **P50** | 50% requests nhanh hơn | Trải nghiệm "bình thường" |
| **P95** | 5% requests chậm hơn | Outliers bắt đầu ảnh hưởng |
| **P99** | 1% requests chậm hơn | Đây mới là số cần quan tâm |
| **P999** | 1/1000 chậm hơn | VIP customers bị ảnh hưởng |

*Tại sao không dùng average?* 99 request mất 10ms + 1 request mất 1000ms → average = 19.9ms (trông ổn!), nhưng 1 user đang chờ 1 giây.

**Hai hướng scale:**

```
Vertical (scale-up):   [1 server 64GB] → [1 server 128GB]   (giới hạn, đắt)
Horizontal (scale-out): [4 server 16GB] → [8 server 16GB]   (gần vô hạn, phức tạp)
```

**Elastic Scaling (Auto-scaling):**
```
Traffic thường ngày:  [Server×2]
Flash sale 11/11:     [Server×8]  ← cloud tự thêm
Sau flash sale:       [Server×2]  ← cloud tự xóa
```
→ Cloud providers tự động thêm/xóa servers theo metrics (CPU, request count).
→ **Quan trọng:** Chỉ hoạt động khi application là **stateless** — không lưu session trong RAM server.

**Stateless vs Stateful:**
```
❌ Stateful (không scale được):
   User login → session lưu trong RAM Server 1
   Load balancer gửi request sau → Server 2 → "chưa đăng nhập"!

✅ Stateless (scale được):
   User login → session lưu trong Redis (shared)
   Bất kỳ server nào cũng đọc được → thêm/xóa servers tự do
```

**Head-of-line blocking — tại sao không dùng average:**
```
Server xử lý nhiều requests đồng thời:
├─ Request 1: 10ms  ✅
├─ Request 2: 10ms  ✅
├─ Request 3: 10ms  ✅
├─ Request 4: 10ms  ✅
└─ Request 5: 1000ms  ← CHẬM, block queue!

Request 6, 7, 8... phải chờ request 5 xong
→ Họ thấy response time cao dù bản thân request đơn giản
```
→ Luôn measure latency **phía client** (end-to-end), không chỉ server-side processing time.

**Tại sao Twitter phải dùng Cách 2?**

Đây là query chạy với **Cách 1 (đọc real-time):**
```sql
SELECT tweets.*, users.*
FROM tweets
JOIN users   ON tweets.sender_id = users.id
JOIN follows ON follows.followee_id = users.id
WHERE follows.follower_id = :current_user
ORDER BY tweets.created_at DESC
LIMIT 100;
```
Chạy query này **300,000 lần/giây** → JOIN ba bảng lớn → Database bị quá tải. Đây là lý do Twitter phải pre-compute timelines.

### Maintainability — Dễ bảo trì

Thực tế: chi phí lớn nhất của phần mềm là **sau khi viết xong** — vận hành, sửa bug, thêm tính năng.

3 nguyên tắc:
1. **Operability:** Dễ monitor, deploy, debug. Có runbooks, dashboards, clear ownership.
2. **Simplicity:** Tránh complexity không cần thiết (KISS — Keep It Simple). Complexity là kẻ thù: nó làm bug khó tìm, refactor khó thực hiện, onboarding mất nhiều thời gian hơn.
3. **Evolvability:** Dễ thay đổi khi requirements thay đổi. Agile + TDD giúp evolvability — code dễ test = dễ refactor = dễ thay đổi.

**Complexity ẩn (Accidental Complexity):** Martin Fowler phân biệt:
- **Essential complexity:** Bản chất phức tạp của bài toán (không thể tránh)
- **Accidental complexity:** Phức tạp do implementation kém — dùng abstraction sai, không tách concerns, coupling chặt. **Đây là thứ cần loại bỏ.**

---

[← Trang chủ](../README.md) | [Tiếp theo: Dữ liệu được mô hình hóa như thế nào? →](./02-data-models.md)
