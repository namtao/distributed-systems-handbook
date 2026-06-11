[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 6. Partitioning (Sharding) — Phân mảnh dữ liệu

> **TL;DR:** Partitioning chia dữ liệu ra nhiều nodes khi một node không đủ sức chứa hoặc phục vụ. Hai chiến lược chính là key range (dễ range query, dễ hotspot) và hash (phân bố đều, mất range query). Consistent hashing giải quyết vấn đề rebalancing khi thêm/xóa node. Chọn shard key đúng là quyết định quan trọng nhất — sai shard key có thể tạo hotspot và khiến migration rất tốn kém.

**Khi nào cần:** Dữ liệu quá lớn hoặc load quá cao cho 1 node.

Partitioning khác replication:
- **Replication** tạo nhiều bản sao của cùng dữ liệu để tăng availability/read throughput.
- **Partitioning** chia dữ liệu thành các mảnh khác nhau để mỗi node chỉ giữ một phần.

Trong thực tế hai kỹ thuật thường đi cùng nhau: mỗi partition lại có nhiều replicas.

### Partitioning by Key Range

Chia theo khoảng giá trị:
```
Shard A: user_id 1 – 1,000,000
Shard B: user_id 1,000,001 – 2,000,000
...
```

Giống bộ từ điển bách khoa — mỗi cuốn một dải chữ cái.

**Ưu điểm:** Range queries hiệu quả.
**Nhược điểm:** Hot spots — nếu key là timestamp, tất cả writes đổ vào shard hôm nay.

### Partitioning by Hash

```python
shard = hash(key) % number_of_shards
```

**Ưu điểm:** Phân bố đều, không hot spots.
**Nhược điểm:** Mất range queries; thêm/xóa shard → hầu hết keys phải di chuyển.

**Consistent Hashing:** Vòng tròn 0–360°. Nodes và keys đều đặt trên vòng. Key thuộc về node gần nhất theo chiều kim đồng hồ. Thêm node → chỉ keys trong khoảng của node đó di chuyển (không phải tất cả).

### Chiến lược Sharding thực tế

| Chiến lược | Mô tả | Ưu điểm | Nhược điểm |
|-----------|--------|---------|-----------|
| **Range-based** | Chia theo khoảng giá trị | Dễ range query | Hotspot nếu data không đều |
| **Hash-based** | `hash(key) % N` | Phân bố đều | Mất range query |
| **Directory-based** | Bảng tra cứu key → shard | Linh hoạt | Metadata phức tạp; directory phải được replicate/cache cẩn thận |
| **Geo-based** | Chia theo vùng địa lý | Giảm latency | Phân bố không đều |

> **Chọn shard key đúng là quan trọng nhất:** cần phân bố đều, thường xuất hiện trong queries, không tạo hot spots, và hạn chế cross-shard transaction/query.

**Ví dụ chọn shard key:**

| Bài toán | Shard key hợp lý | Vì sao |
|---------|------------------|-------|
| Multi-tenant SaaS | `tenant_id` | Query thường theo tenant, dễ cô lập khách hàng lớn |
| Chat messages | `conversation_id` | Load/read theo cuộc trò chuyện |
| User profile | `user_id` | Truy cập trực tiếp theo user |
| Time-series raw events | hash của `device_id` + time bucket | Tránh mọi write đổ vào partition "hiện tại" |

Shard key xấu thường là key tăng đơn điệu như timestamp hoặc auto-increment id, vì write mới nhất sẽ dồn vào cùng một shard.

### Secondary Indexes trên Partitioned Data

Secondary index (index trên field không phải shard key) phức tạp hơn vì data không được partition theo secondary index.

**Local Index (document-based):**
```
Shard A: cars với price < 20,000
  Local index: color=red → [car:1, car:5, car:9]

Shard B: cars với price 20,000 – 50,000
  Local index: color=red → [car:2, car:8]

Query: SELECT * WHERE color='red'
→ Phải hỏi TẤT CẢ shards và merge kết quả (scatter/gather)
→ Dùng trong: Elasticsearch, Cassandra local indexes
```

**Global Index (term-based):**
```
Index được partition riêng theo term:
  color A-M → Shard Index-1: red → [car:1, car:5, car:2, car:8]
  color N-Z → Shard Index-2: white → [car:3, car:7]

Query: SELECT * WHERE color='red'
→ Hỏi đúng Shard Index-1 → nhận list car IDs → fetch từ data shards
→ Ít nodes hơn, nhưng writes phức tạp hơn (phải update nhiều index shards)
```

### Rebalancing — Thêm/Xóa Nodes

**Vấn đề:** Thêm node mới → phải di chuyển data từ các nodes cũ sang node mới.

**Cách tệ — hash mod N:**
```
10 nodes: user:1 → node 1%10 = 1
Thêm 1 node (11 nodes): user:1 → node 1%11 = 1  ✅ (may mắn)
user:2 → cũ: 2%10=2, mới: 2%11=2  ✅
user:10 → cũ: 10%10=0, mới: 10%11=10  ❌ phải move!
→ Hầu hết keys phải di chuyển → rất tốn kém
```

**Cách tốt — Fixed number of partitions:**
```
Tạo nhiều partitions (1000) cho ít nodes (10):
  → Mỗi node chịu 100 partitions
  Thêm 1 node:
  → Mỗi node cũ nhường 10 partitions → node mới có 90 partitions
  → Chỉ 10% data di chuyển, không phải toàn bộ
```
→ Dùng trong Elasticsearch, Riak, Couchbase.

**Automatic vs Manual Rebalancing:**
- **Automatic:** Ít thao tác tay nhưng cần guardrail — nếu node chậm do GC mà cluster tự di chuyển nhiều data, tải nền có thể làm sự cố nặng hơn.
- **Manual** (Couchbase): Chậm hơn nhưng an toàn — operator kiểm soát khi nào và di chuyển bao nhiêu.

---

[← Replication](./05-replication.md) | [Tiếp theo: Transactions →](./07-transactions.md)
