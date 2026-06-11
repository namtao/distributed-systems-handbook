[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 5. Replication — Sao chép dữ liệu

> **TL;DR:** Replication giữ nhiều bản sao dữ liệu trên nhiều nodes để giảm latency, tăng availability và read throughput. Ba mô hình chính là single-leader (phổ biến nhất), multi-leader (cho multi-datacenter), và leaderless (Dynamo-style). Replication lag là nguồn gốc của nhiều vấn đề stale read. Conflict resolution trong multi-leader/leaderless cần chiến lược rõ ràng: LWW, merge, hoặc CRDT.

**Tại sao cần:** Giảm latency (replica gần user), tăng availability (node chết thì node khác phục vụ), tăng read throughput. Đổi lại, hệ thống phải xử lý replication lag, failover, và conflict khi nhiều nơi có thể ghi.

### Single-Leader Replication (Phổ biến nhất)

```
Client (write) → [Leader] → [WAL/Log] → Follower 1
                                       → Follower 2
Client (read)  → bất kỳ node nào
```

**Sync vs Async:**

| | Synchronous | Asynchronous |
|-|------------|-------------|
| **Durability** | ✅ Cao (≥2 nodes có data) | Thấp (có thể mất data nếu leader crash) |
| **Availability** | Thấp (follower chậm → write block) | ✅ Cao |
| **Latency** | Cao | ✅ Thấp |
| **Thực tế** | Semi-sync: 1 follower sync, còn lại async | Phổ biến hơn |

### Vấn đề của Replication Lag

Async replication → followers có thể chậm vài giây. 3 vấn đề:

**1. Reading Your Own Writes**
```
User thay đổi avatar → ghi vào Leader
User reload trang → đọc từ Follower (chưa sync) → thấy avatar cũ!
```
*Fix:* Nếu user vừa sửa data của mình → đọc từ Leader trong vài giây.

**2. Monotonic Reads**
```
Read 1 từ Follower A: thấy comment (đã sync) ✅
Read 2 từ Follower B: không thấy comment (chưa sync) ✗
→ "Time travel ngược" — thấy data cũ hơn lần trước!
```
*Fix:* Route cùng một user đến cùng replica trong một khoảng thời gian (hash user_id → replica), hoặc dùng session token/version để tránh đọc lùi.

**3. Consistent Prefix Reads**
```
Write "Câu hỏi?" → Shard 1
Write "Câu trả lời!" → Shard 2

Shard 2 sync trước → người đọc thấy câu trả lời TRƯỚC câu hỏi!
```
*Fix:* Causally related writes vào cùng shard.

### Multi-Leader Replication

**Vấn đề của single-leader:** Tất cả writes phải đi qua 1 datacenter → latency cao cho users xa.

**Multi-leader:** Mỗi datacenter có 1 leader, leaders sync với nhau.
```
DC Mỹ: [Leader US] ←sync→ [Leader VN] :DC Việt Nam
```

**Vấn đề nghiêm trọng: Write Conflicts**
```
User A (ở Mỹ) sửa title: "A" → "B" (ghi vào Leader US)
User B (ở VN) sửa cùng lúc: "A" → "C" (ghi vào Leader VN)
Cả hai thành công! Sau khi sync: conflict — "B" hay "C"???
```

*Giải pháp:* Last Write Wins (có thể mất data), merge (Google Docs), CRDT (tự merge).

### Leaderless Replication (Dynamo-style — Cassandra, DynamoDB)

**Không có leader** — mọi node đều nhận writes.

**Quorum:**
```
n = tổng replicas
w = số nodes phải ACK write
r = số nodes phải respond read

Điều kiện thường dùng: w + r > n

Ví dụ n=3, w=2, r=2:
→ Tập write nodes và read nodes LUÔN có ít nhất 1 node chung
→ Read có cơ hội thấy version mới nhất từ node chung
```

Điểm cần cẩn thận: `w + r > n` chỉ là điều kiện quorum overlap. Để read thật sự trả về dữ liệu mới nhất, hệ thống còn phải đọc version/timestamp/vector clock từ các replicas, chọn version mới nhất đúng cách, và không dùng sloppy quorum làm mất overlap với "home replicas". Concurrent writes vẫn có thể tạo conflict cần resolve.

**Read repair:** Khi read, nếu phát hiện node có data cũ → tự động ghi lại version mới.

**Anti-entropy process:** Background process so sánh data giữa replicas và copy missing data.

**Gossip Protocol — Cách nodes trao đổi thông tin trong cluster:**
```
Mỗi node định kỳ (mỗi 1 giây) chọn ngẫu nhiên 1-3 nodes khác
→ "Thì thầm" trạng thái: "Tôi alive, version=42, node X có vẻ down từ 5s trước"

Sau O(log N) rounds → toàn bộ cluster biết thông tin
  10 nodes   → ~3-4 rounds
  1000 nodes → ~10 rounds
```

**Đặc điểm:**
- **Fault tolerant:** Không cần coordinator — node chết không block cluster
- **Scalable:** Mỗi node chỉ nói chuyện với vài nodes → không O(N²) messages
- **Eventual:** Không đảm bảo instant consistency; nếu không có writes mới và anti-entropy/read repair chạy thành công, các replicas sẽ dần hội tụ

**Dùng trong:** Cassandra (cluster membership, failure detection), Redis Cluster (node discovery), Consul (service catalog), Bitcoin (transaction broadcast).

**Sloppy Quorum và Hinted Handoff:**
```
Network partition → một số nodes không reach được

Sloppy Quorum: vẫn accept writes vào các nodes CÒN REACH ĐƯỢC
(dù không phải "home nodes" cho key đó)

Ví dụ với n=3, w=2:
  Nodes [A, B, C] chịu trách nhiệm key "user:1"
  C không reach được → write vào [A, B, D] (D là "emergency node")
  → Hinted handoff: D lưu hint "data này thuộc về C"
  → Khi C online lại → D chuyển data về C
```
→ Tăng write availability (vẫn write được khi có node failure)
→ Trade-off: w+r > n không còn đảm bảo thấy data mới nhất (vì D không phải "home node")

**Multi-Leader Conflict Resolution (Chi tiết):**

*Last Write Wins (LWW):*
```
User A write "B" lúc 10:00:00.001
User B write "C" lúc 10:00:00.002
→ LWW giữ "C" (timestamp cao hơn)
→ User A's write bị mất!
```
→ Dùng khi mất data chấp nhận được (ví dụ: cache).

*CRDTs (Conflict-free Replicated Data Types):*
```
Counter CRDT: mỗi node có counter riêng, merge = sum
  Node US: thêm +5 → local counter = [US:5, VN:0]
  Node VN: thêm +3 → local counter = [US:0, VN:3]
  Merge: [US:5, VN:3] → total = 8
  → Không bao giờ conflict, merge deterministic
```
→ Dùng trong: distributed counters (like/view counts), shopping cart (add items).

*LWW Register (Last-Write-Wins Register):*
```
register[key] = (value, timestamp, node_id)
Merge: giữ value có timestamp lớn hơn;
       nếu timestamp bằng → dùng node_id làm tie-breaker (deterministic)

Ví dụ:
  Node A: set("avatar", "img1.jpg", ts=100)
  Node B: set("avatar", "img2.jpg", ts=101)  ← concurrent
  Merge: giữ "img2.jpg" (ts=101 cao hơn)
  → Write ts=100 của Node A bị mất!
```
→ Dùng cho: user profile "last updated wins", session data, sensor readings.
→ Trade-off: concurrent writes = mất data (write timestamp thấp hơn bị bỏ).

*Sequence CRDT (Collaborative text editing):*
```
Mỗi ký tự có unique ID = (node_id, logical_clock)

Ví dụ hai users cùng insert sau ký tự "h":
  User A: Insert("i", id=A2, after=A1)
  User B: Insert("!", id=B1, after=A1)  ← concurrent

Merge: cả hai inserts đều được giữ
       ID làm tie-breaker cho thứ tự → kết quả deterministic
       Không mất nội dung của ai

Kết quả: "hi!" hoặc "h!i" (tùy tie-breaking rule, nhưng mọi node đồng thuận)
```
→ Dùng trong collaborative editing. Một số hệ thống dùng CRDT, một số dùng Operational Transformation (OT) hoặc thuật toán riêng; điểm chung là phải giữ được các chỉnh sửa concurrent thay vì ghi đè mù.
→ Các algorithm CRDT tiêu biểu: Logoot, LSEQ, RGA.

| CRDT Type | Dùng cho | Trade-off |
|-----------|---------|-----------|
| G-Counter | Counting (chỉ tăng) | Không giảm được |
| PN-Counter | Counting (tăng + giảm) | Phức tạp hơn |
| LWW Register | Key-value, last write wins | Mất concurrent writes |
| OR-Set | Set với add/remove | Cần track tombstones |
| Sequence CRDT | Collaborative text editing | Phức tạp nhất, overhead lớn |

**Replication Lag Monitoring — Thực tế:**
```python
# PostgreSQL: kiểm tra replication lag
SELECT
    client_addr,
    pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) / 1024 AS lag_kb
FROM pg_stat_replication;

# Alert nếu lag > 10 giây → có thể có stale reads nghiêm trọng
```

---

[← Trang chủ](../README.md) | [Tiếp theo: Partitioning →](./06-partitioning.md)
