[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 31. Distributed Cache & ID Generation

> **TL;DR:** Distributed cache như Redis/Memcached giúp giảm latency và tải backend, nhưng cache là derived data nên phải có strategy cho stale data, invalidation, stampede và hot key. Redis Cluster chia key theo 16,384 hash slots, nhưng multi-key operation chỉ an toàn trong cùng slot. ID generation có nhiều lựa chọn: auto-increment đơn giản, UUID phân tán, ULID/Snowflake sortable gần theo thời gian. Sortable ID không thay thế ordering nghiệp vụ chính xác.

### 1. Redis Cluster

Redis Cluster chia key vào hash slots.

```
slot = CRC16(key) % 16384
```

Các slot được phân bổ cho master nodes.

```
Master A: slots 0..5460
Master B: slots 5461..10922
Master C: slots 10923..16383
```

Client Redis Cluster-aware sẽ follow redirect như `MOVED`/`ASK` khi slot chuyển node.

### Hash tags

Multi-key operation cần keys cùng slot. Redis Cluster dùng hash tag trong `{}`.

```
cart:{user123}:items
cart:{user123}:meta
```

Cả hai key hash theo `user123`, nên vào cùng slot.

Không dùng hash tag bừa bãi vì có thể tạo hot slot nếu quá nhiều key cùng tag.

### Redis Cluster lưu ý

- Không hỗ trợ transaction multi-key qua nhiều slots.
- Replica giúp availability/read scaling tùy cấu hình, không biến Redis thành source of truth bền như database.
- Failover/resharding cần client xử lý redirect.
- Hot key vẫn làm một shard quá tải dù key phân bố đều.
- Persistence Redis phụ thuộc AOF/RDB/config; đừng dùng cache như database nếu không chấp nhận mất dữ liệu.

### 2. Cache consistency

Cache thường là derived data.

```
Source of truth: database
Derived: Redis cache
```

Nếu cache sai, phải biết:

- stale bao lâu thì chấp nhận?
- rebuild từ đâu?
- invalidation khi write thế nào?
- cache miss có làm DB sập không?

### Invalidation strategies

| Strategy | Cách làm | Đánh đổi |
|----------|----------|----------|
| **TTL** | Key tự hết hạn | Đơn giản, có stale |
| **Delete-on-write** | Ghi DB xong xóa cache | Race condition nếu concurrent read/write |
| **Write-through** | Ghi DB và cache trong write path | Write chậm hơn, logic phức tạp |
| **Versioned key** | Key chứa version | Tốn memory, cần cleanup |
| **Event invalidation** | Publish event để xóa/update cache | Có lag/mất event nếu không đảm bảo |

### Cache stampede và hot key

Stampede:

```
Key hot expire
Nhiều request cùng miss
Tất cả cùng query DB
```

Cách giảm:

- singleflight/mutex,
- TTL jitter,
- stale-while-revalidate,
- early refresh,
- cache warming.

Hot key:

```
Một key được đọc quá nhiều
-> một Redis shard CPU/network cao
```

Cách giảm tùy bài toán:

- local in-process cache ngắn hạn,
- replicate hot data,
- split key nếu dữ liệu cho phép,
- CDN/edge cache với public content.

### 3. ID generation

| ID | Hợp khi | Đánh đổi |
|----|--------|----------|
| **Auto-increment** | Một primary DB, đơn giản | Bottleneck/khó multi-writer, lộ growth |
| **UUID v4** | Phân tán, không cần sort | 128-bit dài, random làm index locality kém hơn |
| **UUID v7** | Cần UUID có tính time-ordered | Cần runtime/library hỗ trợ đúng |
| **ULID** | URL-safe, sort gần theo thời gian | 128-bit, monotonic behavior tùy implementation |
| **Snowflake-style** | 64-bit, time-based, throughput cao | Phải quản lý clock và worker id |
| **Sequence per aggregate** | Cần ordering chính xác trong một stream/entity | Cần coordination trong aggregate đó |

### Snowflake-style ID

Một format phổ biến:

```
timestamp bits + worker/datacenter bits + sequence bits
```

Ý tưởng:

- timestamp giúp sort gần theo thời gian,
- worker id tránh collision giữa máy,
- sequence xử lý nhiều ID trong cùng millisecond.

Rủi ro:

- clock rollback,
- worker id trùng,
- sequence overflow trong cùng time unit,
- ordering không tuyệt đối giữa region/máy.

Mitigation:

- cấp worker id qua config/coordination rõ,
- detect clock rollback và pause/fail,
- monitor duplicate/id generation errors,
- nếu cần ordering tuyệt đối trong chat/order log, dùng sequence theo conversation/order aggregate.

### Sortable ID không phải business ordering

ULID/Snowflake giúp index locality và debug dễ hơn, nhưng không chứng minh event A xảy ra trước event B trong distributed system.

Với chat:

```
conversation_id + server_assigned_sequence
```

thường đáng tin hơn chỉ sort theo timestamp/id.

### Checklist

- [ ] Cache là source of truth hay derived data?
- [ ] Stale bao lâu thì chấp nhận?
- [ ] Có chống stampede/hot key không?
- [ ] Redis failover/resharding client xử lý được không?
- [ ] ID cần global unique hay chỉ unique trong scope?
- [ ] ID cần sortable gần theo thời gian hay ordering tuyệt đối?
- [ ] Clock rollback/worker id collision xử lý thế nào?

### Kết luận

Distributed cache giúp scale read nhưng thêm consistency risk. Distributed ID giúp nhiều node tạo ID độc lập nhưng không giải quyết ordering nghiệp vụ. Với cả hai, hãy bắt đầu từ requirement: stale được không, mất được không, sort gần hay order đúng tuyệt đối.

---

[← 30. Real-time Communication](./30-realtime-communication.md) | [32. Object Storage & File Handling →](./32-object-storage.md)
