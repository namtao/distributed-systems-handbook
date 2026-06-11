[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 13. Cơ sở dữ liệu: Chọn đúng

> **TL;DR:** SQL phù hợp cho dữ liệu có quan hệ chặt, cần ACID và schema ổn định. NoSQL phù hợp khi cần scale ngang theo access pattern rõ, schema linh hoạt hoặc workload đặc thù. Index là một trong các công cụ quan trọng nhất để tối ưu query — nhưng index sai có thể làm write chậm và optimizer không dùng được. Connection pooling gần như bắt buộc trong production để tránh DB bị quá tải bởi overhead mở/đóng kết nối.

### SQL vs NoSQL

| Tiêu chí | SQL | NoSQL |
|---------|-----|-------|
| Cấu trúc | Bảng, schema cố định | Document/Key-Value/Graph/Column |
| Quan hệ | JOIN mạnh, foreign key | Hạn chế JOIN |
| Nhất quán | Thường mạnh trong một database/transaction | Tùy hệ: eventual, tunable, hoặc strong ở phạm vi nhất định |
| Scale ngang | Có thể khó khi JOIN/transaction nhiều | Thường thiết kế để scale theo access pattern cụ thể |
| Truy vấn | Phức tạp, linh hoạt | Tối ưu cho access pattern cụ thể |
| Ví dụ | PostgreSQL, MySQL | MongoDB, Cassandra, Redis |

*Thực tế:* Hệ thống lớn thường dùng cả hai — SQL cho core business data, NoSQL cho cache/session/analytics.

**Khi nào dùng SQL:** Dữ liệu có quan hệ chặt, cần constraint/transaction rõ ràng, query linh hoạt (ngân hàng, thương mại điện tử).
**Khi nào dùng NoSQL:** Access pattern rõ, cần scale ngang theo key, schema thay đổi nhanh, hoặc workload đặc thù như cache/logging/time-series.

Không nên chọn NoSQL chỉ vì "scale". Nếu dữ liệu cần JOIN nhiều chiều và invariant phức tạp, NoSQL có thể đẩy complexity sang application.

### Sharding — Tham khảo [Phần 6](../part2-distributed/06-partitioning.md)

Tổng hợp nhanh:

| Chiến lược | Dùng khi |
|-----------|---------|
| Range-based | Cần range queries, data phân bố đều |
| Hash-based | Cần phân bố đều, ít range queries |
| Geo-based | Multi-region, GDPR, giảm latency theo vị trí |

> **Shard key quan trọng nhất:** Phân bố đều data + thường xuất hiện trong WHERE clause.

### Index

**Khi nào tạo index:** Cột thường xuất hiện trong WHERE/JOIN/ORDER BY, đặc biệt khi query chọn một phần nhỏ của bảng.

**Không nên index:** Cột ít giá trị phân biệt (boolean, status), cột hiếm khi query, bảng nhỏ.

**Composite index:** `(country, city)` phục vụ query theo `country` hoặc `country + city`, nhưng KHÔNG phục vụ query chỉ theo `city` — thứ tự columns quan trọng!

**Trade-off:** Index tăng tốc reads nhưng làm chậm writes (INSERT/UPDATE phải update index).

### Database Index Deep Dive

**Cách B-Tree Index hoạt động (PostgreSQL/MySQL):**
```
Index trên cột "email":
Lưu trên disk như B-Tree với keys = email values, values = row pointers

Query: WHERE email = 'nam@test.com'
→ B-Tree search: O(log n) → tìm pointer → fetch row từ disk
→ Nhanh hơn full scan O(n) rất nhiều khi n lớn
```

**Covering Index — Index che phủ cả query:**
```sql
-- Query:
SELECT name, email FROM users WHERE email = 'nam@test.com';

-- Index chỉ trên (email):
→ Tìm email trong index → có pointer → fetch row để lấy name
→ 2 disk operations

-- Index trên (email, name) — covering index:
→ Tìm email trong index → cả name đã có trong index node!
→ Không cần fetch row → 1 disk operation, nhanh hơn nhiều
```

**Index Selectivity:**
```
Selectivity = unique values / total rows

email: 1M unique / 1M rows → selectivity = 1.0 (perfect, index hiệu quả cao)
gender: 2 unique / 1M rows  → selectivity = 0.000002 (kém, index không hiệu quả)
status: 10 unique / 1M rows → selectivity thấp → WHERE status='active' = 80% rows → full scan tốt hơn
```

**Partial Index — Index chỉ một phần:**
```sql
-- 90% orders là 'completed', chỉ cần query 'pending'
CREATE INDEX ON orders(created_at)
WHERE status = 'pending';
-- → Index nhỏ hơn, nhanh hơn cho đúng use case
```

**Explain Plan — Debug slow queries:**
```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 1 ORDER BY created_at DESC;

Output:
  Index Scan using orders_user_id_created_at_idx  (cost=0.43..8.45 rows=10)
  → Index được dùng ✅

  Seq Scan on orders  (cost=0.00..52000.00 rows=1000000)
  → Full table scan, cần index ❌
```

**N+1 Query Problem (hay gặp trong ORM):**
```python
# N+1 problem:
orders = Order.all()  # 1 query
for order in orders:
    user = User.find(order.user_id)  # N queries!!!
# 1 + N queries tổng cộng → cực chậm khi N lớn

# Fix: Eager loading
orders = Order.includes(:user).all()  # 1 query với JOIN
# hoặc: IN clause
user_ids = orders.map(&:user_id)
users = User.where(id: user_ids)  # 1 query với IN(...)
```

### Connection Pooling

```
Vấn đề: Mỗi DB connection tốn ~5MB RAM, overhead để tạo (~50ms)
        1000 req/s × mỗi request mở/đóng connection = DB bị quá tải

Connection Pool: Giữ sẵn pool connections (10-50), tái sử dụng

App Server → Pool (10 connections mở sẵn)
           → Khi có request: lấy connection từ pool
           → Khi xong: trả lại pool (không đóng)

Sizing phụ thuộc workload, CPU, query time và giới hạn database. Bắt đầu nhỏ, đo `active connections`, queue time, CPU/I/O rồi tăng dần.
Ví dụ: một app server 4 core có thể bắt đầu với pool 10-20 connections, nhưng tổng connections từ mọi app servers không được vượt quá khả năng DB.
```

PgBouncer (PostgreSQL): connection pooler phổ biến — một app server có thể share ít connections.

---

[← 12. Consistency Models](./12-consistency-models.md) | [14. Mở rộng hệ thống →](./14-scaling-lb-cache-queue.md)
