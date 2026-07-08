[← Trang chủ](../README.md) | **Phần II — Distributed**

---

## 10. Batch & Stream Processing — Xử lý dữ liệu lớn

> **TL;DR:** Batch processing xử lý dữ liệu hữu hạn, thường là dữ liệu lịch sử, tối ưu throughput hơn latency. Stream processing xử lý event liên tục, tối ưu latency và phản ứng gần realtime. Kafka là log/event backbone phổ biến; Flink/Kafka Streams/Spark Structured Streaming là các engine xử lý stream. "Exactly once" thường chỉ đúng trong phạm vi engine và sink hỗ trợ transaction; external side effect vẫn cần idempotency. Lambda architecture kết hợp batch + stream nhưng phức tạp; Kappa dùng stream + replay để đơn giản hóa khi phù hợp.

Batch và stream không phải hai công nghệ đối lập tuyệt đối. Chúng là hai cách nhìn dữ liệu:

- **Batch:** dữ liệu đã có ranh giới, ví dụ file log ngày hôm qua.
- **Stream:** dữ liệu liên tục đến, không biết khi nào kết thúc.

### So sánh nhanh

| | Batch | Stream |
|-|-------|--------|
| **Input** | Bounded dataset | Unbounded events |
| **Latency** | Phút, giờ, ngày | Milli-giây đến giây/phút tùy hệ |
| **Tối ưu cho** | Throughput, scan lớn, recompute | Phản ứng nhanh, incremental update |
| **Ví dụ** | Báo cáo doanh thu ngày | Fraud alert, realtime dashboard |
| **Tools** | MapReduce, Spark batch | Kafka Streams, Flink, Spark Structured Streaming |

### 1. Batch Processing

Batch job đọc một tập dữ liệu lớn, xử lý, rồi ghi kết quả.

```
Input files / DB snapshot
  -> batch job
  -> output table / files / report
```

Ví dụ word count kiểu MapReduce:

```
Input:
  "hello world"
  "hello kafka"

Map:
  hello -> 1
  world -> 1
  hello -> 1
  kafka -> 1

Shuffle:
  hello -> [1, 1]
  world -> [1]
  kafka -> [1]

Reduce:
  hello -> 2
  world -> 1
  kafka -> 1
```

MapReduce quan trọng vì nó cho thấy pattern nền tảng:

- Chia input thành nhiều phần.
- Worker xử lý độc lập.
- Shuffle dữ liệu theo key.
- Reduce/aggregate theo key.
- Nếu worker fail, chạy lại task đó.

### Spark và batch hiện đại

Hadoop MapReduce ghi intermediate result ra disk giữa nhiều step, nên pipeline nhiều bước có thể chậm. Spark cải thiện bằng cách tối ưu execution plan và có thể giữ intermediate data trong memory khi phù hợp.

```python
sc.textFile("s3://bucket/logs/*.txt") \
  .flatMap(lambda line: line.split()) \
  .map(lambda word: (word, 1)) \
  .reduceByKey(lambda a, b: a + b) \
  .saveAsTextFile("s3://bucket/output/")
```

Không nên nói Spark luôn nhanh hơn một con số cố định. Nó thường tốt hơn cho pipeline nhiều bước hoặc iterative workloads, nhưng performance thật phụ thuộc vào shuffle, memory, data format, partitioning và storage backend.

### Join trong batch

Sai lầm phổ biến: mỗi record trong batch lại gọi database online.

```
1 tỉ click events
Mỗi click gọi DB lấy user profile
-> DB production bị đập bởi batch job
```

Cách đúng hơn: đưa cả hai dataset vào batch system rồi join ở đó.

```
clicks:   (user_id, click_data)
profiles: (user_id, profile_data)

Shuffle theo user_id
Reducer/worker nhận cả clicks và profile của cùng user
Join tại batch layer
```

### 2. Stream Processing

Stream processing xử lý event khi chúng đến.

```
Producer -> topic/log -> stream processor -> sink
```

Ví dụ:

- Order created -> update realtime revenue dashboard.
- Payment event -> fraud scoring.
- DB change event -> update search index.
- Sensor event -> alert nếu vượt ngưỡng.

### Kafka như distributed log

Kafka topic được chia thành partitions. Mỗi partition là một append-only log có thứ tự.

```
Topic orders
  partition 0: msg1, msg4, msg7
  partition 1: msg2, msg5, msg8
  partition 2: msg3, msg6, msg9
```

Tính chất quan trọng:

- Thứ tự chỉ được đảm bảo trong một partition, không phải toàn topic.
- Consumer group chia partitions giữa các consumer.
- Consumer lưu offset để biết đã đọc tới đâu.
- Nếu message còn trong retention, có thể replay từ offset cũ.

Chọn partition key rất quan trọng. Nếu cần xử lý mọi event của một order theo thứ tự, dùng `order_id` làm key để các event của order đó vào cùng partition.

### Windowing

