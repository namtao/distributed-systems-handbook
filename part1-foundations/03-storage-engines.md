[← Trang chủ](../README.md) | **Phần I — Nền tảng**

## 3. Database lưu dữ liệu thế nào bên trong?

> **TL;DR:** Storage engine là phần quyết định database ghi dữ liệu xuống disk, tìm dữ liệu bằng index, phục hồi sau crash và xử lý dữ liệu cũ như thế nào. Hash index đơn giản và nhanh cho key-value nhỏ. LSM-Tree tối ưu write bằng cách ghi tuần tự rồi compact sau. B-Tree cân bằng đọc/ghi và là lựa chọn phổ biến cho database quan hệ như PostgreSQL/MySQL. Với analytics, column-oriented storage lại tối ưu theo hướng khác: đọc ít cột nhưng rất nhiều rows.

Ở phần 2, ta nói về **data model**: dữ liệu trông như bảng, document hay graph. Phần này nói về tầng thấp hơn: khi bạn `INSERT`, `UPDATE`, `SELECT`, database thực sự làm gì với disk và memory.

Storage engine phải trả lời 4 câu hỏi:

1. **Write path:** khi ghi dữ liệu, ghi vào đâu trước?
2. **Read path:** khi đọc dữ liệu, tìm key bằng cách nào?
3. **Crash recovery:** nếu server chết giữa chừng, dữ liệu đã commit có mất không?
4. **Maintenance:** dữ liệu cũ, duplicate, fragmented được dọn thế nào?

### So sánh nhanh

| Engine / Layout | Cách nghĩ | Mạnh nhất khi | Điểm đau |
|-----------------|-----------|---------------|----------|
| **Hash index** | Map key -> offset trong file append-only | Key-value đơn giản, lookup theo key | Index phải fit RAM, không range query |
| **LSM-Tree** | Ghi vào memory, flush thành sorted files, compact nền | Write-heavy workload, ghi tuần tự | Read có thể phải check nhiều nơi, compaction ảnh hưởng latency |
| **B-Tree** | Cây cân bằng, mỗi node là một page trên disk | General purpose OLTP, read predictable, range query tốt | Update có random I/O, page split, fragmentation |
| **Column-oriented** | Lưu theo cột thay vì theo row | OLAP/analytics scan nhiều rows, ít cột | Không hợp cho transaction nhỏ cập nhật từng row liên tục |

### Tại sao disk layout quan trọng?

Điểm khác biệt lớn nhất là **ghi tuần tự** so với **ghi ngẫu nhiên**.

```
Ghi tuần tự:
  append vào cuối file
  disk/SSD xử lý dễ hơn

Ghi ngẫu nhiên:
  sửa nhiều vị trí khác nhau
  dễ tốn seek, page write, cache miss
```

Các con số benchmark thay đổi theo phần cứng, nhưng quy luật chung vẫn giữ: sequential I/O thường rẻ hơn random I/O. Vì vậy nhiều storage engine cố biến random writes thành sequential writes, rồi trả giá bằng compaction, read amplification hoặc space amplification.

Ba khái niệm hay gặp:

| Khái niệm | Nghĩa |
|-----------|------|
| **Read amplification** | Một logical read phải đọc nhiều file/page bên dưới |
| **Write amplification** | Một logical write khiến dữ liệu bị ghi lại nhiều lần |
| **Space amplification** | Disk chứa nhiều dữ liệu phụ: version cũ, tombstone, fragmentation |

### 1. Hash Index

**Ý tưởng:** ghi mọi update vào cuối file. Trong memory giữ một hash map từ key đến vị trí mới nhất trong file.

```
FILE append-only:
  [offset 0]   key=user:1, value={"name":"Nam","age":25}
  [offset 60]  key=user:2, value={"name":"Hoa","age":28}
  [offset 120] key=user:1, value={"name":"Nam","age":26}

IN-MEMORY HASH MAP:
  user:1 -> offset 120
  user:2 -> offset 60
```

**Write path:**

1. Append record mới vào cuối file.
2. Update hash map trong memory để trỏ key tới offset mới.

**Read path:**

1. Tra key trong hash map.
2. Jump tới offset trong file.
3. Đọc value.

**Compaction:** vì file append-only giữ cả version cũ, database phải định kỳ merge segment và bỏ record đã lỗi thời.

```
Trước compaction:
  user:1 = Nam 25
  user:2 = Hoa 28
  user:1 = Nam 26

Sau compaction:
  user:2 = Hoa 28
  user:1 = Nam 26
```

**Hợp khi:**

- Query gần như chỉ là `get(key)` và `put(key, value)`.
- Key set đủ nhỏ để index fit vào RAM.
- Không cần range query như `WHERE created_at BETWEEN ...`.

**Không hợp khi:**

- Có hàng tỉ key khiến hash map quá lớn.
- Cần scan theo thứ tự key.
- Cần query nhiều chiều.

Hash index cho thấy một ý tưởng nền tảng: **append thì rất nhanh, nhưng phải có cơ chế dọn dữ liệu cũ.**

### 2. LSM-Tree

