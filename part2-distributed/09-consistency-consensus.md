[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 9. Consistency & Consensus

> **TL;DR:** Consistency và Consensus là hai trụ cột lý thuyết của distributed systems. Linearizability làm hệ thống hành xử như một bản sao duy nhất — mạnh nhưng tốn kém. CAP theorem cho thấy khi có network partition, phải chọn giữa consistency và availability. Raft là thuật toán consensus thực dụng, dễ học hơn Paxos và được dùng rộng rãi trong etcd/Consul. 2PC đảm bảo distributed transactions nhưng có thể bị block khi coordinator crash — đây là lý do microservices tránh 2PC.

### Linearizability — Nhất quán tuyệt đối

> **TL;DR (Linearizability):** Linearizability làm hệ thống phân tán "trông như" chỉ có một máy duy nhất. Sau khi một write hoàn thành, bất kỳ read nào bắt đầu sau đó phải thấy giá trị mới. Cost là performance và availability khi có partition.

**Là gì:** Hành xử như chỉ có **1 bản sao dữ liệu**, mọi operations đều atomic.

**Nghĩa thực tế:** Sau khi một write HOÀN THÀNH, mọi read bắt đầu sau thời điểm đó phải thấy giá trị mới. Read chạy đồng thời với write có thể thấy giá trị cũ hoặc mới tùy thứ tự linearization.

**Khi nào cần:**
- **Lock & Leader election:** Chỉ 1 node acquire lock tại 1 thời điểm
- **Unique constraints:** Username không trùng (2 users đăng ký cùng lúc)
- **Cross-channel coordination:** Upload ảnh xong mới gửi notification "ảnh đã sẵn sàng"

**Cost:** Linearizability + network partition = không thể có full availability (CAP theorem).

### CAP Theorem — Hiểu đúng

> **TL;DR (CAP):** CAP không phải "chọn 2 trong 3" — Partition tolerance không phải optional vì network partition luôn có thể xảy ra. Câu hỏi thực là: khi partition xảy ra, bạn chọn ngừng serve phần không đủ quorum (CP) hay tiếp tục serve với data có thể stale/conflict (AP)? Nhiều workload social/content/feed chấp nhận AP, còn finance/inventory/coordination thường chọn CP hoặc giới hạn availability để giữ correctness.

3 tính chất:
- **C:** Linearizability (consistency mạnh)
- **A:** Mọi request đến một node còn sống đều nhận được response không lỗi trong thời gian hữu hạn
- **P:** Hoạt động khi network bị chia cắt

**Sự thật:** **P không optional** trong hệ thống phân tán qua network — partition có thể xảy ra bất kỳ lúc nào. Câu hỏi thực là: **khi partition xảy ra, sacrifice C hay A cho từng operation cụ thể?**

| | CP | AP |
|-|-----|-----|
| **Ưu tiên** | Consistency | Availability |
| **Khi partition** | Ngừng serve requests (hoặc majority only) | Tiếp tục serve, có thể return stale data |
| **Ví dụ** | HBase, ZooKeeper, etcd, PostgreSQL primary khi không đủ quorum/replica sync | Cassandra/Dynamo-style systems, CouchDB; DynamoDB tùy API và consistency option |
| **Phù hợp** | Ngân hàng, giao dịch quan trọng | Mạng xã hội, shopping cart |

### PACELC — Mở rộng CAP Theorem

**CAP chỉ nói về khi có Partition.** PACELC hỏi thêm: *khi không có Partition, trade-off là gì?*

```
PA/EL:  Khi Partition → ưu tiên Availability;   Bình thường → ưu tiên Latency
PC/EC:  Khi Partition → ưu tiên Consistency;     Bình thường → ưu tiên Consistency
```

| Database | PACELC | Nghĩa thực tế |
|---------|--------|--------------|
| DynamoDB | PA/EL | Mặc định ưu tiên availability và latency; có tùy chọn strongly consistent read trong phạm vi hỗ trợ |
| Cassandra | PA/EL | Ghi nhanh, đọc có thể stale nếu chọn consistency level thấp |
| PostgreSQL | PC/EC | Ưu tiên consistency trong một primary; HA/replication mode quyết định behavior khi failover/partition |
| MongoDB | Tùy config | Read/write concern và replica set topology quyết định trade-off thực tế |

> **Tại sao PACELC quan trọng hơn CAP:** Partition rất hiếm xảy ra. Nhưng mỗi request đều phải chọn giữa Latency và Consistency. PACELC mô tả đúng hơn hành vi thực tế của database hàng ngày.

### Raft — Distributed Consensus Algorithm

> **TL;DR (Raft):** Raft giải quyết vấn đề "tất cả nodes đồng thuận về một giá trị/thứ tự" mà không cần một node trung tâm duy nhất (tránh single point of failure). Leader được bầu qua majority vote, mọi writes đi qua leader và được replicate đến majority trước khi commit. Raft chịu được tối đa (N-1)/2 node failures với N nodes.

Dùng để: leader election, distributed lock, replicated state machine.

**3 vai trò:** Leader (nhận requests), Follower (vote, nhận log), Candidate (đang tranh cử).

**Leader Election:**
```
1. Mỗi Follower có election timeout ngẫu nhiên (150-300ms)
2. Nếu không nhận heartbeat từ Leader → trở thành Candidate
3. Gửi RequestVote đến tất cả nodes (tăng term lên 1)
4. Nhận majority votes → trở thành Leader
5. Leader gửi heartbeats định kỳ → ngăn election mới
```

*Timeout ngẫu nhiên:* Tránh tất cả nodes timeout cùng lúc → split vote.

**Log Replication:**
```
Client → Leader: "Command X"
Leader: append vào local log
Leader → Followers: AppendEntries(X)
Followers: append vào local log → ACK
Leader: nhận majority ACK → commit, execute → reply client
Leader → Followers: thông báo committed → Followers cũng commit
```

**Fault tolerance:** 3 nodes chịu được 1 failure; 5 nodes chịu được 2 failures.

**Log Compaction (Snapshot) — Vấn đề thực tế:**
```
Raft log tăng mãi → restart phải replay hàng triệu entries → chậm

Giải pháp: Snapshot định kỳ
1. Leader serialize state machine tại log index N
2. Lưu snapshot + last_included_index + last_included_term
3. Xóa các log entries trước index N

InstallSnapshot RPC:
  Khi follower bị tụt quá xa (leader đã compact các entries cần):
  → Leader gửi toàn bộ snapshot qua InstallSnapshot RPC
  → Follower reset state từ snapshot → tiếp tục append từ đó
  → Tránh gửi cả chuỗi log entries dài qua mạng

Thực tế etcd: snapshot mỗi 10,000 entries (configurable)
```

**Dùng ở đâu:** etcd (Kubernetes), Consul, CockroachDB, TiKV.

### 2PC — Two-Phase Commit (Distributed Transactions)

> **TL;DR (2PC):** 2PC đảm bảo atomic commit trên nhiều nodes — tất cả commit hoặc tất cả rollback. Vấn đề nghiêm trọng: nếu coordinator crash sau phase 1, tất cả participants bị block giữ locks vô thời hạn cho đến khi coordinator recover. Đây là lý do microservices tránh 2PC và dùng SAGA pattern thay thế.

Khi 1 transaction span nhiều nodes/databases → cần đảm bảo tất cả commit hoặc tất cả rollback.

```
Phase 1 (Prepare):
  Coordinator → Node A: "Prepare to commit TXN #99"
  Coordinator → Node B: "Prepare to commit TXN #99"

  Node A: check constraints, lock rows, write WAL → "YES, I can commit"
  Node B: check constraints, lock rows, write WAL → "YES, I can commit"

Phase 2 (Commit):
  Coordinator nhận YES từ TẤT CẢ → gửi COMMIT đến tất cả
  Node A: commit TXN #99
  Node B: commit TXN #99
```

**Vấn đề nghiêm trọng — Coordinator failure:**
```
Phase 1 xong, Node A và B đã vote YES, đang chờ commit...
Coordinator CRASH!

Node A và B:
  → Đang giữ locks (không thể serve requests khác)
  → Không biết commit hay rollback
  → Phải chờ Coordinator recover → có thể NHIỀU GIÂY hoặc phút

→ "In-doubt transactions" — nodes bị block cho đến khi coordinator recover
```
→ Đây là lý do Microservices **tránh 2PC** → dùng SAGA pattern thay thế (xem Phần IV).

### ZooKeeper — Coordination Service

ZooKeeper không phải database thông thường — nó là **distributed coordination service**: lưu metadata nhỏ với strong consistency để các nodes phối hợp với nhau.

**Các use cases chính:**
```
1. Leader election:
   Tất cả nodes tạo ephemeral node /election/candidate-{id}
   → Node có ID nhỏ nhất = Leader
   → Nếu Leader crash: ephemeral node tự xóa → election mới

2. Distributed locks:
   /lock không tồn tại → acquire (tạo ephemeral node)
   /lock tồn tại → chờ (watch cho đến khi node bị xóa)

3. Service discovery:
   /services/payment-service/instance-1 → "host:port"
   /services/payment-service/instance-2 → "host:port"
   Clients đọc ZooKeeper để biết service đang ở đâu

4. Config management:
   /config/feature-flags/dark-mode → "true"
   Apps watch path → tự update khi config thay đổi
```

### Total Order Broadcast

**Vấn đề:** Trong distributed system, events từ nhiều nodes → không có "thứ tự" tự nhiên.

**Total Order Broadcast đảm bảo:**
1. **Reliability:** Mọi node nhận mọi message (nếu không crash)
2. **Total order:** Mọi node nhận messages theo **cùng một thứ tự**

**Tại sao quan trọng:** Raft log replication là một dạng Total Order Broadcast — đảm bảo tất cả replicas apply commands theo cùng thứ tự → nhất quán.

**Linearizability vs Total Order Broadcast:**
- Linearizability: mọi operation có vẻ xảy ra "ngay tức thì"
- Total Order Broadcast: messages được delivered theo thứ tự nhất quán
- Có thể implement linearizable storage từ total order broadcast và ngược lại

### Đọc thêm

- Martin Kleppmann — *Designing Data-Intensive Applications*, chương 9.
- Diego Ongaro, John Ousterhout — *In Search of an Understandable Consensus Algorithm* (Raft).
- Daniel Abadi — PACELC theorem.
- Gilbert & Lynch — *Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services*.

---

[← Distributed Problems](./08-distributed-problems.md) | [Tiếp theo: Batch & Stream Processing →](./10-batch-stream-processing.md)
