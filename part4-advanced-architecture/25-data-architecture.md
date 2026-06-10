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

**Ưu điểm:** 1 codebase, đơn giản hơn. Phù hợp khi Kafka đủ mạnh.

### Data Warehouse vs Data Lake vs Lakehouse

| | Data Warehouse | Data Lake | Data Lakehouse |
|-|---------------|-----------|----------------|
| Data | Structured, processed | Raw, any format | Raw + structured |
| Schema | Schema-on-write | Schema-on-read | Schema-on-read + indexes |
| Users | BI analysts | Data scientists | Cả hai |
| Ví dụ | Redshift, BigQuery | S3, HDFS | Delta Lake, Iceberg |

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

**Apache Spark:** Intermediate data trong **memory** thay vì disk → 10-100x nhanh hơn MapReduce.

---

[← 24. Deployment & Infrastructure](./24-deployment-infrastructure.md) | [26. Domain-Driven Design →](./26-ddd.md)
