[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 8. Những vấn đề của Distributed Systems

> **TL;DR:** Distributed systems khó vì network không đáng tin, clock không đồng bộ tuyệt đối, process có thể pause lâu, và một node không thể tự biết toàn cảnh hệ thống. Timeout chỉ cho ta nghi ngờ, không cho ta sự thật tuyệt đối. Timestamp giữa máy khác nhau không đủ để quyết định thứ tự event. Distributed lock cần fencing token nếu lock bảo vệ tài nguyên bên ngoài. Thiết kế đúng phải giả định các lỗi này là bình thường.

Trên một máy, function call hoặc thành công hoặc throw exception tương đối rõ. Qua network, mọi thứ mơ hồ hơn.

Khi node A gọi node B và không nhận được response, A không biết:

- Request chưa tới B.
- Request đã tới nhưng B chết trước khi xử lý.
- B xử lý xong nhưng response bị mất.
- B vẫn đang xử lý rất chậm.
- Network chỉ đang delay.

Đây là nguồn gốc của nhiều bug distributed systems.

### 1. Network không đáng tin

Network có thể:

- Drop packet.
- Delay packet rất lâu.
- Reorder packet.
- Duplicate packet.
- Tạo partition: nhóm node này không nói chuyện được với nhóm node kia.

**Timeout** là cách thực dụng để nghi ngờ failure.

```
A -> B: request
A chờ 2 giây
A timeout
```

Nhưng timeout không chứng minh B đã chết. Nó chỉ nói rằng A không nhận được phản hồi trong ngưỡng đã chọn.

Đánh đổi:

| Timeout | Hệ quả |
|---------|--------|
| Quá ngắn | False positive nhiều: node chậm bị coi là chết |
| Quá dài | Phát hiện lỗi thật chậm, user phải chờ lâu |

Rule thực tế:

- Mọi network call phải có timeout.
- Retry phải có backoff và jitter.
- Mutating request cần idempotency key hoặc deduplication.
- Không coi timeout là bằng chứng operation chưa xảy ra.

### 2. Clock không đáng tin

Có hai loại clock cần phân biệt.

| Loại clock | Dùng để | Không nên dùng để |
|------------|---------|-------------------|
| **Wall clock / time-of-day** | Hiển thị thời gian, timestamp log | Đo duration chính xác, quyết định ordering giữa servers |
| **Monotonic clock** | Đo elapsed time trên cùng process/máy | So sánh timestamp giữa nhiều máy |

Wall clock có thể bị chỉnh bởi NTP, leap second, admin, VM restore. Nó có thể nhảy về trước hoặc về sau.

Monotonic clock chỉ tăng trong phạm vi máy/process, nên tốt cho timeout/duration, nhưng không tạo global order giữa servers.

### Timestamp không đủ để ordering

Nếu hai server ghi:

```
Server A: write X at 10:00:00.100
Server B: write Y at 10:00:00.090
```

Không thể chắc chắn Y xảy ra trước X chỉ vì timestamp nhỏ hơn. Clock hai server có thể lệch.

Vì vậy, dùng timestamp để resolve conflict kiểu Last Write Wins có thể mất update nếu clock lệch hoặc concurrent write xảy ra.

### Lamport Timestamp

Lamport timestamp tạo thứ tự logic dựa trên quan hệ nhân quả.

```
Mỗi node có counter.
Khi gửi event: counter += 1, gửi kèm counter.
Khi nhận event: counter = max(local, received) + 1.
```

Đảm bảo:

```
Nếu A happened-before B
thì lamport(A) < lamport(B)
```

Nhưng chiều ngược lại không đúng: timestamp nhỏ hơn không nhất thiết nghĩa là xảy ra trước. Lamport timestamp cũng không tự phát hiện concurrent events.

Nếu cần total order, có thể thêm tie-breaker như `(lamport_time, node_id)`, nhưng đó là thứ tự nhân tạo, không phải bằng chứng thời gian thật.

### Vector Clock

Vector clock giữ counter riêng cho từng node, giúp phát hiện event concurrent.

```
A ghi: [A:1, B:0]
B ghi đồng thời: [A:0, B:1]

Không vector nào dominates vector kia
-> hai write concurrent
-> cần merge hoặc conflict resolution
```

| | Lamport timestamp | Vector clock |
|-|-------------------|--------------|
| Biết happened-before | Có, một chiều | Có |
| Phát hiện concurrent | Không | Có |
| Metadata | Nhỏ | Tăng theo số node/actor |
| Dùng khi | Ordering logic đơn giản | Conflict detection |

Vector clock hữu ích trong hệ Dynamo-style, replicated data và debugging, nhưng nhiều managed database không expose trực tiếp cho application.

### 3. Process pause

Process có thể dừng lâu mà không chết:

- GC stop-the-world.
- VM suspend/live migration.
- CPU starvation.
- Page fault hoặc I/O stall.
- Container bị throttle.

Bug kinh điển:

```java
if (leaseStillValid()) {
    // GC pause 30 giây xảy ra ở đây
    writeToStorage();
}
```

Process nghĩ lease vẫn còn, nhưng trong lúc pause, lease đã hết hạn và node khác đã nhận lease mới.

### Fencing Token

Distributed lock chỉ an toàn nếu tài nguyên được bảo vệ biết từ chối holder cũ.

```
Node A acquire lock -> token = 33
Node A pause lâu
Lease của A hết hạn
Node B acquire lock -> token = 34

Node A resume, cố write với token 33
Storage thấy 33 < 34 -> reject
```

Fencing token phải tăng đơn điệu và được kiểm tra bởi hệ thống nhận write. Nếu chỉ có lock service nhưng storage không kiểm tra token, pause vẫn có thể gây stale owner write.

### 4. Một node không biết sự thật toàn cục

Một node có thể nghĩ mình là leader, nhưng phần còn lại của cluster đã bầu leader mới.

```
Node A là leader
Network partition
Majority không thấy A -> bầu Node B làm leader
A vẫn chưa biết mình đã mất quyền
```

Nếu A tiếp tục nhận write, có thể split-brain.

Cách giảm:

- Leader phải giữ quorum/lease hợp lệ.
- Write quan trọng cần đi qua majority hoặc storage có fencing.
- Dùng consensus cho membership/leadership quan trọng.

### Quorum và Majority

Quorum majority hữu ích vì hai majority trong cùng một membership luôn giao nhau.

```
Cluster 5 node
Majority = 3

Hai nhóm 3 node bất kỳ luôn có ít nhất 1 node chung
```

Điều này giúp ngăn hai leader cùng được majority trong cùng term/configuration. Nhưng quorum không tự giải quyết mọi vấn đề: membership change, stale lease, clock và disk persistence vẫn phải được thiết kế đúng.

### Byzantine Faults

Phần lớn hệ thống backend thông thường giả định **non-Byzantine faults**: node có thể crash, chậm, mất network, nhưng không cố tình nói dối.

Byzantine fault nghĩa là node có thể gửi thông tin sai, giả mạo hoặc độc hại.

```
Node A nói với B: value = 1
Node A nói với C: value = 2
```

BFT cần thuật toán và giả định khác, thường xuất hiện trong blockchain, hệ thống nhiều bên không tin nhau, hoặc hệ thống safety-critical. Không nên dùng BFT nếu threat model không cần, vì complexity và overhead cao.

### System Model

Thuật toán distributed luôn dựa trên giả định về network, clock và process.

| Model | Network delay | Clock | Process pause |
|-------|---------------|-------|---------------|
| **Synchronous** | Có upper bound biết trước | Bound rõ | Bound rõ |
| **Asynchronous** | Không có bound | Không tin clock | Không có bound |
| **Partially synchronous** | Có giai đoạn ổn định nhưng không luôn đúng | Bound có thể tạm vi phạm | Có thể pause lâu |

Internet/cloud thực tế thường gần với partially synchronous: phần lớn thời gian ổn, nhưng vẫn có giai đoạn delay/pause bất thường.

### Checklist thiết kế chịu lỗi

- [ ] Mọi network call có timeout không?
- [ ] Retry có backoff, jitter và max retry không?
- [ ] Mutating operation có idempotency key không?
- [ ] Có phân biệt timeout với failure chắc chắn không?
- [ ] Có dùng monotonic clock cho duration/timeout không?
- [ ] Có tránh wall-clock timestamp cho ordering quan trọng không?
- [ ] Distributed lock có fencing token không?
- [ ] Leader/action quan trọng có cần quorum không?
- [ ] Có plan cho partial failure thay vì chỉ all-or-nothing không?

### Kết luận

Distributed systems không khó vì syntax hay framework. Nó khó vì không có node nào nhìn thấy toàn bộ sự thật tại cùng một thời điểm. Thiết kế tốt là thiết kế không cần tin tuyệt đối vào network, clock, lease hoặc cảm giác "node này chắc vẫn đang sống".

---

[← 7. Transactions & Isolation](./07-transactions.md) | [9. Consistency & Consensus →](./09-consistency-consensus.md)
