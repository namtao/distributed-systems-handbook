[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 5. Replication — Sao chép dữ liệu

> **TL;DR:** Replication giữ nhiều bản sao của cùng dữ liệu trên nhiều node. Nó giúp tăng availability, giảm latency đọc và tăng read throughput, nhưng đổi lại phải xử lý replication lag, failover và conflict. Ba mô hình chính là single-leader, multi-leader và leaderless. Không có mô hình nào tốt nhất; lựa chọn phụ thuộc vào việc hệ thống ưu tiên correctness, latency hay availability khi có lỗi.

Replication khác partitioning:

- **Replication:** nhiều node giữ cùng một dữ liệu.
- **Partitioning/sharding:** mỗi node giữ một phần dữ liệu khác nhau.

Trong hệ thống thực tế, hai kỹ thuật thường đi cùng nhau: dữ liệu được chia thành nhiều partition, mỗi partition lại có nhiều replica.

### So sánh nhanh

| Mô hình | Ghi ở đâu? | Mạnh khi | Điểm đau |
|---------|------------|----------|----------|
| **Single-leader** | Một leader nhận write | Dễ hiểu, conflict ít, phổ biến cho OLTP | Failover, replication lag, write latency tới leader |
| **Multi-leader** | Nhiều leader cùng nhận write | Multi-region, mỗi vùng ghi local | Conflict resolution khó |
| **Leaderless** | Client/coordinator ghi vào nhiều replicas | Availability cao, chịu node failure tốt | Quorum, read repair, conflict, vận hành phức tạp |

### 1. Single-Leader Replication

Một node là leader/primary. Tất cả write đi qua leader, sau đó leader gửi log thay đổi sang follower/replica.

```
Client write -> Leader -> replication log -> Follower 1
                                      \----> Follower 2

Client read  -> Leader hoặc Follower tùy cấu hình
```

**Hợp khi:**

- Muốn write path đơn giản.
- Muốn tránh conflict do nhiều nơi cùng ghi.
- Workload OLTP thông thường: PostgreSQL, MySQL, nhiều replica set/document database.

**Đánh đổi:**

- Nếu user ở xa leader, write latency cao hơn.
- Follower có thể lag, đọc từ follower có thể stale.
- Failover phải cẩn thận để tránh split-brain hoặc mất dữ liệu chưa replicate.

### Synchronous vs Asynchronous Replication

| | Synchronous | Asynchronous |
|-|-------------|--------------|
| **Write commit khi nào?** | Khi ít nhất một replica xác nhận | Khi leader ghi xong local |
| **Durability khi leader chết** | Tốt hơn nếu replica đã ACK | Có thể mất write chưa replicate |
| **Latency** | Cao hơn | Thấp hơn |
| **Availability khi replica chậm** | Write có thể bị block | Leader vẫn nhận write |
| **Thực tế** | Thường dùng semi-sync/quorum cho một số hệ | Rất phổ biến cho read replicas |

Điểm cần nhớ: synchronous replication không miễn phí. Nó đổi latency và availability lấy durability/correctness tốt hơn.

### Replication Lag

Replication lag là khoảng cách giữa leader và follower. Lag có thể tính bằng byte log chưa replay, số transaction, hoặc thời gian ước lượng.

Ba lỗi người dùng hay thấy:

**1. Read-your-writes violation**

```
User đổi avatar -> write vào leader
Reload trang -> read từ follower chưa kịp sync
Kết quả: vẫn thấy avatar cũ
```

Cách giảm:

- Sau khi user vừa ghi, đọc lại từ leader trong một khoảng thời gian.
- Gắn session token/version để route read tới replica đã bắt kịp.
- Với dữ liệu nhạy cảm, không đọc từ replica async.

**2. Monotonic reads violation**

```
Read 1 từ Follower A: thấy comment mới
Read 2 từ Follower B: không thấy comment đó
```

Người dùng có cảm giác "đi ngược thời gian".

Cách giảm:

- Route cùng user/session tới cùng replica trong một khoảng thời gian.
- Dùng version/LSN để tránh đọc từ replica cũ hơn mốc đã thấy.

**3. Consistent prefix violation**

```
Write 1: "Câu hỏi?"      -> partition A
Write 2: "Câu trả lời!" -> partition B

Partition B replicate nhanh hơn
Người đọc thấy câu trả lời trước câu hỏi
```

Cách giảm:

- Đưa các write có quan hệ nhân quả vào cùng partition/log khi cần.
- Gắn causal metadata nếu hệ thống cần preserve causality.

### 2. Multi-Leader Replication

Multi-leader cho phép nhiều datacenter/region nhận write local, rồi sync với nhau.

```
Region US Leader <---- replicate ----> Region EU Leader
        ^                                  ^
        |                                  |
    US clients                         EU clients
```

**Hợp khi:**

- Multi-region app cần write latency thấp ở nhiều vùng.
- Mỗi vùng có thể hoạt động tạm thời khi mất kết nối với vùng khác.
- Dữ liệu có thể merge được hoặc conflict hiếm.

**Vấn đề chính: conflict**

```
User A ở US sửa title: "A" -> "B"
User B ở EU sửa title: "A" -> "C"

Cả hai write đều commit local.
Khi hai region sync: giữ "B" hay "C"?
```

Các hướng xử lý:

- **Last Write Wins:** đơn giản nhưng có thể mất update.
- **Manual resolution:** lưu conflict để người dùng/app chọn.
- **Merge theo domain:** ví dụ shopping cart merge item.
- **CRDT/OT:** dùng cho dữ liệu cần merge concurrent edits như counters, set, collaborative editing.

Multi-leader không nên dùng chỉ vì "nghe scale hơn". Nếu conflict resolution không rõ, single-leader thường an toàn hơn.

### 3. Leaderless Replication

Leaderless replication theo kiểu Dynamo paper không có một leader cố định cho mỗi key. Client hoặc coordinator gửi read/write tới nhiều replica.

```
Key user:1 có replicas: A, B, C

Write -> gửi tới A, B, C -> cần W ACK
Read  -> hỏi A, B, C     -> cần R response
```

Các hệ thống chịu ảnh hưởng bởi Dynamo-style design gồm Cassandra, Riak và Amazon Dynamo paper. Với managed services như DynamoDB, chỉ nên nói theo API/consistency option được công bố, không suy đoán internals.

### Quorum

Ký hiệu:

```
N = số replica cho một key
W = số replica phải ACK write
R = số replica phải trả lời read
```

Điều kiện thường nhắc tới:

```
W + R > N
```

Ví dụ `N=3, W=2, R=2`: tập replica phục vụ read và write có ít nhất một node giao nhau.

Nhưng điều kiện này **không tự động đảm bảo read luôn mới nhất**. Hệ thống còn cần:

- So sánh version/timestamp/vector clock giữa responses.
- Chọn hoặc merge version đúng.
- Xử lý concurrent writes.
- Tránh sloppy quorum làm mất overlap với home replicas.

### Read Repair, Anti-Entropy, Hinted Handoff

**Read repair:** khi read phát hiện replica cũ, coordinator ghi lại version mới cho replica đó.

**Anti-entropy:** background process so sánh replicas và copy dữ liệu thiếu/cũ. Merkle tree thường được dùng để so sánh tập dữ liệu lớn mà không gửi toàn bộ dữ liệu.

**Hinted handoff:** nếu một home replica đang down, hệ thống tạm ghi vào node khác kèm hint. Khi replica quay lại, node giữ hint chuyển dữ liệu về đúng nơi.

```
Home replicas cho key: A, B, C
C down
Write tạm vào A, B, D
D giữ hint: "record này thuộc về C"
C hồi phục -> D gửi lại record cho C
```

Hinted handoff tăng write availability, nhưng làm consistency reasoning khó hơn.

### Conflict Resolution

**Last Write Wins (LWW)**

```
Write A: value="B", timestamp=100
Write B: value="C", timestamp=101
Merge -> giữ "C"
```

Đơn giản, deterministic, nhưng có thể mất dữ liệu. Chỉ dùng khi mất update chấp nhận được hoặc dữ liệu có thể rebuild, ví dụ cache/session tạm.

**Vector clock**

Vector clock giúp phát hiện hai version có quan hệ nhân quả hay concurrent.

```
A ghi: [A:1, B:0]
B ghi đồng thời: [A:0, B:1]

Không vector nào lớn hơn vector kia -> concurrent -> cần resolve conflict
```

**CRDT**

CRDT là kiểu dữ liệu có merge deterministic, giúp replicas hội tụ mà không cần coordination cho từng write.

Ví dụ counter:

```
US: +5 -> [US:5, EU:0]
EU: +3 -> [US:0, EU:3]
Merge -> [US:5, EU:3] -> total = 8
```

CRDT hữu ích nhưng không miễn phí: metadata lớn hơn, semantics phải hợp domain, và không phải bài toán nào cũng merge tự nhiên.

| Kiểu | Dùng cho | Đánh đổi |
|------|----------|----------|
| **G-Counter** | Counter chỉ tăng | Không giảm được |
| **PN-Counter** | Counter tăng/giảm | Metadata nhiều hơn |
| **LWW Register** | Một value cuối cùng | Mất concurrent update |
| **OR-Set** | Set add/remove | Cần metadata/tombstone |
| **Sequence CRDT** | Collaborative editing | Phức tạp và overhead lớn |

### Monitoring Replication

Những chỉ số nên theo dõi:

- Lag theo thời gian hoặc byte/log position.
- Replica apply rate.
- Số lần failover.
- Read stale/error rate nếu đo được ở app.
- Conflict count với multi-leader/leaderless.

Ví dụ PostgreSQL kiểm tra lag theo WAL position:

```sql
SELECT
  client_addr,
  pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes
FROM pg_stat_replication;
```

Tên cột và hàm có thể khác theo version PostgreSQL, nên luôn kiểm tra tài liệu đúng version đang dùng.

### Checklist chọn replication

| Câu hỏi | Gợi ý |
|---------|-------|
| Cần write correctness mạnh, conflict thấp? | Single-leader |
| Cần đọc scale-out và chấp nhận stale read? | Single-leader + async read replicas |
| Cần multi-region write local? | Multi-leader, nhưng phải có conflict strategy |
| Cần availability cao khi node chết và workload merge được? | Leaderless/quorum |
| Dữ liệu tài chính/inventory quan trọng? | Ưu tiên consistency, tránh conflict resolution mơ hồ |

### Kết luận

Replication giúp hệ thống chịu lỗi và phục vụ gần user hơn, nhưng nó không miễn phí. Ngay khi có nhiều bản sao, bạn phải trả lời: read có được stale không, write đã durable ở đâu, failover có mất dữ liệu không, và conflict được xử lý thế nào.

---

[← 4. Encoding & Dataflow](../part1-foundations/04-encoding-dataflow.md) | [6. Partitioning →](./06-partitioning.md)
