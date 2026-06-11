[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 7. Transactions & Isolation

> **TL;DR:** Transaction gom nhiều thao tác thành một đơn vị commit/rollback. ACID giúp hệ thống giữ dữ liệu bền và tránh một phần lỗi concurrency, nhưng isolation level quyết định chính xác transaction này thấy gì từ transaction khác. Read Committed đủ cho nhiều CRUD thông thường. Snapshot Isolation/Repeatable Read giúp đọc ổn định hơn nhưng vẫn có thể gặp write skew. Serializable là mức dễ reason nhất về correctness, nhưng có thể tốn chi phí hơn và cần retry khi conflict.

Transaction không làm business logic tự đúng. Nó chỉ cung cấp cơ chế để nhiều thao tác dữ liệu được thực thi trong một phạm vi có quy tắc rõ.

### Ví dụ cơ bản

Chuyển tiền cần hai update cùng thành công hoặc cùng rollback.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100000 WHERE id = 'A';
UPDATE accounts SET balance = balance + 100000 WHERE id = 'B';
COMMIT;
```

Nếu crash sau khi trừ tài khoản A nhưng trước khi cộng tài khoản B, hệ thống không được để tiền biến mất. Transaction giúp database rollback hoặc recover về trạng thái đã commit hợp lệ.

### ACID

| Chữ | Nghĩa | Điểm cần hiểu đúng |
|-----|------|--------------------|
| **Atomicity** | All-or-nothing | Không có trạng thái commit nửa vời |
| **Consistency** | Giữ invariant hợp lệ | Database enforce constraint; application vẫn phải định nghĩa rule nghiệp vụ |
| **Isolation** | Transaction đồng thời không phá nhau theo mức đã chọn | Đây là phần dễ gây bug nhất |
| **Durability** | Commit rồi thì không mất khi crash thông thường | Thường dựa vào WAL/redo log/replication tùy hệ |

Từ "Consistency" trong ACID khác với "Consistency" trong CAP. ACID consistency là giữ invariant dữ liệu; CAP consistency thường nói tới linearizability.

### Isolation Levels

Tên isolation level có thể khác nhau giữa database. Đừng chỉ đọc tên; hãy đọc behavior của database cụ thể.

| Level | Chặn được | Vẫn có thể gặp | Ghi chú |
|-------|-----------|----------------|---------|
| **Read Uncommitted** | Ít nhất | Dirty read | Hiếm khi nên dùng |
| **Read Committed** | Dirty read | Non-repeatable read, phantom, write skew | Mặc định của PostgreSQL/Oracle |
| **Repeatable Read / Snapshot Isolation** | Non-repeatable read trong transaction | Write skew trong nhiều hệ | MySQL InnoDB `REPEATABLE READ` không giống hệt PostgreSQL |
| **Serializable** | Các anomaly như chạy song song sai thứ tự | Transaction abort/retry khi conflict | Dễ reason nhất về correctness |

### Read Committed

Mỗi statement chỉ thấy dữ liệu đã commit tại thời điểm statement đó bắt đầu.

```
T1: UPDATE balance = 500 nhưng chưa commit
T2: SELECT balance -> thấy giá trị cũ đã commit
T1: COMMIT
T2: SELECT balance -> có thể thấy 500
```

Read Committed chặn dirty read, nhưng cùng một transaction có thể đọc cùng một row hai lần ra hai kết quả nếu transaction khác commit ở giữa.

**Hợp khi:**

- CRUD thông thường.
- Query ngắn.
- Logic ghi dùng atomic update hoặc constraint rõ.

### Snapshot Isolation / Repeatable Read

Transaction đọc từ một snapshot nhất quán.

```
T1 bắt đầu khi balance = 100
T2 update balance = 200 và commit
T1 đọc lại balance -> vẫn thấy 100 trong snapshot của T1
```

Database thường implement bằng MVCC: giữ nhiều version của row, transaction chỉ thấy version phù hợp với snapshot của nó.

Snapshot giúp report hoặc workflow đọc nhiều lần ổn định hơn, nhưng không tự chặn mọi race condition.

### Serializable

Serializable đảm bảo kết quả tương đương một thứ tự chạy tuần tự nào đó của các transaction.

Điểm quan trọng: serializable không nhất thiết nghĩa là database chạy từng transaction một. Database có thể chạy song song, nhưng phải đảm bảo kết quả cuối giống như có một thứ tự tuần tự hợp lệ.

**Đánh đổi:**

- Có thể block nhiều hơn hoặc abort transaction khi conflict.
- Application phải retry transaction bị serialization failure.
- Chi phí phụ thuộc workload và database implementation.

### Race Condition 1: Lost Update

```
T1: READ balance = 100
T2: READ balance = 100
T1: WRITE balance = 150
T2: WRITE balance = 130

Kết quả: update của T1 bị mất
```

Cách tránh:

```sql
UPDATE accounts
SET balance = balance + 50
WHERE id = 'A';
```

Hoặc dùng:

- `SELECT ... FOR UPDATE`
- optimistic locking với version column
- compare-and-set
- unique/foreign/check constraint khi invariant biểu diễn được bằng constraint

### Race Condition 2: Write Skew

Write skew nguy hiểm vì hai transaction ghi vào hai row khác nhau nhưng phá cùng một invariant.

```
Business rule: luôn phải có ít nhất 1 bác sĩ on-call.

T1 Alice:
  SELECT count(on_call=true) -> 2
  UPDATE alice SET on_call=false

T2 Bob:
  SELECT count(on_call=true) -> 2
  UPDATE bob SET on_call=false

Kết quả: không còn ai on-call
```

Snapshot Isolation có thể cho cả hai transaction commit vì chúng ghi vào hai row khác nhau.

Cách tránh:

- Dùng Serializable và retry khi conflict.
- Lock đúng phạm vi đại diện cho invariant.
- Thiết kế constraint/materialized row để biến invariant thành một row/constraint có thể lock.

Pattern nhận diện write skew:

1. Transaction đọc một điều kiện tổng quát.
2. Dựa vào kết quả đọc để quyết định ghi.
3. Ghi vào object khác với object đã đọc hoặc ghi vào một phần của tập điều kiện.

Ví dụ: đặt phòng, lịch trực, quota, inventory reservation nhiều điều kiện.

### Race Condition 3: Phantom

Phantom xảy ra khi transaction đọc một tập row theo điều kiện, transaction khác insert/delete row làm thay đổi tập đó.

```
T1: SELECT * FROM bookings WHERE room_id=1 AND time overlaps 10:00-11:00
    -> không có booking

T2: INSERT booking room_id=1 time 10:30-10:45
T2: COMMIT

T1: INSERT booking room_id=1 time 10:00-11:00
```

Nếu không có constraint/lock/isolation phù hợp, có thể double-book.

Cách tránh tùy database:

- Serializable.
- Predicate/range locks.
- Exclusion constraint nếu database hỗ trợ, ví dụ PostgreSQL cho một số bài toán booking.
- Thiết kế dữ liệu theo slot cố định và unique constraint.

### Implement Serializable

**Two-Phase Locking (2PL)**

2PL là cách pessimistic: transaction lấy lock trước khi đọc/ghi và giữ lock tới cuối transaction.

```
Phase 1: acquire locks
Phase 2: release locks sau COMMIT/ROLLBACK
```

Ưu điểm: conflict bị chặn sớm.

Nhược điểm: lock contention, deadlock, read có thể block write và write có thể block read.

**Serializable Snapshot Isolation (SSI)**

SSI là cách optimistic: transaction chạy trên snapshot, database theo dõi dependency/conflict và abort transaction nếu commit sẽ tạo lịch sử không serializable.

PostgreSQL dùng SSI cho isolation level `SERIALIZABLE`.

```
1. Transaction đọc/ghi trên snapshot
2. Database track read/write dependencies
3. Khi phát hiện dangerous structure
4. Abort một transaction
5. Application retry
```

Ưu điểm: đọc thường không block ghi.

Nhược điểm: transaction có thể abort, nhất là khi conflict cao hoặc transaction dài.

### Chọn isolation level

| Use case | Gợi ý |
|----------|-------|
| CRUD thông thường, không invariant phức tạp | Read Committed |
| Report cần snapshot ổn định | Repeatable Read/Snapshot |
| Atomic increment/decrement một row | Atomic SQL update + constraint |
| Booking, quota, lịch trực, invariant nhiều row | Serializable hoặc lock/constraint thiết kế rõ |
| Payment/ledger | Constraint chặt, transaction rõ, thường cần Serializable hoặc mô hình append-only ledger được kiểm soát |

Rule thực tế:

- Bắt đầu từ invariant nghiệp vụ, không bắt đầu từ tên isolation level.
- Dùng constraint database khi có thể.
- Nếu dùng Serializable/optimistic locking, code phải retry đúng cách.
- Transaction càng dài, rủi ro conflict và lock contention càng cao.

### Checklist

- [ ] Invariant nào bắt buộc luôn đúng?
- [ ] Invariant đó có thể enforce bằng constraint không?
- [ ] Có read-then-write pattern không?
- [ ] Có write skew/phantom risk không?
- [ ] Nếu transaction abort do conflict, application có retry an toàn không?
- [ ] Có external side effect nằm trong transaction không? Nếu có, cần outbox/idempotency.

### Kết luận

Transaction là công cụ để kiểm soát concurrency, không phải lá chắn tự động cho mọi bug. Muốn chọn isolation đúng, hãy xác định invariant cần bảo vệ, race condition có thể xảy ra, và chi phí retry/lock mà hệ thống chấp nhận được.

---

[← 6. Partitioning](./06-partitioning.md) | [8. Distributed Problems →](./08-distributed-problems.md)
