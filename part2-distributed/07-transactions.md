[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 7. Transactions & Isolation

> **TL;DR:** Transaction nhóm nhiều thao tác thành một đơn vị all-or-nothing, đảm bảo ACID. Isolation level quyết định mức độ các transactions đồng thời cô lập nhau — từ Read Uncommitted (yếu nhất, gần như không ai dùng) đến Serializable (mạnh nhất). Race conditions nguy hiểm nhất là Write Skew: Snapshot Isolation vẫn có thể sai, còn Serializable hoặc constraint/lock được thiết kế đúng mới chặn được. PostgreSQL hiện đại dùng SSI (Serializable Snapshot Isolation) để đạt Serializable mà không block reads trong trường hợp thông thường.

### Transaction là gì?

Nhóm các thao tác được thực hiện như **một đơn vị duy nhất — tất cả thành công hoặc tất cả thất bại**.

**Ví dụ chuyển tiền:**
```sql
BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 100000 WHERE id = 'A';
  UPDATE accounts SET balance = balance + 100000 WHERE id = 'B';
COMMIT;
```
Nếu crash sau UPDATE A nhưng trước UPDATE B → không có transaction: tiền biến mất! Với transaction: rollback về trạng thái ban đầu.

### ACID

| Chữ | Tên | Nghĩa |
|-----|-----|-------|
| **A** | Atomicity | All or nothing — tất cả thành công hoặc tất cả rollback |
| **C** | Consistency | Đây là trách nhiệm của APPLICATION (check business rules) |
| **I** | Isolation | Transactions đồng thời không thấy "công việc dở" của nhau |
| **D** | Durability | Sau khi commit, data không mất dù crash ngay sau đó |

### Isolation Levels (từ yếu → mạnh)

**Read Uncommitted:** Đọc được data chưa commit. **Dirty read.** Gần như không ai dùng.

**Read Committed (mặc định PostgreSQL, Oracle):**
```
T1: UPDATE balance = 500 (chưa commit)
T2: SELECT balance → 200 (giá trị đã commit cũ)   ✅ không dirty read
T1: COMMIT
T2: SELECT balance → 500 (lần đọc này thấy giá trị mới)
```
Vẫn có: Non-repeatable reads (cùng query 2 lần ra 2 kết quả trong 1 transaction).

**Snapshot Isolation / Repeatable Read (mặc định MySQL InnoDB):**
Transaction thấy snapshot nhất quán tại thời điểm bắt đầu — mọi lần đọc trong cùng transaction đều thấy cùng dữ liệu.

*Implement bằng MVCC (Multi-Version Concurrency Control):* DB giữ nhiều versions của mỗi row, đánh dấu bằng transaction ID. Mỗi transaction chỉ thấy versions đã commit trước khi nó bắt đầu.

**Serializable (mạnh nhất):** Kết quả tương đương một thứ tự chạy tuần tự nào đó. Đây là mức isolation dễ reason nhất về correctness, nhưng có thể tốn chi phí hơn hoặc phải retry nhiều hơn khi conflict cao.

### Khi nào chọn Isolation Level nào?

| Use case | Level | Lý do |
|---------|-------|-------|
| Inventory decrement 1 SKU | Read Committed + atomic conditional update, hoặc lock row | `UPDATE ... SET stock = stock - 1 WHERE stock > 0` tránh lost update |
| Inventory/reservation nhiều điều kiện | Serializable hoặc explicit locks/constraints | Tránh oversell/write skew trên nhiều rows |
| Bank transfer | Serializable hoặc lock/constraint rất rõ | Sai lệch tiền là thảm họa |
| Social feed reads | Read Committed | Default đủ tốt |
| Report generation | Repeatable Read | Nhất quán trong 1 query lớn |

**Rule of thumb:** Bắt đầu với Read Committed (PostgreSQL default). Nâng lên Serializable khi có write skew risk. Tránh Read Uncommitted.

### Race Conditions cần biết

**Lost Update:**
```
T1: READ balance=100
T2: READ balance=100
T1: WRITE balance = 100 + 50 = 150
T2: WRITE balance = 100 + 30 = 130   ← T1's +50 bị MẤT!
```
*Fix:* Atomic operations (`UPDATE SET balance = balance + 50`), `SELECT FOR UPDATE`, compare-and-set.

**Write Skew (khó hơn):**
```
Business rule: Luôn có ≥1 bác sĩ on-call.

T1 (Alice): SELECT count(on_call=true) = 2 → OK
T2 (Bob):   SELECT count(on_call=true) = 2 → OK
T1: UPDATE alice.on_call = false
T2: UPDATE bob.on_call  = false
Kết quả: không ai on-call!
```
Alice và Bob ghi vào **objects khác nhau** nên lock từng row bác sĩ có thể không đủ nếu không lock đúng phạm vi điều kiện. Cách tổng quát ở mức database isolation là **Serializable**. Cách khác là thiết kế constraint/materialized row hoặc explicit lock đại diện cho invariant "luôn có ít nhất một bác sĩ on-call".

Pattern write skew:
1. SELECT để kiểm tra điều kiện
2. Quyết định dựa vào kết quả SELECT
3. INSERT/UPDATE/DELETE

Các ví dụ: đặt phòng (double-booking), username unique, trò chơi nhiều người cùng vị trí.

### Cách implement Serializability

**2PL — Two-Phase Locking (Cách truyền thống):**

Đây là cách truyền thống để đạt serializability trong nhiều hệ quản trị database: lock trước khi đọc/ghi, giữ lock đến cuối transaction. PostgreSQL hiện đại không dùng 2PL làm cơ chế Serializable chính; nó dùng SSI. MySQL InnoDB dùng MVCC kết hợp locking/next-key locks cho nhiều trường hợp.

```
Phase 1 (Expanding): Acquire locks
  - Muốn READ row X → acquire shared lock (S-lock)
  - Muốn WRITE row X → acquire exclusive lock (X-lock)
  - S-lock: nhiều transactions có thể hold cùng lúc
  - X-lock: chỉ 1 transaction được hold, block tất cả S-lock và X-lock khác

Phase 2 (Shrinking): Release locks — chỉ sau COMMIT/ROLLBACK
```

**Hệ quả của 2PL:**
```
T1 đang read X (S-lock)
T2 muốn write X → phải CHỜ T1 commit/rollback → ...

T1 đang write X (X-lock)
T2 muốn read X → phải CHỜ T1 commit/rollback → ...
```
→ **Deadlock** có thể xảy ra: T1 giữ X-lock trên A, chờ B. T2 giữ X-lock trên B, chờ A.
→ DB phát hiện deadlock → abort 1 transaction → retry.

**Predicate Locks:** Lock không phải một row cụ thể mà là một điều kiện query:
```sql
-- Predicate lock: lock TẤT CẢ rooms với start_time between X and Y
SELECT * FROM bookings
WHERE room_id = 123
  AND end_time > '2024-01-01'
  AND start_time < '2024-01-02'
FOR SHARE;
-- → Ngăn transaction khác INSERT booking trong khoảng thời gian này
```

**SSI — Serializable Snapshot Isolation (PostgreSQL 9.1+):**

Cải tiến so với 2PL: không block reads, chỉ abort khi có conflict thực sự.

```
1. Transaction bắt đầu → lấy snapshot (như Snapshot Isolation)
2. Đọc và ghi tự do (không acquire locks)
3. Khi commit: DB kiểm tra xem có conflict không
4. Nếu có conflict → abort transaction
5. Application retry

→ Optimistic concurrency: giả sử không conflict → nếu sai thì retry
→ Tốt khi ít conflict thực sự, throughput cao hơn 2PL
```

**2PL vs SSI:**
| | 2PL | SSI |
|--|-----|-----|
| **Approach** | Pessimistic (lock trước) | Optimistic (detect sau) |
| **Read blocks write** | Có | Không |
| **Write blocks read** | Có | Không |
| **Conflict rate cao** | Tốt hơn SSI | Nhiều aborts |
| **Conflict rate thấp** | Nhiều lock contention | ✅ Tốt hơn |
| **PostgreSQL** | Trước 9.1 | 9.1+ |

---

[← Partitioning](./06-partitioning.md) | [Tiếp theo: Distributed Problems →](./08-distributed-problems.md)
