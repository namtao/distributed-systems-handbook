[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 9. Consistency & Consensus

> **TL;DR:** Consistency nói về việc read thấy dữ liệu theo quy tắc nào. Consensus nói về cách nhiều node đồng thuận trên một giá trị hoặc một thứ tự log. Linearizability là consistency mạnh: hệ thống trông như một bản sao duy nhất. CAP không phải "chọn 2 trong 3"; khi partition xảy ra, hệ thống phải chọn ưu tiên consistency hay availability cho từng operation. Raft là thuật toán consensus phổ biến để replicate log qua majority. 2PC đảm bảo atomic commit nhiều participant nhưng có thể block khi coordinator gặp sự cố.

Hai khái niệm dễ bị trộn:

- **Consistency model:** client được phép nhìn thấy gì khi đọc/ghi.
- **Consensus:** nhiều node thống nhất với nhau về một quyết định hoặc một thứ tự operation.

Consensus thường được dùng để xây dựng storage/metadata có consistency mạnh, nhưng không phải mọi hệ thống consistent đều cần tự implement consensus.

### 1. Linearizability

Linearizability làm hệ thống phân tán trông như một object duy nhất.

Quy tắc chính:

```
Nếu write W hoàn thành trước khi read R bắt đầu,
R phải thấy W hoặc một write mới hơn.
```

Read chạy đồng thời với write có thể thấy giá trị cũ hoặc mới, miễn là có thể sắp xếp mọi operation vào một thứ tự hợp lệ tôn trọng real-time order.

**Hợp khi:**

- Distributed lock.
- Leader election metadata.
- Unique username/email.
- Inventory/reservation không được oversell.
- Config/feature flag cần mọi node thấy thứ tự cập nhật rõ.

**Đánh đổi:**

- Thường cần coordination/quorum.
- Latency cao hơn local read/write.
- Khi network partition, một phần hệ thống có thể phải từ chối request để giữ correctness.

Linearizability khác với serializability:

| Khái niệm | Phạm vi |
|-----------|---------|
| **Linearizability** | Consistency của single-object/register/operation theo real-time order |
| **Serializability** | Isolation của transactions, kết quả như chạy tuần tự |

Một hệ thống có thể serializable nhưng không linearizable nếu không tôn trọng real-time ordering giữa transaction.

### 2. CAP Theorem

CAP nói về hệ thống distributed khi có network partition.

| Chữ | Nghĩa |
|-----|------|
| **C - Consistency** | Trong CAP thường hiểu là linearizability |
| **A - Availability** | Mọi request tới node còn sống đều nhận response không lỗi trong thời gian hữu hạn |
| **P - Partition tolerance** | Hệ thống tiếp tục hoạt động dù network bị chia cắt |

Cách nói "chọn 2 trong 3" dễ gây hiểu nhầm. Trong hệ thống phân tán thật, partition là điều có thể xảy ra, nên câu hỏi thực là:

> Khi partition xảy ra, operation này nên giữ consistency hay giữ availability?

| Khi partition | CP | AP |
|---------------|----|----|
| Ưu tiên | Consistency | Availability |
| Hành vi | Từ chối request ở phía không đủ quorum | Tiếp tục phục vụ, có thể stale/conflict |
| Hợp với | Lock, inventory, banking, metadata quan trọng | Feed, likes, cache, shopping cart merge được |

Không nên gắn nhãn cả database là CP/AP tuyệt đối. Nhiều hệ thống cho phép chọn per operation hoặc theo cấu hình, ví dụ read/write concern, consistency level, quorum, transaction mode.

### 3. PACELC

CAP chỉ nói khi có partition. PACELC hỏi thêm: khi không có partition, hệ thống ưu tiên latency hay consistency?

```
P: nếu có Partition, chọn A hay C?
ELC: Else, khi bình thường, chọn Latency hay Consistency?
```

Ví dụ cách đọc:

| Kiểu | Nghĩa |
|------|------|
| **PA/EL** | Khi partition ưu tiên availability; bình thường ưu tiên latency |
| **PC/EC** | Khi partition ưu tiên consistency; bình thường cũng ưu tiên consistency |

PACELC hữu ích vì partition hiếm hơn request bình thường. Mỗi request thường vẫn đang đánh đổi giữa latency và freshness/consistency.

### 4. Consensus là gì?

Consensus là bài toán nhiều node phải đồng thuận về cùng một giá trị, bất chấp node crash hoặc network delay trong giới hạn giả định.

Các use case:

- Leader election.
- Replicated log.
- Distributed metadata.
- Cluster membership.
- Configuration change.

Một replicated state machine thường hoạt động như sau:

```
1. Mọi command được đưa vào một log có thứ tự giống nhau trên majority replicas.
2. Mỗi replica apply log theo cùng thứ tự.
3. Nếu state machine deterministic, state cuối sẽ giống nhau.
```

### 5. Raft

Raft là thuật toán consensus được thiết kế để dễ hiểu hơn Paxos. Nó được dùng trong các hệ như etcd, Consul, TiKV và nhiều hệ thống metadata/coordination khác.

Ba vai trò:

- **Leader:** nhận client request, replicate log.
- **Follower:** nhận AppendEntries, vote.
- **Candidate:** trạng thái tạm thời khi tranh cử leader.

### Raft Leader Election

```
1. Follower không nhận heartbeat trong election timeout.
2. Nó tăng term, trở thành candidate.
3. Gửi RequestVote tới các node khác.
4. Nhận majority vote -> trở thành leader.
5. Leader gửi heartbeat để duy trì quyền leader.
```

Election timeout thường được random hóa để giảm khả năng nhiều node tranh cử cùng lúc.

### Raft Log Replication

```
Client -> Leader: command X
Leader append X vào log local
Leader gửi AppendEntries(X) tới followers
Followers append và ACK
Leader nhận ACK từ majority -> commit X
Leader apply X vào state machine và trả lời client
Followers apply khi biết entry đã commit
```

Với `N` node, Raft chịu được tối đa `floor((N - 1) / 2)` node failure nếu còn majority.

```
3 nodes -> chịu được 1 node failure
5 nodes -> chịu được 2 node failures
```

Điều này không có nghĩa hệ thống luôn available trong mọi partition. Nhóm không có majority phải dừng commit để tránh split-brain.

### Log Compaction / Snapshot

Raft log không thể tăng mãi. Hệ thống cần snapshot state machine tại một log index rồi xóa log cũ đã được snapshot.

```
Log entries: 1..1,000,000
Snapshot tại index 900,000
Giữ snapshot + log 900,001..1,000,000
```

Nếu follower tụt quá xa và leader đã xóa log cũ, leader gửi snapshot để follower bắt kịp. Tần suất snapshot là cấu hình vận hành, không nên coi một con số cụ thể là mặc định cho mọi hệ.

### 6. 2PC — Two-Phase Commit

2PC giải quyết atomic commit giữa nhiều participant: hoặc tất cả commit, hoặc tất cả rollback.

```
Phase 1: Prepare
  Coordinator -> Participant A: prepare?
  Coordinator -> Participant B: prepare?
  A/B ghi log, giữ lock, trả YES/NO

Phase 2: Commit/Rollback
  Nếu tất cả YES -> gửi COMMIT
  Nếu có NO -> gửi ROLLBACK
```

**Vấn đề chính: blocking**

```
A và B đã vote YES, đang giữ lock.
Coordinator crash trước khi gửi COMMIT/ROLLBACK.

A và B không biết quyết định cuối.
Chúng phải chờ coordinator recover hoặc cơ chế recovery tương đương.
```

2PC phù hợp trong một số môi trường được kiểm soát, nhưng trong microservices độc lập nó thường làm coupling và failure mode nặng hơn. Vì vậy nhiều hệ thống dùng saga/outbox/compensation thay vì distributed transaction đồng bộ.

### 7. ZooKeeper / etcd / Coordination Service

Coordination service lưu metadata nhỏ nhưng quan trọng với consistency mạnh.

Use case:

- Leader election.
- Service discovery metadata.
- Distributed configuration.
- Membership.
- Locks/leases với điều kiện đúng.

Ví dụ ZooKeeper leader election thường dùng ephemeral sequential nodes:

```
/election/candidate-0001
/election/candidate-0002
/election/candidate-0003

Node có sequence nhỏ nhất là leader.
Nếu leader session mất, ephemeral node bị xóa.
Node kế tiếp trở thành leader.
```

Lưu ý: distributed lock qua ZooKeeper/etcd vẫn cần thiết kế fencing nếu lock bảo vệ tài nguyên bên ngoài.

### 8. Total Order Broadcast

Total Order Broadcast đảm bảo mọi node deliver cùng tập message theo cùng một thứ tự.

Tính chất chính:

- Nếu một message được deliver bởi một node đúng, các node đúng khác cuối cùng cũng deliver.
- Mọi node deliver message theo cùng thứ tự.

Raft log replication có thể được nhìn như một cách cung cấp total order cho commands. Nếu mọi replica apply commands theo cùng thứ tự, state machine deterministic sẽ hội tụ cùng state.

Linearizable storage và total order broadcast có quan hệ rất gần: có thể xây dựng cái này từ cái kia với giả định phù hợp.

### Checklist chọn consistency/coordination

| Câu hỏi | Gợi ý |
|---------|-------|
| Read sau write có bắt buộc thấy ngay không? | Cân nhắc linearizable read hoặc đọc từ leader/quorum |
| Operation có thể stale mà vẫn đúng không? | Eventual consistency có thể đủ |
| Có cần duy nhất toàn cục không? | Cần coordination/constraint mạnh |
| Có thể merge conflict theo domain không? | AP/eventual có thể phù hợp |
| Metadata cluster có quan trọng không? | Dùng coordination service/consensus |
| Distributed transaction có bắt buộc không? | Nếu không, ưu tiên outbox/saga để giảm coupling |

### Đọc thêm

- Martin Kleppmann — *Designing Data-Intensive Applications*, chương 9.
- Diego Ongaro, John Ousterhout — *In Search of an Understandable Consensus Algorithm*.
- Seth Gilbert, Nancy Lynch — *Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services*.
- Daniel Abadi — PACELC.

### Kết luận

Consistency là contract bạn hứa với client. Consensus là một trong các cách xây contract mạnh đó trên nhiều node. Hãy chọn mức consistency theo invariant thật của sản phẩm, không theo nhãn database hoặc khẩu hiệu CAP đơn giản hóa.

---

[← 8. Distributed Problems](./08-distributed-problems.md) | [10. Batch & Stream Processing →](./10-batch-stream-processing.md)
