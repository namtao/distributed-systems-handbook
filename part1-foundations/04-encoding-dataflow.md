[← Trang chủ](../README.md) | **Phần I — Nền tảng**

## 4. Dữ liệu được mã hóa và truyền đi thế nào?

> **TL;DR:** Mục này giải thích tại sao encoding format quan trọng trong distributed systems — khi deploy rolling update, các phiên bản cũ và mới của service phải đọc hiểu data của nhau (backward/forward compatibility). JSON dễ dùng nhưng verbose, Protobuf compact và schema-driven phù hợp cho internal services, còn Avro là lựa chọn tối ưu cho Kafka và Hadoop. Ngoài ra, mục này phân tích ba con đường dữ liệu di chuyển trong hệ thống: qua database, qua REST/gRPC, và qua message queue.

### Tại sao encoding quan trọng trong distributed systems?

**Rolling deployment**: servers update từ từ (không phải tất cả cùng lúc) → version cũ và mới tồn tại song song → phải đọc hiểu data của nhau.

**2 loại compatibility:**
- **Backward:** Code mới đọc được data do code cũ ghi
- **Forward:** Code cũ đọc được data do code mới ghi

### Các format phổ biến

**JSON:** Human-readable, phổ biến nhưng verbose và có gotchas (số lớn bị mất precision).

**Protocol Buffers (Protobuf — Google):**
```protobuf
message Person {
  required string user_name       = 1;  ← field numbers, không phải names
  optional int64  favorite_number = 2;
  repeated string interests       = 3;
}
```
- Binary → 3-10x nhỏ hơn JSON
- Field numbers: thêm field mới = thêm number mới → backward/forward compatible
- Dùng cho: internal microservices, gRPC

**Apache Avro:** Compact nhất, không có field numbers trong binary — schema phải được biết khi decode.
- Dùng cho: Kafka, Hadoop (nhiều records cùng schema)

| Format | Readable | Size | Schema | Dùng khi |
|--------|---------|------|--------|---------|
| JSON | ✅ | Lớn | Không bắt buộc | Public API, config |
| Protobuf | ❌ | Nhỏ | Bắt buộc | Internal services, gRPC |
| Avro | ❌ | Nhỏ nhất | Bắt buộc | Kafka, analytics |

### Avro Schema Evolution — Writer vs Reader

**Vấn đề độc đáo của Avro:** Data không có field IDs → phải biết schema khi decode.

Giải pháp: **Writer schema** (schema khi ghi) và **Reader schema** (schema khi đọc) có thể khác nhau.

```
Writer schema (version 1):
  {name: string, age: int}

Reader schema (version 2):
  {name: string, age: int, email: string with default="unknown"}

Avro resolve bằng cách: merge hai schemas
→ Field "email" không có trong writer → dùng default value "unknown"
→ Field trong writer không có trong reader → bỏ qua
```

**Dùng trong Hadoop/Kafka:** File chứa hàng triệu records cùng schema → schema ghi 1 lần ở header → records binary compact → tiết kiệm space đáng kể.

### Dataflow — Data đi từ đâu đến đâu?

**1. Dataflow qua Databases:**
```
Kịch bản rolling deployment (deploy dần dần):
  v1 server: READ data cũ → OK
  v1 server: WRITE data mới (với new fields) → OK
  v2 server: READ data cũ (không có new fields) → phải handle gracefully!

→ Cả backward và forward compatibility đều quan trọng
→ Không bao giờ được xóa field đột ngột
→ Nên thêm field với DEFAULT value trước
```

**2. Dataflow qua Services (REST/gRPC):**
```
Service A (client) → HTTP/gRPC → Service B (server)
                  ← response ←

Rolling deploy: Service A v1 gọi Service B v2 → backward compat
                Service A v2 gọi Service B v1 → forward compat

Microservices thực tế: không phải tất cả services update cùng lúc
→ Phải maintain API compatibility ít nhất 1-2 versions trước
```

**3. Dataflow qua Message Queues (Kafka, RabbitMQ):**
```
Producer (v1) → [Queue] → Consumer (v2) → OK (backward compat)
Producer (v2) → [Queue] → Consumer (v1) → ? (forward compat cần thiết!)

Vì queue có thể buffer messages hàng ngày → consumer phải đọc messages
từ nhiều version khác nhau
→ Message schema cần cực kỳ stable, thêm field cẩn thận
```

### Chọn Format nào?

| Tình huống | Format |
|-----------|--------|
| Public REST API | JSON |
| Internal microservices | Protobuf |
| Kafka/Hadoop | Avro |
| Config files | JSON/YAML |

---

[← Database lưu dữ liệu thế nào bên trong?](./03-storage-engines.md) | [Trang chủ →](../README.md)
