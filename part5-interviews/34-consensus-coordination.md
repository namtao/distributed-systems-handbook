[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 34. Consensus & Coordination (Chi tiết)

> **TL;DR:** Raft consensus dùng trong etcd (Kubernetes), Consul, CockroachDB. Distributed lock với Redis dùng SET NX EX + Fencing Token để tránh race condition. Redlock có tranh cãi — không dùng cho safety-critical. Consensus tốn kém — chỉ dùng khi thực sự cần (leader election, distributed lock, config management).

### Raft — Xem [Phần 9](../part2-distributed/09-consistency-consensus.md) cho giải thích đầy đủ

Tóm tắt nhanh:
- **3 nodes:** chịu được 1 failure
- **5 nodes:** chịu được 2 failures
- Dùng: etcd (Kubernetes), Consul, CockroachDB

### Distributed Lock với Redis

**Mutex đơn giản (không production-safe):**
```
SET lock_key "owner" NX EX 10
→ NX: chỉ set nếu key chưa tồn tại
→ EX 10: tự expire sau 10 giây
```

**Vấn đề:** Nếu lock expire nhưng owner vẫn đang xử lý → 2 clients có lock cùng lúc.

**Giải pháp — Fencing Token:**
```
Acquire lock → nhận token=42 (tăng dần)
Nếu GC pause → lock expire → client 2 nhận token=43
Client 1 resume → ghi với token=42 → Storage REJECT (42 < 43) ✅
```

**Redlock (Martin Kleppmann phản đối):** Acquire lock trên N Redis instances. Nếu > N/2 thành công → có lock. Tuy nhiên vẫn có race conditions với GC pause + clock skew. Tác giả DDIA khuyên không dùng cho safety-critical systems.

### Consensus trong Database Cluster

**Ví dụ thực tế — PostgreSQL HA với Patroni:**
```
3-node PostgreSQL cluster (etcd làm DCS — Distributed Configuration Store):

Primary (Leader) → Replica 1
                → Replica 2
                → etcd: "Tôi là leader, heartbeat mỗi 5s"

Failover scenario:
1. Primary die → không gửi heartbeat trong 10s
2. etcd lock expire
3. Replica 1 chạy election trong Patroni
4. Replica 1 thắng election (dùng raft-like consensus trong etcd)
5. Patroni promote Replica 1 thành Primary mới
6. HAProxy/pgBouncer cập nhật routing → traffic → Primary mới

RPO: 0 (nếu sync replication) hoặc vài giây (nếu async)
RTO: 20-30 giây (election + promotion + proxy update)
```

### Khi nào KHÔNG cần Distributed Consensus

Consensus (Raft/Paxos) tốn kém: thêm latency, complexity, có thể block writes.

```
Không cần consensus:
├── Single-region deployment → PostgreSQL HA đủ rồi
├── Stateless services → bất kỳ node nào đều giống nhau
├── Cache (Redis) → eventual consistency OK
└── Log aggregation → at-least-once đủ rồi

Cần consensus:
├── Database leader election (primary xác định)
├── Distributed lock (chỉ 1 node được làm gì đó)
├── Config management (tất cả nodes cùng config)
└── Unique ID generation (tránh collision)
```

### etcd vs ZooKeeper

| | etcd | ZooKeeper |
|-|------|-----------|
| Protocol | Raft | ZAB (Zookeeper Atomic Broadcast) |
| API | gRPC + REST | Custom TCP |
| Dùng trong | Kubernetes | Kafka, Hadoop, Hive |
| Watch semantics | Long-poll HTTP | Push |
| Performance | ~10K writes/s | ~5K writes/s |
| Operational | Đơn giản hơn | Phức tạp hơn |

**Rule:** Dự án mới → etcd. Đã có ZooKeeper trong stack (Kafka) → dùng tiếp ZooKeeper.

### Đọc thêm

- Redis documentation — `SET key value NX EX` locking pattern.
- Martin Kleppmann — *How to do distributed locking*.
- Antirez — *Is Redlock safe?*
- Raft paper — leader election, log replication, safety.

---

[← 33. Network Fundamentals](./33-network-fundamentals.md) | [Trang chủ](../README.md) | [35. Technical Strategy →](./35-technical-strategy.md)
