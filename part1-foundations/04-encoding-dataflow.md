[← Trang chủ](../README.md) | **Phần I — Nền tảng**

## 4. Dữ liệu được mã hóa và truyền đi thế nào?

> **TL;DR:** Mục này giải thích tại sao encoding format quan trọng trong distributed systems — khi deploy rolling update, các phiên bản cũ và mới của service phải đọc hiểu data của nhau (backward/forward compatibility). JSON dễ dùng nhưng verbose, Protobuf compact và schema-driven phù hợp cho internal services, còn Avro là lựa chọn tối ưu cho Kafka và Hadoop. Ngoài ra, mục này phân tích ba con đường dữ liệu di chuyển trong hệ thống: qua database, qua REST/gRPC, và qua message queue.

### Tại sao encoding quan trọng trong distributed systems?

**Rolling deployment**: servers update từ từ (không phải tất cả cùng lúc) → version cũ và mới tồn tại song song → phải đọc hiểu data của nhau.

**2 loại compatibility:**
- **Backward:** Code mới đọc được data do code cũ ghi
- **Forward:** Code cũ đọc được data do code mới ghi

Trong hệ thống phân tán, compatibility quan trọng vì bạn hiếm khi nâng cấp tất cả mọi nơi cùng một lúc. Có thể cùng lúc tồn tại app v1, app v2, consumer cũ trong queue, mobile app chưa update, và dữ liệu cũ nằm trong database nhiều năm.

### Các format phổ biến

**JSON:** Human-readable, phổ biến nhưng verbose và có gotchas (số lớn bị mất precision).

**Protocol Buffers (Protobuf — Google):**
```protobuf
message Person {
  string user_name                = 1;  ← field numbers, không phải names
  optional int64  favorite_number = 2;
  repeated string interests       = 3;
}
```
- Binary → 3-10x nhỏ hơn JSON
- Field numbers là identity thật của field; đổi tên field thường không phá binary compatibility, nhưng đổi number/type có thể phá
- Dùng cho: internal microservices, gRPC

**Apache Avro:** Binary compact, không có field numbers trong từng record — schema phải được biết khi decode.
- Dùng cho: Kafka, Hadoop (nhiều records cùng schema)

| Format | Readable | Size | Schema | Dùng khi |
|--------|---------|------|--------|---------|
| JSON | ✅ | Lớn | Không bắt buộc | Public API, config |
| Protobuf | ❌ | Nhỏ | Bắt buộc | Internal services, gRPC |
| Avro | ❌ | Nhỏ | Bắt buộc | Kafka, analytics |

**Rule quan trọng với schema evolution:**
- Chỉ thêm field mới nếu reader cũ có thể bỏ qua hoặc reader mới có default khi đọc dữ liệu cũ
- Không tái sử dụng field number trong Protobuf, kể cả field cũ đã xóa
- Không đổi meaning của field cũ; nếu meaning đổi, tạo field mới
- Với enum, cần xử lý unknown value vì producer mới có thể gửi value mà consumer cũ chưa biết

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
→ Không xóa field đột ngột khi còn code cũ hoặc data cũ cần đọc
→ Nên thêm field với DEFAULT value trước
```

**2. Dataflow qua Services (REST/gRPC):**
```
Service A (client) → HTTP/gRPC → Service B (server)
                  ← response ←

Rolling deploy: Service A v1 gọi Service B v2 → backward compat
                Service A v2 gọi Service B v1 → forward compat

Microservices thực tế: không phải tất cả services update cùng lúc
→ Phải maintain API compatibility trong khoảng thời gian đủ dài để các client/consumer cũ được nâng cấp an toàn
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
