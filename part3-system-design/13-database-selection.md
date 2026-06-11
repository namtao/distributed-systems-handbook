[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 13. Cơ sở dữ liệu: Chọn đúng

> **TL;DR:** Chọn database bắt đầu từ access pattern và invariant, không bắt đầu từ tên công nghệ. SQL thường hợp cho dữ liệu quan hệ, transaction và constraint mạnh. Document/key-value hợp khi query theo key hoặc theo document tự chứa. Search engine hợp full-text search. Columnar/OLAP hợp analytics. Index giúp read nhanh hơn nhưng làm write/migration tốn hơn. Connection pooling cần được sizing theo workload thật, không theo con số cố định.

Một hệ thống lớn có thể dùng nhiều loại storage cùng lúc:

```
PostgreSQL: source of truth cho order/payment
Redis: cache/session/rate limit
Elasticsearch/OpenSearch: search index
S3/object storage: file/blob
BigQuery/Snowflake/ClickHouse: analytics
Kafka: event log
```

Điểm quan trọng là mỗi storage có vai trò rõ. Tránh dùng một công cụ cho mọi thứ chỉ vì team đang quen.

### 1. Bắt đầu từ câu hỏi đúng

Trước khi chọn database, trả lời:

- Query chính là gì?
- Read/write ratio thế nào?
- Dữ liệu có quan hệ phức tạp không?
- Cần transaction/constraint mạnh không?
- Data size và growth ra sao?
- Latency mục tiêu là bao nhiêu?
- Có cần search text, analytics, graph traversal không?
- Khi stale data xuất hiện, hậu quả là gì?

### 2. So sánh nhanh

| Loại | Hợp khi | Không hợp khi |
|------|---------|---------------|
| **Relational SQL** | Transaction, JOIN, constraint, query linh hoạt | Scale ngang với nhiều cross-shard transaction |
| **Document** | Object tự chứa, schema thay đổi, query theo document | Quan hệ nhiều-nhiều phức tạp |
| **Key-value** | `get/set` theo key, cache/session | Query nhiều chiều |
| **Wide-column/LSM** | Write-heavy, scale theo partition key | Ad-hoc query/JOIN |
| **Search engine** | Full-text search, ranking, typo, faceting | Source of truth transaction |
| **Graph** | Traverse quan hệ nhiều tầng | CRUD/reporting phổ thông |
| **Columnar OLAP** | Scan nhiều rows, ít cột, analytics | Transaction nhỏ cập nhật liên tục |
| **Object storage** | File/blob lớn, rẻ, bền | Query row-level, transaction |

### 3. SQL vs NoSQL

| Tiêu chí | SQL | NoSQL |
|---------|-----|-------|
| Data model | Bảng, schema rõ | Document, key-value, wide-column, graph |
| Constraint | Mạnh | Tùy hệ, thường đẩy nhiều logic sang app |
| Transaction | Mạnh trong phạm vi hỗ trợ | Tùy hệ và phạm vi |
| Query | Linh hoạt, JOIN tốt | Tối ưu theo access pattern |
| Scale | Vertical tốt, horizontal phức tạp hơn khi nhiều JOIN | Thường thiết kế scale ngang theo key |

Không nên chọn NoSQL chỉ vì "scale". Nếu dữ liệu cần invariant chặt và query linh hoạt, NoSQL có thể làm app phức tạp hơn.

Không nên chọn SQL cho mọi thứ. Nếu workload là cache key-value hoặc full-text search, công cụ chuyên dụng có thể phù hợp hơn.

### 4. Index

Index là cấu trúc dữ liệu phụ giúp tìm row nhanh hơn.

```sql
CREATE INDEX idx_users_email ON users(email);

SELECT *
FROM users
WHERE email = 'nam@example.com';
```

Nếu index phù hợp, database không cần scan toàn bảng.

**Tạo index khi:**

- Cột xuất hiện thường xuyên trong `WHERE`, `JOIN`, `ORDER BY`.
- Query chọn một phần nhỏ của bảng.
- Query nằm trên critical path.

**Cẩn thận khi:**

- Cột có selectivity thấp, ví dụ boolean hoặc status mà giá trị phổ biến chiếm phần lớn bảng.
- Bảng nhỏ, full scan có thể rẻ hơn.
- Write rất nhiều; mỗi index làm insert/update/delete tốn thêm.
- Index lớn làm tốn disk và cache.

### Composite index

Thứ tự cột quan trọng.

```sql
CREATE INDEX idx_orders_user_created
ON orders(user_id, created_at);
```

Index này hợp cho:

```sql
WHERE user_id = 123
ORDER BY created_at DESC
```

Nhưng thường không giúp tốt cho query chỉ có:

```sql
WHERE created_at > '2026-01-01'
```

Vì `created_at` không phải prefix đầu của index.

### Covering index

Nếu index chứa đủ cột query cần, database có thể trả kết quả từ index mà không cần fetch row chính.

```sql
CREATE INDEX idx_users_email_name
ON users(email, name);

SELECT name
FROM users
WHERE email = 'nam@example.com';
```

Covering index có thể nhanh hơn, nhưng index lớn hơn và write tốn hơn.

### Partial index

Index chỉ một phần dữ liệu.

```sql
CREATE INDEX idx_pending_orders_created
ON orders(created_at)
WHERE status = 'pending';
```

Hợp khi query tập trung vào subset nhỏ, ví dụ đơn `pending` trong bảng phần lớn là `completed`.

### Explain plan

Không đoán index bằng cảm giác. Dùng explain plan.

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE user_id = 123
ORDER BY created_at DESC
LIMIT 20;
```

Nhìn các dấu hiệu:

- Có dùng index không?
- Rows estimated có lệch xa rows actual không?
- Có sort lớn không?
- Có nested loop trên tập lớn không?
- Query chậm vì CPU, I/O, lock hay network?

### 5. N+1 query

N+1 thường gặp khi ORM lazy load relation.

```python
orders = Order.all()          # 1 query
for order in orders:
    print(order.user.name)    # N query
```

Cách giảm:

- Eager loading.
- JOIN.
- Batch query bằng `WHERE id IN (...)`.
- DataLoader pattern cho GraphQL.

### 6. Connection pooling

Mở connection database không miễn phí: cần socket, authentication, memory và server process/thread tùy database. Con số cụ thể phụ thuộc database, driver, TLS, config và workload.

Connection pool giữ một số connection mở sẵn để tái sử dụng.

```
App instance
  -> pool 20 connections
  -> PostgreSQL/MySQL
```

Pool quá nhỏ:

- Request phải chờ connection.
- Latency tăng.

Pool quá lớn:

- Database bị quá nhiều connection.
- Context switching/memory tăng.
- Query cùng lúc quá nhiều làm I/O/lock contention nặng hơn.

Sizing nên dựa trên:

- Số app instances.
- Query latency.
- Database max connections.
- CPU/I/O của database.
- Pool wait time.
- Transaction duration.

PostgreSQL thường dùng PgBouncer khi cần pool phía ngoài app, đặc biệt khi có nhiều app instance hoặc serverless workload.

### 7. Chọn database theo bài toán

| Bài toán | Nghiêng về |
|----------|------------|
| Order/payment/core business | PostgreSQL/MySQL hoặc relational DB mạnh |
| User session/cache | Redis/Memcached |
| Product catalog dạng document | Document DB hoặc SQL JSON tùy query |
| Full-text search | Elasticsearch/OpenSearch/Solr |
| Metrics/time-series | Time-series DB hoặc columnar/LSM tùy scale |
| Event log/integration | Kafka/Pulsar |
| File/image/video | Object storage như S3-compatible storage |
| Analytics dashboard | Warehouse/lakehouse/columnar DB |
| Relationship traversal | Graph DB nếu SQL recursive/JOIN không còn phù hợp |

### Checklist chọn database

- [ ] Source of truth là gì?
- [ ] Query quan trọng nhất là gì?
- [ ] Có cần ACID transaction không?
- [ ] Có cần foreign key/unique/check constraint không?
- [ ] Read/write ratio và data growth ra sao?
- [ ] Index nào cần có, write cost có chấp nhận được không?
- [ ] Có cần shard không, shard key là gì?
- [ ] Backup/restore đã test chưa?
- [ ] Migration schema lớn chạy thế nào?
- [ ] Observability: slow query, pool wait, lock, replication lag có đo không?

### Kết luận

Database tốt nhất là database khớp với access pattern và invariant của hệ thống. SQL là mặc định rất mạnh cho core business data; các storage khác nên được thêm khi workload có lý do rõ: cache, search, analytics, event log hoặc file storage.

---

[← 12. Consistency Models](./12-consistency-models.md) | [14. Mở rộng hệ thống →](./14-scaling-lb-cache-queue.md)