**LSM-Tree** cũng tận dụng append/sequential write, nhưng hỗ trợ dữ liệu sorted để query linh hoạt hơn hash index.

Luồng chính:

```
Write
  -> WAL để chống mất dữ liệu khi crash
  -> Memtable trong memory
  -> flush thành SSTable trên disk khi đủ lớn
  -> compaction merge SSTables ở background

Read
  -> tìm trong Memtable
  -> tìm trong SSTables mới nhất đến cũ hơn
  -> dùng Bloom filter để bỏ qua file chắc chắn không có key
```

**Memtable:** cấu trúc dữ liệu trong RAM, thường giữ keys theo thứ tự.

**SSTable:** Sorted String Table, file immutable trên disk, keys đã sorted.

**Bloom filter:** cấu trúc xác suất trả lời "key này chắc chắn không có" hoặc "có thể có". Nó giúp tránh đọc những SSTable không liên quan.

Ví dụ sparse index trong SSTable:

```
SSTable keys đã sorted:
  handbag   -> offset 0
  hammer    -> offset 64
  handsome  -> offset 128
  hardware  -> offset 192
  headache  -> offset 256

Sparse index chỉ giữ vài mốc:
  hammer   -> offset 64
  hardware -> offset 192

Tìm "handsome":
  nằm giữa "hammer" và "hardware"
  -> seek tới offset 64
  -> scan một đoạn ngắn
```

Vì SSTable sorted, index không cần lưu mọi key. Đây là cách tiết kiệm RAM.

**Compaction:** merge nhiều SSTable nhỏ thành SSTable lớn hơn, bỏ value cũ và tombstone.

```
Level 0: file mới flush, có thể overlap key
Level 1: file lớn hơn, ít overlap hơn
Level 2: lớn hơn nữa

Compaction:
  merge Level N xuống Level N+1
  giữ version mới nhất của mỗi key
```

**Hợp khi:**

- Workload ghi nhiều: logs, events, metrics, time-series, write-heavy key-value.
- Muốn biến nhiều random writes thành sequential writes.
- Chấp nhận background compaction.

**Đánh đổi:**

- Read có thể phải kiểm tra nhiều level/file.
- Compaction có thể gây I/O spike và làm xấu tail latency.
- Một write có thể bị ghi lại nhiều lần qua các level: đây là write amplification.

Nói ngắn gọn: **LSM-Tree đổi write throughput lấy compaction và read amplification.**

### 3. B-Tree

**B-Tree** là cấu trúc index phổ biến trong PostgreSQL, MySQL/InnoDB và nhiều relational database.

Ý tưởng: dữ liệu được giữ sorted trong một cây cân bằng. Mỗi node thường tương ứng với một page trên disk.

```
              [50 | 100]
             /    |     \
      [10|30]  [60|80]  [110|130]
        |         |          |
      leaves    leaves     leaves
```

**Read path:**

1. Bắt đầu từ root.
2. So sánh key để chọn nhánh.
3. Đi xuống leaf chứa key hoặc range cần tìm.

Vì mỗi page chứa nhiều keys, cây thường thấp. Một index rất lớn vẫn có thể chỉ cần vài bước từ root đến leaf, nhất là khi các page nóng đã nằm trong cache.

**Write path:**

1. Ghi WAL trước để đảm bảo recovery.
2. Sửa page trong memory.
3. Dirty page được flush xuống disk sau.
4. Nếu page đầy, database split page và cập nhật cây.

**WAL (Write-Ahead Log):** database ghi log trước khi sửa page chính.

```
Update user:1 = "Nam"

1. Append WAL record: UPDATE user:1
2. Sửa B-Tree page trong memory
3. Flush dirty page xuống disk ở background

Nếu crash sau bước 1:
  restart -> replay WAL -> khôi phục update đã commit
```

WAL cũng thường được dùng cho replication, ví dụ primary gửi WAL sang standby để replay.

**Hợp khi:**

- Workload OLTP thông thường: đọc/ghi từng row, transaction ngắn.
- Cần range query tốt: `ORDER BY`, `BETWEEN`, pagination theo index.
- Cần latency đọc predictable hơn.

**Đánh đổi:**

- Update có thể chạm vào page ở nhiều vị trí khác nhau, tạo random I/O.
- Page split và fragmentation cần maintenance như vacuum/reindex tùy database.
- Write throughput thường không bằng LSM trong workload ghi cực nặng.

Nói ngắn gọn: **B-Tree cân bằng hơn: đọc tốt, range query tốt, transaction tốt, nhưng write-heavy cực đoan không phải điểm mạnh nhất.**

### LSM-Tree vs B-Tree

| Câu hỏi | LSM-Tree | B-Tree |
|---------|----------|--------|
| Ghi nhiều liên tục thì sao? | Rất hợp vì ghi tuần tự | Có thể kém hơn vì random page updates |
| Đọc một key thì sao? | Có thể phải check nhiều level | Thường predictable hơn |
| Range query thì sao? | Tốt vì SSTable sorted | Rất tốt vì leaf pages sorted |
| Có background work không? | Compaction là phần cốt lõi | Vacuum/reindex/page cleanup tùy DB |
| Tail latency dễ bị gì? | Compaction spike | Lock/contention/page split/cache miss |
| Ví dụ | RocksDB, LevelDB, Cassandra, HBase | PostgreSQL, MySQL/InnoDB |

