[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 31. Distributed Cache & ID Generation

> **TL;DR:** Redis Cluster sharding dữ liệu tự động trên nhiều nodes với 16,384 hash slots. Cache Stampede xảy ra khi nhiều requests cùng lúc thấy cache miss — giải pháp là mutex lock hoặc background refresh. Unique ID: dùng Snowflake cho sortable IDs (64-bit, timestamp-based) hoặc ULID cho URL-safe sortable IDs.

### Redis Cluster

Tự động sharding dữ liệu trên nhiều nodes.

```
Cluster: 3 master nodes, mỗi master có 1 replica
16,384 hash slots chia đều cho 3 masters:
  Master A: slots 0–5460
  Master B: slots 5461–10922
  Master C: slots 10923–16383

key → CRC16(key) % 16384 → slot → master
```

**Hash tag:** Nếu cần multi-key operation trên cùng shard, dùng `{}` để ép keys vào cùng slot.

```
cart:{user123}:items
cart:{user123}:meta
```

**Lưu ý production:**
- Redis Cluster không hỗ trợ transaction multi-key trên nhiều slots.
- Replica chủ yếu tăng availability, không thay thế persistent database.
- Khi resharding/failover, client phải hiểu redirect `MOVED`/`ASK`.
- Hot key vẫn có thể làm một shard quá tải dù dữ liệu phân bố đều.

### Cache Stampede (Thundering Herd)

```
Key hết hạn → 1,000 requests cùng lúc thấy cache miss
→ 1,000 requests cùng query DB → DB sập!
```

→ Chi tiết giải pháp xem [Phần 14 — Cache Stampede](../part3-system-design/14-scaling-lb-cache-queue.md#cache-stampede)

**Cache consistency:** Cache thường là derived data, không phải source of truth. Với dữ liệu critical như balance/payment state, ưu tiên đọc từ DB hoặc dùng cache chỉ cho non-critical projection.

### Cache invalidation strategies

| Cách | Dùng khi | Trade-off |
|------|----------|-----------|
| TTL | Data stale ngắn hạn chấp nhận được | Có thể stale đến hết TTL |
| Delete-on-write | App ghi DB xong xóa cache | Race condition nếu concurrent read/write |
| Write-through | Ghi DB và cache cùng write path | Write chậm hơn, logic phức tạp hơn |
| Versioned key | Deploy/data version mới tạo key mới | Tốn memory hơn |

Với cache, câu hỏi quan trọng không phải "có cache không", mà là: stale bao lâu thì chấp nhận được, và khi cache sai thì source of truth ở đâu?

### Unique ID Generation

**UUID v4:** 128-bit random. Globally unique nhưng không sortable, lớn.

**Snowflake (Twitter):** 64-bit ID = timestamp (41 bits) + datacenter_id (5) + machine_id (5) + sequence (12).
- Sortable theo thời gian
- ~4,096 IDs/ms/machine
- Vấn đề: phụ thuộc clock (clock skew gây vấn đề)

**ULID:** 128-bit, sortable, URL-safe, monotonically increasing trong cùng millisecond.

Không phải ID sortable nào cũng đảm bảo ordering nghiệp vụ. Snowflake/ULID chỉ sắp xếp gần theo thời gian tạo ID; nếu nhiều region, clock skew hoặc retry, ordering chính xác trong một stream/chat vẫn nên dùng sequence theo aggregate/conversation.

| Cách tạo ID | Dùng khi | Trade-off |
|-------------|----------|-----------|
| Auto-increment DB | Một primary DB, cần đơn giản | Bottleneck, lộ growth rate |
| UUID v4 | Distributed, không cần sort | Index fragmentation, dài |
| Snowflake | Cần sortable, throughput cao | Phải quản lý clock và worker ID |
| ULID | Cần URL-safe, sort gần theo thời gian | 128-bit, vẫn cần monotonic implementation đúng |

**Mitigate clock skew cho Snowflake:**
- Detect clock rollback và tạm dừng phát ID nếu lệch nhỏ.
- Gắn worker ID duy nhất qua config/coordination service.
- Monitor duplicate ID và clock drift như production signal.

### Chọn ID nào?

| Requirement | Gợi ý |
|-------------|-------|
| Đơn giản, single DB primary | Auto-increment |
| Distributed, không cần sort | UUID v4 |
| URL-friendly, sort gần theo thời gian | ULID |
| 64-bit, throughput cao, sort theo thời gian | Snowflake |
| Cần ordering tuyệt đối trong một entity | Sequence per entity/stream |

### Đọc thêm

- Redis Cluster specification — hash slots, MOVED/ASK redirects.
- Twitter Snowflake — time-sortable 64-bit IDs.
- ULID specification — lexicographically sortable identifiers.

---

[← 30. Real-time Communication](./30-realtime-communication.md) | [Trang chủ](../README.md) | [32. Object Storage & File Handling →](./32-object-storage.md)