Stream là unbounded, nên aggregate cần window.

```
Đếm orders theo thời gian
```

| Window | Nghĩa | Ví dụ |
|--------|------|-------|
| **Tumbling** | Cửa sổ không overlap | 00:00-00:05, 00:05-00:10 |
| **Sliding** | Cửa sổ overlap | mỗi 1 phút tính 5 phút gần nhất |
| **Session** | Cửa sổ theo activity gap | user ngừng 30 phút thì kết thúc session |

Stream processor còn phải xử lý:

- Event-time vs processing-time.
- Late events.
- Watermark.
- Reprocessing.
- State size.

### Delivery Semantics

| Semantics | Nghĩa thực tế |
|-----------|---------------|
| **At-most-once** | Có thể mất message, nhưng không xử lý lặp |
| **At-least-once** | Không mất nếu retry đúng, nhưng có thể xử lý lặp |
| **Exactly-once** | Kết quả state/output đúng một lần trong phạm vi hệ hỗ trợ |

Điểm dễ nhầm: "exactly-once" không có nghĩa mọi side effect bên ngoài chỉ xảy ra đúng một lần trong mọi tình huống.

Ví dụ:

```
Consumer charge thẻ qua payment API
Consumer crash trước khi commit offset
Restart -> đọc lại message -> có thể gọi payment API lần nữa
```

Cách xử lý:

- Idempotency key khi gọi external API.
- Deduplication theo event id.
- Transactional outbox.
- Reconciliation job.

### CDC — Change Data Capture

CDC đọc thay đổi từ database log như WAL/binlog rồi publish ra stream.

```
PostgreSQL/MySQL
  -> WAL/binlog
  -> CDC connector
  -> Kafka topic
  -> search index / cache / analytics / downstream service
```

CDC hữu ích vì database chính vẫn là source of truth, còn downstream system nhận thay đổi gần realtime.

Đánh đổi:

- Schema evolution phải quản lý chặt.
- Consumer phải chịu được duplicate/out-of-order tùy hệ.
- Lag CDC cần monitor.
- Backfill và snapshot ban đầu phải có quy trình.

### Lambda Architecture

Lambda architecture có hai đường xử lý:

```
Raw data
  -> Batch layer -> accurate batch view
  -> Speed layer -> low-latency realtime view
  -> Serving layer merge hai view
```

**Ưu điểm:** batch layer có thể recompute chính xác từ raw data, speed layer cho kết quả nhanh.

**Nhược điểm:** thường phải duy trì hai pipeline/logic gần giống nhau, dễ lệch kết quả.

### Kappa Architecture

Kappa architecture cố gắng chỉ dùng stream pipeline. Khi cần recompute, replay log từ đầu hoặc từ một mốc.

```
Event log dài hạn
  -> stream processor
  -> serving views

Recompute:
  reset offset -> replay -> build lại view
```

**Ưu điểm:** một pipeline logic.

**Nhược điểm:** cần event log đủ lâu, replay đủ nhanh, schema evolution tốt và processor deterministic.

Kappa không phải lúc nào cũng thay thế Lambda. Nếu historical batch data rất lớn, late correction phức tạp, hoặc analytics ad-hoc nhiều, batch/warehouse vẫn cần thiết.

### Batch vs Stream: chọn gì?

| Yêu cầu | Nghiêng về |
|---------|------------|
| Báo cáo theo ngày/giờ, latency không gấp | Batch |
| Alert/fraud/realtime dashboard | Stream |
| Cần recompute toàn bộ lịch sử thường xuyên | Batch hoặc stream có replay mạnh |
| Có cả báo cáo chính xác và realtime estimate | Lambda hoặc hybrid |
| Team nhỏ, event log tốt, logic stream ổn định | Kappa có thể đủ |
| Analytics ad-hoc nhiều chiều | Warehouse/lakehouse + batch/ELT |

### Checklist

- [ ] Input bounded hay unbounded?
- [ ] Latency yêu cầu là giây, phút hay giờ?
- [ ] Có cần replay/recompute không?
- [ ] Event ordering cần theo key nào?
- [ ] Có late events không?
- [ ] Sink có hỗ trợ idempotency/transaction không?
- [ ] Schema evolution của event được quản lý thế nào?
- [ ] CDC lag và consumer lag được monitor không?

### Kết luận

Batch tối ưu cho dữ liệu lớn đã có sẵn và recompute đáng tin. Stream tối ưu cho phản ứng nhanh và state incremental. Kiến trúc tốt thường dùng cả hai ở mức phù hợp, nhưng tránh duy trì hai logic nghiệp vụ khác nhau nếu không thật sự cần.

→ Xem thêm tại [Phần IV — Mục 25: Data Architecture](../part4-advanced-architecture/25-data-architecture.md).

---

[← 9. Consistency & Consensus](./09-consistency-consensus.md) | [11. Metrics & Architecture →](../part3-system-design/11-metrics-architecture.md)