Không nên hiểu là engine nào "nhanh hơn". Câu đúng hơn là: **nhanh hơn cho workload nào?**

### OLTP vs OLAP

Storage engine cho transaction hằng ngày và storage engine cho analytics thường được tối ưu theo hai hướng khác nhau.

| | OLTP | OLAP |
|-|------|------|
| **Mục đích** | Phục vụ giao dịch của app | Phân tích dữ liệu |
| **Query** | Nhiều query nhỏ, latency thấp | Ít query hơn nhưng scan rất nhiều rows |
| **Ghi** | Insert/update/delete liên tục | Load batch/stream, ít update từng row |
| **Dữ liệu đọc** | Vài row, nhiều cột | Rất nhiều row, một số cột |
| **Ví dụ** | PostgreSQL, MySQL, DynamoDB | BigQuery, Snowflake, Redshift, ClickHouse |

Ví dụ OLTP:

```sql
SELECT * FROM orders WHERE id = 123;
UPDATE inventory SET quantity = quantity - 1 WHERE product_id = 456;
```

Ví dụ OLAP:

```sql
SELECT product_id, SUM(amount)
FROM orders
WHERE created_at >= '2026-01-01'
GROUP BY product_id;
```

OLTP cần trả lời nhanh cho từng user. OLAP cần scan nhiều dữ liệu để trả lời câu hỏi phân tích.

### Row-oriented vs Column-oriented

Database OLTP thường lưu theo row, vì app hay đọc/cập nhật cả row.

```
Row-oriented:
  [id=1, date=..., product=A, qty=2, price=10]
  [id=2, date=..., product=B, qty=1, price=20]
```

Nếu query chỉ cần `product` và `price`, row storage vẫn có thể phải đọc nhiều dữ liệu không cần thiết.

Column-oriented storage lưu từng cột riêng:

```
ids:      [1, 2, 3, ...]
dates:    [2026-01-01, 2026-01-01, 2026-01-02, ...]
products: [A, B, A, ...]
prices:   [10, 20, 15, ...]
```

Query analytics thường chỉ cần vài cột, nên column store có thể đọc ít bytes hơn rất nhiều.

Column store còn nén tốt vì dữ liệu cùng cột có cùng kiểu và hay lặp lại.

**Run-length encoding (RLE):**

```
Thay vì: [1, 1, 1, 1, 1, 0, 0, 0, 1, 1]
Lưu:     [5 x 1, 3 x 0, 2 x 1]
```

**Bitmap encoding:**

```
Column "product" có 3 giá trị: Coca, Pepsi, Fanta

Coca:  1 0 0 1 0 0 1 1 0
Pepsi: 0 1 0 0 1 0 0 0 1
Fanta: 0 0 1 0 0 1 0 0 0

WHERE product = 'Coca'
  -> load bitmap Coca
  -> kết hợp với điều kiện khác bằng bitwise operations
```

Nói ngắn gọn: **row storage hợp cho giao dịch nhỏ; column storage hợp cho scan phân tích lớn.**

### Materialized Views

Một cách tăng tốc analytics là tính trước kết quả hay dùng.

```sql
CREATE MATERIALIZED VIEW sales_by_product AS
SELECT product_id, SUM(amount) AS total_sales
FROM orders
GROUP BY product_id;

SELECT *
FROM sales_by_product
WHERE product_id = 123;
```

Đọc từ materialized view nhanh vì kết quả đã được pre-compute. Đánh đổi là phải refresh view khi dữ liệu gốc thay đổi, và phải chấp nhận dữ liệu có thể không hoàn toàn realtime tùy cách refresh.

### Checklist chọn storage

| Nếu workload chủ yếu là... | Nghiêng về |
|----------------------------|------------|
| `get(key)` / `put(key)` đơn giản | Hash index hoặc key-value engine |
| Ghi rất nhiều, đọc theo key/range chấp nhận compaction | LSM-based engine |
| Transaction ngắn, query linh hoạt, range query tốt | B-Tree-based OLTP database |
| Scan nhiều rows để phân tích, chỉ đọc vài cột | Column-oriented OLAP database |
| Query đã biết trước và rất tốn CPU | Materialized view / pre-aggregation |

### Kết luận

Storage engine là một chuỗi đánh đổi:

- Muốn ghi nhanh hơn thì thường phải chấp nhận compaction hoặc read amplification.
- Muốn đọc predictable hơn thì thường phải trả giá ở random writes và page maintenance.
- Muốn analytics nhanh thì layout theo column thường hợp hơn layout theo row.

Không có storage engine tốt nhất cho mọi việc. Hãy bắt đầu từ read path, write path, latency mục tiêu và kiểu query quan trọng nhất.

---

[← 2. Data Models](./02-data-models.md) | [4. Encoding & Dataflow →](./04-encoding-dataflow.md)
