[← Trang chủ](../README.md) | **Phần I — Nền tảng**

## 3. Database lưu dữ liệu thế nào bên trong?

> **TL;DR:** Mục này giải thích cơ chế hoạt động bên trong của các storage engine phổ biến: Hash Index (đơn giản, in-memory), LSM-Tree (tối ưu cho write như Cassandra/RocksDB), và B-Tree (cân bằng đọc/ghi như PostgreSQL/MySQL). Ngoài ra, mục này còn phân biệt OLTP (giao dịch hàng ngày) với OLAP (phân tích dữ liệu) và giải thích tại sao column-oriented storage nhanh hơn 10-100x cho analytics. Đây là kiến thức ít ai biết nhưng giúp bạn hiểu tại sao các database có performance đặc trưng khác nhau và chọn đúng công cụ.

Đây là kiến thức ít ai biết nhưng giúp bạn hiểu tại sao PostgreSQL và Cassandra có performance đặc trưng khác nhau.

### Tại sao storage engine quan trọng?

**Ghi tuần tự (sequential write) vs ghi ngẫu nhiên (random write):**
```
HDD sequential write:  ~200 MB/s
HDD random write:        ~1 MB/s   ← 200x chậm hơn!
SSD sequential write:  ~500 MB/s
SSD random write:       ~100 MB/s  ← 5x chậm hơn
```

Design tốt = minimize random I/O.

### Hash Index (Bitcask) — Đơn giản nhất

**Cách hoạt động:**
```
FILE (append-only trên disk):
  [offset 0]   key=user:1, value={"name":"Nam","age":25}
  [offset 60]  key=user:2, value={"name":"Hoa","age":28}
  [offset 120] key=user:1, value={"name":"Nam","age":26}  ← update

IN-MEMORY HASH MAP:
  user:1 → offset 120   ← trỏ đến version mới nhất
  user:2 → offset 60
```

**Đọc:** tra hash map → jump đến offset → đọc value (1 disk seek)
**Ghi:** append vào cuối (sequential!) → update hash map

**Compaction:** Định kỳ merge segments, chỉ giữ value mới nhất → tránh file phình to mãi.

**Giới hạn:** Hash map phải fit vào RAM → không phù hợp khi có hàng tỉ keys; không hỗ trợ range queries.

### LSM-Tree (LevelDB, RocksDB, Cassandra) — Write-optimized

**Ý tưởng:** Gom writes vào memory, flush ra disk khi đủ lớn, giữ sorted.

```
Write → Memtable (Red-Black tree trong RAM, tự sorted)
           ↓ khi Memtable đủ lớn (~4MB)
        Flush ra SSTable (Sorted String Table) trên disk

Read  → Tìm trong Memtable → Level 0 SSTables → Level 1 → ...

Background: Compact & merge SSTables (giảm số file, xóa data cũ)
```

**SSTable:** File trên disk, keys đã sorted → cho phép sparse index (không cần index mọi key).

**Bloom Filter:** Trước khi tìm trong SSTable, hỏi bloom filter "key này có tồn tại không?" → tránh disk read không cần thiết.

**Ưu điểm:** Writes rất nhanh (sequential), space efficient.
**Nhược điểm:** Reads có thể phải check nhiều SSTables.

**LSM-Tree Compaction Levels:**
```
Level 0: Mới flush từ Memtable (10MB, vài files, có thể overlap keys)
Level 1: Nhỏ (~100MB, không overlap keys)
Level 2: ~1GB
Level 3: ~10GB
Level 4: ~100GB
Level 5: ~1TB

Compaction: Level N đầy → merge xuống Level N+1
→ Đảm bảo mỗi level không overlap → đọc mỗi key chỉ cần check 1 file/level
```

**Write amplification:** 1 write lên Memtable → flush ra L0 → compact xuống L1 → compact xuống L2...
→ Data thực sự được ghi nhiều lần (tiêu tốn SSD write endurance, I/O).
→ RocksDB write amplification ≈ 10-30× (1 byte user data → 10-30 bytes disk write).

**Sparse Index trong SSTable:**
```
SSTable file (keys đã sorted):
  handbag   → offset 0
  hammer    → offset 64     ← Index này
  handsome  → offset 128
  hardware  → offset 192    ← Index này
  headache  → offset 256

Sparse index chỉ lưu một số keys:
  hammer   → offset 64
  hardware → offset 192

Tìm "handsome": nằm giữa "hammer" (64) và "hardware" (192)
→ Scan từ offset 64 → tìm "handsome"
→ Không cần index MỌI key → tiết kiệm RAM
```

