[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 8. Những vấn đề của Distributed Systems

> **TL;DR:** Ba vấn đề nền tảng của distributed systems là: network không đáng tin cậy (không biết request đến đích chưa), clock không đồng bộ (không so sánh timestamp giữa servers), và process pauses (GC/VM suspend có thể kéo dài nhiều giây). Mindset đúng là xem tất cả các sự cố này là BÌNH THƯỜNG — thiết kế hệ thống để chịu đựng chúng, không phải tránh chúng. Fencing token và quorum majority là hai công cụ quan trọng nhất để xây dựng hệ thống an toàn.

> **Mindset cốt lõi:** Trong distributed systems, tất cả sự cố dưới đây là BÌNH THƯỜNG — không phải exceptional.

### Network không đáng tin cậy

Khi A gửi request đến B và không nhận được response, **A không thể biết** điều gì đã xảy ra:
- Request bị drop
- B chết trước khi xử lý
- B đang xử lý nhưng chậm
- B đã xử lý và gửi response nhưng response bị drop

**Timeout** là cách thực dụng để nghi ngờ failure — nhưng timeout ngắn → false positives; timeout dài → chậm phát hiện failure thực sự. Distributed systems thường không "biết chắc node đã chết", chỉ biết node không phản hồi trong thời gian chấp nhận được.

### Clocks không đáng tin cậy

**Time-of-day clock:** Sync với NTP, **có thể nhảy về quá khứ** khi sync. Không dùng để đo khoảng thời gian!

**Monotonic clock:** Chỉ tăng, tốt để đo elapsed time. Nhưng mỗi server có clock riêng — không so sánh được giữa servers.

**Hệ quả:** Không thể dùng timestamp từ different servers để xác định thứ tự events.

**Lamport Timestamp — Thứ tự logic (không cần đồng hồ thực):**
```
Mỗi node có counter. Khi gửi event: counter++ và đính kèm.
Khi nhận event: counter = max(local, received) + 1

→ Đảm bảo: if A happened-before B → timestamp(A) < timestamp(B)
→ KHÔNG đảm bảo ngược lại: timestamp nhỏ hơn ≠ xảy ra trước
→ Không detect được concurrent events
```
Dùng khi cần một thứ tự logic đơn giản giữa events có quan hệ nhân quả. Nếu cần total order thực sự, thường phải thêm tie-breaker như `(lamport_timestamp, node_id)` hoặc dùng consensus/log replication.

**Vector Clock — Detect concurrent events:**
```
Mỗi node có counter riêng trong vector.
Node A ghi:  V = [A:1, B:0, C:0]
A gửi sang B: B nhận → V = [A:1, B:1, C:0]
B gửi sang C: C nhận → V = [A:1, B:1, C:1]

A và B ghi đồng thời (chưa sync):
  A:  [A:2, B:0]
  B:  [A:0, B:2]
  → Không so sánh được → concurrent → có thể conflict
```
Dùng trong: hệ thống Dynamo-style/Riak để phát hiện conflicts, một số hệ replicated data, distributed debugging. Lưu ý: nhiều managed databases hiện đại không expose vector clock trực tiếp cho người dùng.

| | Lamport Timestamp | Vector Clock |
|--|-----------------|-------------|
| **Phát hiện thứ tự** | ✅ Partial | ✅ Đầy đủ |
| **Phát hiện concurrent** | ❌ | ✅ |
| **Overhead** | 1 số nguyên | N số (N = số nodes) |
| **Dùng khi** | Ordering đơn giản | Cần biết có conflict không |

### Process Pauses — Vấn đề tinh tế nhất

Process có thể bị "đóng băng" không báo trước:
- **GC pause:** Java stop-the-world GC có thể mất vài giây đến vài phút
- **VM suspend:** Cloud VM bị pause khi live migration
- **OS context switch**

**Bug nguy hiểm:**
```java
// Code này có bug!
if (leaseExpiry - System.currentTimeMillis() > 10_000) {
    // ← GC pause 15 giây xảy ra ở đây!
    // Lease đã expire nhưng code không biết
    processRequest(); // ← Xử lý dù không còn là leader!
}
```

**Giải pháp — Fencing Token:**
```
Acquire lock → nhận token tăng dần (e.g., 33)
Node bị GC pause → lease expire → node khác nhận lock với token=34
Node pause resume → cố write với token=33
Storage REJECT (33 < max_seen=34)  ✅
```

### Truth và Lies trong Distributed Systems

**Một node không thể biết mình có phải leader không:**
```
Kịch bản: Node A là Leader, gửi heartbeats
Network partition → Followers không nhận được heartbeats
Followers bầu Node B làm Leader mới

Node A vẫn nghĩ mình là Leader!
→ Nếu Node A tiếp tục nhận writes → Split-brain!
→ 2 nodes đều nghĩ mình là Leader → inconsistency nghiêm trọng
```

**Giải pháp: Quorum (majority vote)**
```
1 node tin "mình là leader"      → không đủ (có thể sai)
Majority/quorum xác nhận leader X → an toàn hơn, vì hai majorities trong cùng membership sẽ giao nhau
```

**Byzantine Faults — Khi nodes nói dối:**

Phần lớn distributed systems assume **non-Byzantine**: nodes có thể chậm, crash nhưng không gửi sai data.

Byzantine fault = node gửi **sai lệch hoặc giả mạo** data.
```
Ứng dụng thực tế của Byzantine fault tolerance:
- Blockchain: nodes có thể là attackers cố ý
- Aircraft systems: hardware lỗi có thể output sai số
- Multi-party payments: không tin tưởng counterparty hoàn toàn
```

**System Model — Hệ thống được assume như thế nào:**

| Model | Network | Clock | Process |
|-------|---------|-------|---------|
| **Synchronous** | Delay có max bound | Drift có max bound | Pause có max bound |
| **Partially Synchronous** | Đôi khi vượt bound | Đôi khi drift | Đôi khi pause lâu |
| **Asynchronous** | Không bound | Không bound | Không bound |

Thực tế internet = **Partially Synchronous** → algorithms phải hoạt động đúng kể cả khi assumptions tạm thời bị vi phạm.

### Checklist: Thiết kế chịu lỗi

- [ ] Mọi network call có timeout không?
- [ ] Retry có exponential backoff không?
- [ ] Có circuit breaker cho external dependencies không?
- [ ] Idempotency key cho mutating operations không?
- [ ] Fencing token cho distributed locks không?
- [ ] Tránh phụ thuộc vào wall clock cho ordering?

---

[← Transactions](./07-transactions.md) | [Tiếp theo: Consistency & Consensus →](./09-consistency-consensus.md)
