[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 25. Data Architecture

> **TL;DR:** Data architecture quyết định dữ liệu đi từ source system tới analytics, search, ML và dashboard như thế nào. Batch phù hợp report/recompute theo lịch; stream phù hợp phản ứng gần realtime. Data warehouse tối ưu BI có schema rõ; data lake lưu raw data linh hoạt; lakehouse cố kết hợp lake với transaction/table format. Lambda dùng batch + speed layer nhưng phức tạp; Kappa dùng stream + replay nếu event log và processor đủ tốt.

Data architecture không thay thế database giao dịch. Nó xử lý dữ liệu phục vụ:

- BI/reporting,
- dashboard,
- machine learning,
- search index,
- audit/replay,
- data sharing giữa hệ thống.

### 1. Source of truth và derived data

Phân biệt:

| Loại | Ví dụ | Nếu mất thì sao? |
|------|-------|------------------|
| **Source of truth** | orders DB, payments ledger | Mất là sự cố nghiêm trọng |
| **Derived data** | cache, search index, dashboard aggregate | Có thể rebuild nếu source còn |

Search index, cache, warehouse table thường là derived data. Thiết kế tốt phải trả lời: rebuild từ đâu, mất bao lâu, có chấp nhận stale không?

### 2. Batch vs Stream

| | Batch | Stream |
|-|-------|--------|
| Input | Dữ liệu hữu hạn | Event liên tục |
| Latency | Phút/giờ/ngày | Giây/phút tùy yêu cầu |
| Hợp khi | Report, ETL, backfill, ML training | Alert, fraud, realtime dashboard, CDC |
| Điểm mạnh | Recompute dễ hơn | Phản ứng nhanh |
| Điểm đau | Không realtime | Late event, ordering, state, replay |

Không phải mọi dashboard cần stream. Nếu business chỉ cần số liệu mỗi giờ/ngày, batch đơn giản thường dễ vận hành hơn.

### 3. Lambda Architecture

Lambda dùng hai pipeline:

```
Raw data
  -> Batch layer -> accurate historical view
  -> Speed layer -> low-latency view
  -> Serving layer merge kết quả
```

**Được:**

- Batch layer có thể recompute chính xác từ raw data.
- Speed layer cho kết quả nhanh.

**Mất:**

- Hai code path dễ lệch logic.
- Debug khó.
- Chi phí vận hành cao.

Lambda hợp khi vừa cần realtime view vừa cần batch recompute mạnh, và team đủ năng lực giữ hai pipeline nhất quán.

### 4. Kappa Architecture

Kappa cố gắng dùng một stream pipeline.

```
Event log dài hạn
  -> stream processor
  -> serving tables/views

Recompute:
  reset offset -> replay event log -> rebuild view
```

**Được:**

- Một code path.
- Rebuild bằng replay.

**Mất:**

- Event log phải giữ đủ lâu hoặc archive được.
- Replay lịch sử lớn có thể tốn thời gian/chi phí.
- Event schema evolution phải tốt.
- External side effect khi replay phải được cô lập.

Kappa không miễn phí. Nếu data lịch sử nằm trong files/warehouse và query ad-hoc nhiều, batch/lakehouse vẫn cần.

### 5. Warehouse, Lake, Lakehouse

| | Data Warehouse | Data Lake | Lakehouse |
|-|----------------|-----------|-----------|
| Dữ liệu | Structured/curated | Raw/semi-structured/unstructured | Raw + table format có transaction/metadata |
| Người dùng | BI analyst | Data scientist/engineer | Cả BI và DS/ML |
| Schema | Thường schema-on-write | Schema-on-read | Kết hợp |
| Ví dụ | BigQuery, Snowflake, Redshift | S3/GCS/HDFS | Delta Lake, Apache Iceberg, Apache Hudi |

Các sản phẩm thay đổi theo thời gian; điểm quan trọng là capability: storage, schema, metadata, governance, query performance, transaction, cost.

### 6. Bronze / Silver / Gold

Một data platform thường chia tầng:

```
Bronze / Raw:
  dữ liệu gốc từ app, CDC, logs, events

Silver / Cleaned:
  parse schema, dedupe, chuẩn hóa timezone/currency/id

Gold / Served:
  aggregate/table phục vụ BI/dashboard/ML feature
```

Raw data giúp rebuild khi logic sai, nhưng cần:

- retention,
- access control,
- PII masking/deletion,
- data quality checks,
- lineage.

### 7. CDC trong data architecture

CDC đưa thay đổi từ OLTP database sang pipeline.

```
PostgreSQL/MySQL
  -> WAL/binlog
  -> CDC connector
  -> Kafka/object storage/warehouse
```

Hợp khi:

- Cần đồng bộ near-real-time.
- Không muốn app dual-write.
- Muốn audit thay đổi dữ liệu.

Cẩn thận:

- Schema migration có thể phá consumer.
- Snapshot ban đầu và backfill phải có kế hoạch.
- Deletes/tombstones cần xử lý.
- Lag cần monitor.

### 8. Data quality

Data pipeline sai âm thầm rất nguy hiểm. Cần check:

- schema validation,
- null/duplicate/range checks,
- referential checks nếu cần,
- freshness check,
- volume anomaly,
- reconciliation với source of truth.

Ví dụ:

```
orders_daily.total_amount
  phải gần bằng sum(orders.amount) trong source
  sai lệch > threshold -> alert
```

### 9. Governance và privacy

Data architecture phải tính:

- Ai được đọc dữ liệu nào?
- PII nằm ở đâu?
- Retention bao lâu?
- Có quyền xóa/anonymize theo yêu cầu pháp lý không?
- Data lineage từ source tới dashboard ra sao?
- Dashboard nào là official metric?

Không có governance, mỗi team dễ tạo một "sự thật" khác nhau về cùng metric.

### Chọn kiến trúc

| Yêu cầu | Nghiêng về |
|---------|------------|
| Báo cáo ngày/giờ | Batch + warehouse |
| Dashboard near-real-time | Stream + serving store |
| Search index từ DB | CDC -> search |
| ML training cần raw data | Data lake/lakehouse |
| BI có schema rõ và concurrency cao | Warehouse |
| Recompute từ event log là yêu cầu chính | Kappa-style nếu log giữ đủ |
| Vừa realtime vừa recompute lịch sử phức tạp | Lambda/hybrid |

### Checklist

- [ ] Source of truth là gì?
- [ ] Derived data rebuild từ đâu?
- [ ] Latency yêu cầu: seconds, minutes, hours?
- [ ] Có cần replay/backfill không?
- [ ] Schema evolution xử lý thế nào?
- [ ] Data quality check ở tầng nào?
- [ ] PII/retention/access control ra sao?
- [ ] Dashboard metric có owner không?
- [ ] CDC/consumer lag có alert không?

### Kết luận

Data architecture tốt không chỉ đưa dữ liệu vào warehouse. Nó định nghĩa source of truth, derived data, latency, quality, lineage và governance. Bắt đầu đơn giản với batch/warehouse nếu đủ; thêm stream/lakehouse khi requirement thật sự cần.

---

[← 24. Deployment & Infrastructure](./24-deployment-infrastructure.md) | [26. Domain-Driven Design →](./26-ddd.md)