### B-Tree (PostgreSQL, MySQL) — Cân bằng nhất

**Ý tưởng:** Cây cân bằng, mỗi node là một "page" (~4KB), data sorted.

```
              [50 | 100]                ← Root
             /    |    \
      [10|30]  [60|80]  [110|130]      ← Branch nodes
     /  |  \    ...       ...
  Leaves (actual data)
```

**Đọc:** Đi từ root → so sánh key → đến leaf. Với B-tree 4 levels, branching factor 500: 500⁴ = 62.5 tỉ entries, chỉ cần **4 disk reads!**

**WAL (Write-Ahead Log):** Ghi vào WAL trước khi sửa page. Nếu crash → recover từ WAL. Đảm bảo Durability (ACID).

**Chi tiết WAL:**
```
Write "user:1 → Nam":
  1. Ghi WAL record: [LSN=5, TXN=42, UPDATE user:1, value=Nam]  ← ghi trước
  2. Sửa B-Tree page trong memory
  3. Flush dirty page ra disk (background)

Nếu crash sau bước 1, trước bước 3:
  → Khi restart, replay WAL từ checkpoint → apply lại bước 2
  → Data không mất
```
WAL cũng dùng cho replication (PostgreSQL WAL shipping → standby servers nhận WAL và apply).

### So sánh LSM-Tree vs B-Tree

| | LSM-Tree | B-Tree |
|--|---------|--------|
| **Write** | ✅ Rất nhanh (sequential) | Trung bình (random I/O) |
| **Read** | Có thể chậm hơn (nhiều levels) | ✅ Nhanh và predictable |
| **Space** | ✅ Tốt (compact) | Có fragmentation |
| **Range query** | Tốt | ✅ Tốt |
| **Phù hợp** | Write-heavy | General purpose |
| **Ví dụ** | Cassandra, RocksDB, HBase | PostgreSQL, MySQL |

### OLTP vs OLAP — Hai thế giới khác nhau

| | OLTP | OLAP |
|-|------|------|
| **Mục đích** | Giao dịch hàng ngày | Phân tích dữ liệu |
| **Queries** | Nhiều, nhỏ, random access | Ít nhưng scan hàng tỉ rows |
| **Users** | End users | Data analysts |
| **DB** | PostgreSQL, MySQL | BigQuery, Redshift, Snowflake |

**Column-oriented storage (OLAP optimization):**
```
Row-oriented: [id, date, product, qty, price] [id, date, product, qty, price] ...
              → Đọc cả row dù chỉ cần 2 cột

Column-oriented: [all dates] [all products] [all prices] ...
                → Chỉ đọc columns cần thiết → nhanh hơn 10-100x cho analytics
```

**Compression trong column-oriented storage:**

Vì một cột chứa cùng loại data → có nhiều giá trị lặp lại → **nén rất hiệu quả**.

*Bitmap encoding:*
```
Column "product" có 3 giá trị: Coca, Pepsi, Fanta
Thay vì lưu strings, lưu bitmaps:

Coca:  1 0 0 1 0 0 1 1 0  (1 = có Coca ở vị trí đó)
Pepsi: 0 1 0 0 1 0 0 0 1
Fanta: 0 0 1 0 0 1 0 0 0

Query WHERE product = 'Coca':
→ Chỉ cần load bitmap Coca → bitwise AND với điều kiện khác
→ Cực nhanh với bitwise operations (CPU xử lý 64 bits cùng lúc)
```

*Run-length encoding (RLE):*
```
Thay vì: [1, 1, 1, 1, 1, 0, 0, 0, 1, 1]
Lưu:     [5×1, 3×0, 2×1]  ← nhỏ hơn nhiều khi có chuỗi dài
```

**Materialized Views:**
```sql
-- Thay vì tính toán lại mỗi lần:
SELECT product, SUM(sales) FROM orders GROUP BY product;

-- Lưu kết quả vào materialized view (pre-computed):
CREATE MATERIALIZED VIEW sales_by_product AS
    SELECT product, SUM(sales) FROM orders GROUP BY product;

-- Đọc từ view: cực nhanh (đã tính sẵn)
SELECT * FROM sales_by_product WHERE product = 'Coca';
-- Nhược điểm: phải refresh khi data thay đổi
```

---

[← Dữ liệu được mô hình hóa như thế nào?](./02-data-models.md) | [Tiếp theo: Dữ liệu được mã hóa và truyền đi thế nào? →](./04-encoding-dataflow.md)
