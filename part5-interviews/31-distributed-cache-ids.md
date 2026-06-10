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

### Cache Stampede (Thundering Herd)

```
Key hết hạn → 1,000 requests cùng lúc thấy cache miss
→ 1,000 requests cùng query DB → DB sập!
```

→ Chi tiết giải pháp xem [Phần 14 — Cache Stampede](../part3-system-design/14-scaling-lb-cache-queue.md#cache-stampede)

**Cache consistency:** Cache thường là derived data, không phải source of truth. Với dữ liệu critical như balance/payment state, ưu tiên đọc từ DB hoặc dùng cache chỉ cho non-critical projection.

### Unique ID Generation

**UUID v4:** 128-bit random. Globally unique nhưng không sortable, lớn.

**Snowflake (Twitter):** 64-bit ID = timestamp (41 bits) + datacenter_id (5) + machine_id (5) + sequence (12).
- Sortable theo thời gian
- ~4,096 IDs/ms/machine
- Vấn đề: phụ thuộc clock (clock skew gây vấn đề)

**ULID:** 128-bit, sortable, URL-safe, monotonically increasing trong cùng millisecond.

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

### Đọc thêm

- Redis Cluster specification — hash slots, MOVED/ASK redirects.
- Twitter Snowflake — time-sortable 64-bit IDs.
- ULID specification — lexicographically sortable identifiers.

---

[← 30. Real-time Communication](./30-realtime-communication.md) | [Trang chủ](../README.md) | [32. Object Storage & File Handling →](./32-object-storage.md)
