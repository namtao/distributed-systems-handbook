[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 6. Partitioning (Sharding) — Phân mảnh dữ liệu

> **TL;DR:** Partitioning chia dữ liệu thành nhiều mảnh để một node không phải chứa và phục vụ toàn bộ dữ liệu. Range partitioning giữ được range query nhưng dễ hotspot. Hash partitioning phân phối đều hơn nhưng làm range query khó hơn. Chọn shard key là quyết định quan trọng nhất: shard key tốt phải phân bố đều, xuất hiện trong query chính và hạn chế cross-shard transaction.

Replication tạo nhiều bản sao của cùng dữ liệu. Partitioning thì chia dữ liệu thành nhiều phần khác nhau.

```
Replication:
  Node A: users 1..100
  Node B: users 1..100
  Node C: users 1..100

Partitioning:
  Node A: users 1..33
  Node B: users 34..66
  Node C: users 67..100
```

Thực tế thường kết hợp cả hai: mỗi partition có nhiều replicas.

### Khi nào cần partitioning?

- Dữ liệu quá lớn cho một máy.
- Write/read load quá cao cho một máy.
- Muốn đặt dữ liệu gần user theo region.
- Muốn cô lập tenant hoặc workload lớn.

Partitioning không nên là phản xạ đầu tiên. Nó làm query, transaction, migration và vận hành khó hơn. Nếu một database đơn với index tốt vẫn đáp ứng được, hãy giữ đơn giản.

### So sánh nhanh

| Cách chia | Mạnh nhất khi | Điểm đau |
|-----------|---------------|----------|
| **Range-based** | Range query, scan theo thứ tự | Hotspot nếu key tăng đơn điệu hoặc phân bố lệch |
| **Hash-based** | Phân phối đều theo key | Mất locality/range query |
| **Directory-based** | Cần mapping linh hoạt key -> shard | Directory metadata là thành phần quan trọng cần HA |
| **Geo-based** | Dữ liệu gắn với vùng địa lý | Load không đều, cross-region query phức tạp |

### 1. Range Partitioning

Chia dữ liệu theo khoảng giá trị.

```
Shard A: user_id 1        -> 1,000,000
Shard B: user_id 1,000,001 -> 2,000,000
Shard C: user_id 2,000,001 -> 3,000,000
```

**Hợp khi:**

- Cần range query: `WHERE created_at BETWEEN ...`.
- Cần scan theo thứ tự key.
- Dữ liệu phân bố tương đối đều hoặc có cơ chế split range tự động.

**Điểm đau: hotspot**

Nếu key là timestamp hoặc auto-increment id, tất cả write mới có thể dồn vào range cuối cùng.

```
Shard Today: toàn bộ writes hôm nay
Shard Yesterday: gần như chỉ reads
Shard Older: lạnh
```

Cách giảm:

- Thêm bucket/hash prefix.
- Split range động.
- Dùng composite key như `(tenant_id, time_bucket)` hoặc `(hash(device_id), time_bucket)`.

### 2. Hash Partitioning

Hash key rồi map vào shard.

```python
shard = hash(user_id) % number_of_shards
```

**Hợp khi:**

- Query chính là lookup theo key.
- Muốn phân phối đều.
- Không cần scan theo thứ tự key.

**Điểm đau:**

- Range query theo key gốc không còn tự nhiên.
- Nếu dùng `hash(key) % N`, thêm/xóa shard làm rất nhiều key đổi shard.

Ví dụ:

```
N = 10: shard = hash(key) % 10
N = 11: shard = hash(key) % 11

Phần lớn keys đổi kết quả modulo -> phải move rất nhiều data
```

### Consistent Hashing và Virtual Nodes

Consistent hashing đặt node và key lên một vòng hash. Key thuộc về node kế tiếp theo chiều kim đồng hồ.

```
hash ring:
  key K -> node B

Thêm node D:
  chỉ một đoạn key gần D phải di chuyển
```

Để load đều hơn, mỗi physical node thường có nhiều **virtual nodes/tokens** trên vòng. Khi thêm node mới, nó nhận một số token range từ các node cũ thay vì làm cả cluster xáo trộn.

Consistent hashing giảm lượng data phải di chuyển, nhưng không làm rebalancing biến mất. Vẫn cần copy data, rebuild replicas và theo dõi load nền.

### 3. Directory-Based Partitioning

Directory là bảng metadata cho biết key nằm ở shard nào.

```
tenant_a -> shard_01
tenant_b -> shard_02
tenant_big -> shard_09
```

**Hợp khi:**

- Multi-tenant SaaS cần move tenant lớn sang shard riêng.
- Muốn kiểm soát placement thủ công.
- Shard key không map được bằng công thức đơn giản.

**Đánh đổi:**

- Directory phải highly available.
- App cần cache metadata nhưng phải invalidate đúng.
- Move tenant cần quy trình migration rõ.

### Chọn shard key

Shard key tốt thường có 4 đặc điểm:

1. **Phân bố đều:** tránh một shard nóng hơn hẳn.
2. **Xuất hiện trong query chính:** để route request tới đúng shard.
3. **Ít cần cross-shard transaction:** dữ liệu thường thao tác cùng nhau nên nằm cùng shard.
4. **Tương đối ổn định:** đổi shard key sau này rất tốn kém.

Ví dụ:

| Bài toán | Shard key hợp lý | Lý do |
|---------|------------------|-------|
| User profile | `user_id` | Lookup theo user |
| Multi-tenant SaaS | `tenant_id` hoặc directory theo tenant | Query thường theo tenant, dễ cô lập tenant lớn |
| Chat messages | `conversation_id` + time bucket nếu cần | Read thường theo cuộc trò chuyện |
| Time-series events | hash của `device_id` + time bucket | Tránh toàn bộ write dồn vào bucket thời gian hiện tại |
| Orders | `merchant_id` hoặc `user_id` tùy query chính | Chọn theo access pattern quan trọng nhất |

Không có shard key đúng tuyệt đối. Shard key tốt cho query này có thể tệ cho query khác.

### Secondary Index trên dữ liệu đã partition

Secondary index là index trên field không phải shard key, ví dụ data shard theo `user_id` nhưng query theo `email` hoặc `color`.

Có hai cách chính.

**Local index**

Mỗi shard tự giữ index cho dữ liệu của mình.

```
Shard A:
  local index color=red -> [item:1, item:9]

Shard B:
  local index color=red -> [item:2]

Query color=red:
  hỏi tất cả shards -> merge kết quả
```

Ưu điểm: write đơn giản hơn vì chỉ update shard chứa data.

Nhược điểm: query không có shard key phải scatter/gather qua nhiều shard.

**Global index**

Index được partition riêng theo field index.

```
Global index by email:
  hash(email) -> index shard
  email -> user_id -> data shard
```

Ưu điểm: query theo secondary field có thể đi tới ít shard hơn.

Nhược điểm: write phức tạp hơn vì phải update data shard và index shard; consistency giữa data và index cần được quản lý.

### Cross-Shard Query và Transaction

Khi query chạm nhiều shard, hệ thống phải fan out request rồi merge kết quả.

```
SELECT * FROM orders WHERE status = 'PENDING'

Nếu status không phải shard key:
  -> hỏi shard 1
  -> hỏi shard 2
  -> hỏi shard 3
  -> merge/sort/paginate
```

Điểm đau:

- Latency bị kéo bởi shard chậm nhất.
- Pagination/sort global khó.
- Partial failure: một shard timeout thì trả gì?
- Transaction nhiều shard cần 2PC hoặc saga/compensation.

Rule thực tế: **thiết kế query quan trọng để đi vào một shard càng nhiều càng tốt.**

### Rebalancing

Rebalancing là di chuyển dữ liệu khi thêm/xóa node hoặc khi load lệch.

Các chiến lược phổ biến:

| Chiến lược | Cách làm | Đánh đổi |
|------------|----------|----------|
| **Hash mod N** | `hash(key) % N` | Đơn giản nhưng thêm node làm nhiều key đổi shard |
| **Fixed partitions** | Tạo nhiều partition logical hơn số node | Move partition giữa node dễ hơn |
| **Consistent hashing** | Move một phần key range trên hash ring | Cần token/vnode và balancing logic |
| **Directory** | Update mapping key/tenant -> shard | Linh hoạt nhưng metadata phức tạp |

Fixed partitions:

```
1000 logical partitions
10 nodes -> mỗi node ~100 partitions
Thêm node thứ 11 -> move một số partitions sang node mới
```

Cách này tránh phải remap từng key riêng lẻ.

### Automatic vs Manual Rebalancing

**Automatic rebalancing** giảm thao tác tay nhưng cần guardrail. Nếu một node chậm tạm thời mà cluster tự move quá nhiều data, rebalancing có thể làm sự cố nặng hơn.

**Manual/operator-driven rebalancing** chậm hơn nhưng kiểm soát tốt hơn trong hệ thống quan trọng.

Guardrail nên có:

- Giới hạn bandwidth/disk I/O cho rebalance.
- Không move quá nhiều partition cùng lúc.
- Theo dõi latency, error rate, replica health.
- Có cách pause/rollback.

### Checklist chọn partitioning

| Câu hỏi | Vì sao quan trọng |
|---------|-------------------|
| Query chính luôn có shard key không? | Nếu không, sẽ scatter/gather thường xuyên |
| Shard key có hotspot không? | Hot shard làm cả hệ thống chậm |
| Có cần transaction nhiều shard không? | Đây là vùng rất phức tạp |
| Secondary index cần local hay global? | Quyết định read/write complexity |
| Rebalancing chạy thế nào khi thêm node? | Tránh migration lớn ngoài dự kiến |
| Tenant/key lớn bất thường xử lý sao? | Cần split hoặc isolate hot tenant/key |

### Kết luận

Partitioning giúp scale dữ liệu và throughput, nhưng chi phí là complexity. Quyết định quan trọng nhất không phải dùng thuật toán nào, mà là chọn shard key khớp với access pattern thật.

---

[← 5. Replication](./05-replication.md) | [7. Transactions & Isolation →](./07-transactions.md)
