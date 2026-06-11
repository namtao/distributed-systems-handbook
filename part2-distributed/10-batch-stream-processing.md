[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 10. Batch & Stream Processing — Xử lý dữ liệu lớn

> **TL;DR:** Batch processing (MapReduce, Spark) xử lý lượng lớn dữ liệu lịch sử theo schedule, đổi latency cao lấy throughput cao. Stream processing (Kafka, Flink) xử lý events liên tục với latency thấp (milliseconds đến seconds). CDC (Change Data Capture) là bridge thực dụng nhất giữa database truyền thống và stream ecosystem. Lambda architecture kết hợp cả hai nhưng phức tạp — Kappa architecture (chỉ stream + replay) thường đủ tốt hơn cho team nhỏ.

> *DDIA Chương 10–11 — Bridge giữa Phần II (lý thuyết) và Phần IV (kiến trúc thực tế).*

### Batch Processing — MapReduce

**Ý tưởng:** Xử lý **lượng lớn dữ liệu** lịch sử (không phải real-time). Input = files/dataset lớn, output = kết quả tính toán.

**MapReduce (Hadoop):**
```
Ví dụ: Đếm số lần xuất hiện của mỗi từ trong 1TB văn bản

Map phase:
  Worker 1: "hello world" → [("hello", 1), ("world", 1)]
  Worker 2: "hello kafka" → [("hello", 1), ("kafka", 1)]
  → Mỗi worker chạy độc lập, output key-value pairs

Shuffle/Sort:
  Group by key: "hello" → [1, 1], "world" → [1], "kafka" → [1]

Reduce phase:
  "hello" → sum([1, 1]) = 2
  "world" → sum([1]) = 1
  "kafka" → sum([1]) = 1
```

**Ưu điểm MapReduce:** Fault tolerant — nếu 1 worker fail → chỉ re-run Map/Reduce của worker đó (intermediate data được lưu vào disk).

**Nhược điểm:** Mỗi step ghi ra disk → pipeline nhiều steps = nhiều disk I/O → chậm. Spark giải quyết bằng cách giữ intermediate data trong RAM.

**Apache Spark — MapReduce thế hệ mới:**
```python
# Đếm từ với Spark
sc.textFile("s3://my-bucket/logs/*.txt") \
  .flatMap(lambda line: line.split()) \
  .map(lambda word: (word, 1)) \
  .reduceByKey(lambda a, b: a + b) \
  .saveAsTextFile("s3://my-bucket/output/")
# → Có thể giữ intermediate data trong RAM → thường nhanh hơn Hadoop MapReduce cho pipeline nhiều bước
```

Con số nhanh hơn phụ thuộc workload. Spark thường thắng rõ khi pipeline có nhiều bước lặp lại và intermediate data fit trong memory; nếu job bị giới hạn bởi network shuffle hoặc đọc/ghi S3/HDFS, lợi ích có thể nhỏ hơn.

**Joins trong Batch Processing:**
```
Bài toán: Kết hợp log click của users với profile data

Naive approach: Với mỗi click → query database lấy user profile
→ 1 tỉ clicks × 1 DB query = database sập

Đúng đắn — Sort-Merge Join:
1. Map phase: cả hai datasets → emit (user_id, data) pairs
2. Shuffle: group by user_id → tất cả data của user X về cùng reducer
3. Reduce: reducer có cả clicks lẫn profile → join tại reducer
→ Không cần query DB, toàn bộ trong batch job
```

### Stream Processing — Real-time

**Khác biệt với Batch:**

| | Batch Processing | Stream Processing |
|--|-----------------|-------------------|
| **Input** | Bounded dataset (file, DB snapshot) | Unbounded events liên tục |
| **Latency** | Hours → Minutes | Milliseconds → Seconds |
| **Trigger** | Scheduled (hàng ngày, hàng giờ) | Event-driven (mỗi message) |
| **Ví dụ** | Báo cáo doanh thu ngày | Alert khi thẻ bị fraud |

**Apache Kafka — Xương sống của stream processing:**
```
Producer → [Kafka Topic: "orders"] → Consumer Group A (analytics)
                                   → Consumer Group B (fraud detection)
                                   → Consumer Group C (inventory update)

Topic được chia thành Partitions:
  Partition 0: orders [msg1, msg5, msg9, ...]
  Partition 1: orders [msg2, msg6, msg10, ...]
  Partition 2: orders [msg3, msg7, msg11, ...]
```

**Kafka đặc biệt vì:**
- **Log-based broker:** Messages được lưu trên disk, không xóa sau khi consumed
- **Consumer tự track offset:** Mỗi consumer nhớ đọc đến đâu; nếu commit offset đúng và message còn trong retention, restart có thể đọc tiếp/replay
- **Replay:** Consumer có thể quay lại đọc lại messages cũ (audit, debug, re-processing)

**Windowing trong Stream Processing:**
```
Bài toán: Đếm số orders mỗi 5 phút

Tumbling window (không overlap):
  [00:00-00:05): 150 orders
  [00:05-00:10): 230 orders
  [00:10-00:15): 180 orders

Sliding window (có overlap):
  [00:00-00:05): 150 orders
  [00:01-00:06): 163 orders  ← sliding 1 phút
  [00:02-00:07): 190 orders

Session window (dựa vào activity):
  User session: events trong 30 phút không có gap
```

**Exactly-once vs At-least-once:**
```
At-least-once: Message được process ít nhất 1 lần
  → Nếu consumer crash sau process nhưng trước commit offset
  → Message được process lại khi consumer restart
  → OK nếu operation idempotent (ví dụ: SET value = X)

Exactly-once: Trong phạm vi stream processor, kết quả state/output được commit đúng một lần về mặt logic
  → Cần transactional mechanisms (Kafka Streams + transactional producers)
  → Khó implement, overhead cao hơn
  → External side effects vẫn cần idempotency/deduplication riêng
```

Điểm dễ nhầm: "exactly-once" của Kafka/Flink không có nghĩa là gọi API thanh toán bên ngoài đúng một lần trong mọi tình huống. Nếu consumer đã charge thẻ rồi crash trước khi commit transaction, retry vẫn có thể gọi lại API. Với external systems, vẫn cần idempotency key, transaction outbox, hoặc reconciliation.

**CDC — Change Data Capture:**
```
Database thay đổi → CDC đọc WAL/binlog → publish vào Kafka
                                         ↓
                               Consumer cập nhật search index (Elasticsearch)
                               Consumer cập nhật cache (Redis)
                               Consumer gửi analytics event

Ưu điểm: Database vẫn là single source of truth
         Tất cả downstream systems tự động sync
Công cụ: Debezium (PostgreSQL, MySQL → Kafka)
```

### Lambda vs Kappa Architecture

**Lambda Architecture (Batch + Speed layer):**
```
Raw data → [Batch layer (Spark)] → Batch views (accurate, slow)
         → [Speed layer (Kafka Streams)] → Real-time views (fast, approximate)
                                         ↓
                              Merge: ưu tiên batch view khi có sẵn
```
→ Phức tạp vì phải maintain 2 codebases.

**Kappa Architecture (Chỉ Stream):**
```
Raw data → [Stream layer (Kafka + Flink)] → Views
         → [Kafka long retention] → replay để re-compute "batch" views
```
→ Đơn giản hơn, nhưng stream re-processing vẫn phức tạp.

### Batch vs Stream: Chọn gì?

| Yêu cầu | Chọn |
|---------|------|
| Latency > 1 phút chấp nhận được | Batch (Spark) |
| Latency cần < 1 giây | Stream (Kafka Streams/Flink) |
| Cần cả hai, team nhỏ | Kappa (Stream chỉ, replay cho batch) |
| Có sẵn Hadoop ecosystem | Lambda (phức tạp nhưng proven) |

→ Xem thêm tại [Phần IV — Mục 25: Data Architecture](../part4-advanced-architecture/25-data-architecture.md).

---

[← Consistency & Consensus](./09-consistency-consensus.md) | [← Trang chủ](../README.md)
