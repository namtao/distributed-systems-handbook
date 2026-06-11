[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 34. Consensus & Coordination

> **TL;DR:** Consensus giúp nhiều node đồng thuận về leader, log hoặc metadata quan trọng. Raft/etcd/ZooKeeper phù hợp cho coordination nhỏ nhưng quan trọng, không phải data plane throughput lớn. Distributed lock chỉ an toàn nếu có lease timeout, owner identity và fencing token khi bảo vệ tài nguyên bên ngoài. Redis lock đơn giản có thể dùng cho best-effort coordination, nhưng không nên dùng cho safety-critical correctness nếu storage không enforce fencing.

Xem nền tảng ở [Phần 9 — Consistency & Consensus](../part2-distributed/09-consistency-consensus.md).

### 1. Khi nào cần consensus?

Consensus cần khi hệ thống phải có một quyết định duy nhất dù node có thể crash/network delay.

Ví dụ:

- leader election,
- cluster membership,
- distributed configuration,
- metadata của database cluster,
- lock/lease quan trọng,
- replicated state machine.

Không cần consensus cho mọi thứ.

Không cần hoặc thường không nên:

- cache có thể stale,
- stateless app server,
- log aggregation at-least-once,
- analytics eventual,
- ID generation nếu UUID/ULID đủ.

Consensus tăng latency và operational complexity, nên dùng cho control plane/metadata nhỏ, không dùng như database chung cho traffic lớn nếu không được thiết kế cho việc đó.

### 2. Raft tóm tắt

Raft có:

- leader,
- followers,
- terms,
- majority quorum,
- replicated log.

```
Client -> Leader
Leader append log
Leader replicate tới followers
Majority ACK -> commit
```

Fault tolerance:

```
3 nodes -> chịu được 1 node failure
5 nodes -> chịu được 2 node failures
```

Nếu mất majority, cluster không thể commit write mới một cách an toàn.

### 3. etcd và ZooKeeper

| | etcd | ZooKeeper |
|-|------|-----------|
| Consensus | Raft | Zab |
| API style | gRPC/HTTP APIs | ZooKeeper protocol |
| Phổ biến trong | Kubernetes/cloud-native | Hadoop/Kafka legacy stacks, coordination systems |
| Use case | metadata/config/lease | metadata/config/coordination |

Không nên chọn chỉ vì "mới hơn". Chọn theo ecosystem, team skill và hệ đang vận hành.

### 4. Distributed lock

Lock đơn giản bằng Redis:

```text
SET lock_key owner_id NX EX 10
```

Nghĩa là set nếu chưa tồn tại, expire sau 10 giây.

Nhưng có vấn đề:

```
Client A acquire lock
A bị pause lâu hơn TTL
Lock expire
Client B acquire lock
A resume và vẫn ghi vào shared resource
```

Kết quả: hai client cùng hành động như owner.

### Fencing token

Fencing token là số tăng dần mỗi lần cấp lock/lease.

```
A acquire -> token 41
A pause
B acquire -> token 42
A resume, write(token=41)
Storage reject vì 41 < max_seen 42
```

Điểm quan trọng: tài nguyên được bảo vệ phải kiểm tra token. Nếu storage/API không enforce token, fencing chỉ nằm trên giấy.

### Redis lock dùng khi nào?

Hợp cho:

- best-effort dedupe,
- tránh cache stampede,
- job coordination không critical,
- giảm duplicate work.

Không đủ cho:

- chuyển tiền,
- inventory correctness,
- exactly-one leader ghi vào storage không có fencing,
- operation mà concurrent owner gây corruption.

### Redlock

Redlock là thuật toán lock trên nhiều Redis instance độc lập. Nó có tranh luận nổi tiếng về safety dưới các giả định clock/network/process pause. Điểm thực dụng:

- Có thể dùng cho coordination best-effort nếu hiểu fault model.
- Không nên dùng làm nền correctness safety-critical nếu không có fencing/validation ở resource đích.

### 5. Consensus trong database HA

Ví dụ HA database thường có:

```
Primary DB
Replicas
Coordination store (etcd/ZooKeeper/Consul)
Failover manager
Proxy/router
```

Flow khái niệm:

```
Primary giữ lease/leader key trong coordination store
Primary fail hoặc mất lease
Failover manager chọn/promote replica phù hợp
Proxy/router chuyển traffic sang primary mới
```

RPO/RTO phụ thuộc:

- sync hay async replication,
- replica lag,
- failover detection timeout,
- promotion time,
- client reconnect/proxy update,
- split-brain prevention.

Không nên đưa một con số RTO/RPO chung nếu chưa biết cấu hình.

### 6. Coordination service không phải database thường

etcd/ZooKeeper nên lưu metadata nhỏ:

- config,
- membership,
- leader key,
- lease,
- service discovery metadata.

Không nên lưu:

- business data lớn,
- event stream throughput cao,
- blob/file,
- query analytics.

### Checklist

- [ ] Operation có thật sự cần single leader/linearizable decision không?
- [ ] Nếu mất majority, hệ thống nên dừng write hay degrade?
- [ ] Lock có lease timeout không?
- [ ] Lock owner có identity không?
- [ ] Có fencing token và resource đích enforce không?
- [ ] RPO/RTO của failover được đo thật chưa?
- [ ] Coordination store có backup/monitoring không?
- [ ] Có tránh lưu data plane lớn vào coordination store không?

### Đọc thêm

- Raft paper: *In Search of an Understandable Consensus Algorithm*.
- etcd documentation.
- ZooKeeper documentation.
- Martin Kleppmann: distributed locking discussion.
- Redis documentation về distributed locks.

### Kết luận

Consensus là công cụ mạnh cho metadata và leadership, nhưng đắt và dễ dùng sai. Distributed lock không an toàn chỉ vì có `SET NX EX`; với correctness quan trọng, cần fencing token, storage enforcement và fault model rõ.

---

[← 33. Network Fundamentals](./33-network-fundamentals.md) | [35. Technical Strategy →](./35-technical-strategy.md)
