[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 25. Data Architecture

> **TL;DR:** Lambda Architecture kết hợp batch và stream nhưng phải maintain 2 codebase dễ lệch nhau; Kappa Architecture đơn giản hóa bằng cách chỉ dùng stream (replay từ Kafka). Data Warehouse phù hợp cho BI với structured data; Data Lake lưu raw data cho data scientists; Lakehouse kết hợp cả hai. Batch processing (Spark) xử lý data lớn theo giờ/ngày; Stream processing (Flink/Kafka Streams) xử lý real-time trong milliseconds — chọn dựa trên latency requirement của bài toán.

### Lambda Architecture

Xử lý dữ liệu lớn với cả batch và stream song song:
```
Data → [Batch Layer]   → Batch views (accurate, slow)    ─┐
     → [Speed Layer]   → Real-time views (fast, approx)  ─┤→ Merge → Client
                       [Serving Layer] phục vụ queries
```

**Vấn đề:** Phải maintain 2 codebase (batch + stream) cho cùng business logic → thường sai nhau.

### Kappa Architecture

Chỉ dùng stream processing cho cả real-time và batch (replay từ Kafka).
```
All Data → [Kafka] → [Stream Processor (Flink)] → [Serving DB]
              ↑ replay từ đầu khi cần "batch" reprocessing
```

**Ưu điểm:** 1 codebase, ít nguy cơ batch logic và stream logic lệch nhau. Phù hợp khi event log giữ được dữ liệu đủ lâu và stream processor có thể replay với tốc độ chấp nhận được.

**Cẩn thận:** Kappa không miễn phí. Replay nhiều tháng dữ liệu có thể tốn thời gian/chi phí lớn; schema evolution và external side effects vẫn phải xử lý cẩn thận.

### Data Warehouse vs Data Lake vs Lakehouse

| | Data Warehouse | Data Lake | Data Lakehouse |
|-|---------------|-----------|----------------|
| Data | Structured, processed | Raw, any format | Raw + structured |
| Schema | Schema-on-write | Schema-on-read | Schema-on-read + indexes |
| Users | BI analysts | Data scientists | Cả hai |
| Ví dụ | Redshift, BigQuery | S3, HDFS | Delta Lake, Iceberg |

### Data lifecycle: raw → cleaned → served

Một data platform thường không chỉ có một bảng cuối cùng. Dữ liệu đi qua nhiều tầng:

```
Raw/Bronze:
  Dữ liệu gốc từ app logs, CDC, event stream
  Ít transform, giữ để audit/reprocess

Cleaned/Silver:
  Parse schema, loại record lỗi, chuẩn hóa timezone/currency/user_id

Served/Gold:
  Bảng aggregate phục vụ BI, dashboard, ML features
```

Giữ raw data giúp rebuild khi logic sai, nhưng raw data cũng cần retention, access control và masking PII.

### Batch vs Stream Processing

| | Batch (MapReduce, Spark) | Stream (Kafka Streams, Flink) |
|-|-------------------------|------------------------------|
| Data | Bounded (có điểm đầu cuối) | Unbounded (liên tục) |
| Latency | Phút đến giờ | Milliseconds đến giây |
| Dùng khi | Báo cáo, ETL, ML training | Alerts, dashboards realtime, fraud detection |

**MapReduce** (nền tảng):
```
Input → [Map: emit (key,value)] → [Shuffle: group by key] → [Reduce: aggregate] → Output
```
*Fault tolerant:* Mỗi step đọc/ghi HDFS → stateless → safe to retry.

**Apache Spark:** Có thể giữ intermediate data trong **memory** thay vì ghi từng bước ra disk như MapReduce, nên thường nhanh hơn cho pipeline lặp lại hoặc nhiều stage. Mức nhanh hơn phụ thuộc dữ liệu, shuffle, memory và storage backend.

### Chọn kiến trúc nào?

| Tình huống | Gợi ý |
|-----------|-------|
| Báo cáo ngày, latency tính bằng giờ | Batch + Warehouse |
| Dashboard gần realtime, latency vài giây | Stream processing |
| Cần replay event để sửa logic tính toán | Kafka/Flink hoặc Kappa-style |
| Team nhỏ, dữ liệu chưa quá lớn | Bắt đầu với warehouse + batch đơn giản |
| Data science cần raw files linh hoạt | Data Lake/Lakehouse |

Rule thực dụng: bắt đầu từ latency requirement và team capacity. Lambda/Kappa nghe hay, nhưng nếu business chỉ cần báo cáo ngày thì batch pipeline đơn giản thường dễ vận hành hơn.

---

[← 24. Deployment & Infrastructure](./24-deployment-infrastructure.md) | [26. Domain-Driven Design →](./26-ddd.md)
