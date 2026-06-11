[← Trang chủ](../README.md) | **Phần I — Nền tảng**

## 4. Dữ liệu được mã hóa và truyền đi thế nào?

> **TL;DR:** Encoding là cách biến object trong memory thành bytes để lưu xuống database, gửi qua network hoặc đẩy vào message queue. Trong distributed systems, format không chỉ cần nhỏ và nhanh; nó còn phải hỗ trợ schema evolution để service cũ và mới đọc hiểu dữ liệu của nhau trong rolling deployment. JSON dễ đọc và hợp public API. Protobuf compact, schema-driven và hợp gRPC/internal services. Avro hợp Kafka/Hadoop vì schema tách khỏi record và tối ưu cho lượng lớn dữ liệu cùng schema.

Ở các phần trước, ta đã nói dữ liệu được model thế nào và database lưu dữ liệu ra sao. Nhưng hệ thống phân tán còn có một vấn đề khác: **dữ liệu phải đi qua ranh giới process, service, database, queue và thời gian**.

Mỗi lần dữ liệu đi qua ranh giới đó, nó phải được encode/decode:

```
Object trong code
  -> encode thành bytes
  -> lưu DB / gửi network / ghi queue
  -> decode thành object ở nơi khác
```

Nếu chỉ có một version code, chuyện này đơn giản. Nhưng production hiếm khi như vậy.

### Vấn đề thật: nhiều version cùng tồn tại

Khi rolling deployment, bạn không update toàn bộ hệ thống cùng lúc.

```
10 app servers:
  3 server đã lên v2
  7 server vẫn chạy v1

Database:
  chứa dữ liệu từ nhiều tháng/năm trước

Queue:
  có thể còn message do producer cũ ghi

Mobile app:
  nhiều user chưa update
```

Vì vậy data format phải chịu được trạng thái hỗn hợp:

- Code mới đọc dữ liệu cũ.
- Code cũ đọc dữ liệu mới.
- Consumer mới đọc message cũ.
- Consumer cũ đọc message mới.
- Một field tồn tại ở service này nhưng chưa tồn tại ở service khác.

Đây là lý do schema evolution quan trọng.

### Backward vs Forward Compatibility

Hai khái niệm này dễ nhầm, nên cần tách rõ.

| Loại | Nghĩa | Ví dụ |
|------|------|-------|
| **Backward compatibility** | Code mới đọc được data cũ | Service v2 đọc row do service v1 ghi |
| **Forward compatibility** | Code cũ đọc được data mới | Service v1 đọc message do service v2 gửi |

Ví dụ thêm field `email` vào user:

Data cũ:

```json
{"id": 1, "name": "Nam"}
```

Data mới:

```json
{"id": 1, "name": "Nam", "email": "nam@example.com"}
```

Để backward compatible, code mới phải xử lý được user không có `email`.

Để forward compatible, code cũ phải bỏ qua field `email` nếu nó chưa hiểu field đó.

### So sánh format phổ biến

| Format | Human-readable | Size | Schema | Hợp khi |
|--------|----------------|------|--------|---------|
| **JSON** | Có | Lớn hơn | Không bắt buộc | Public API, debug, config đơn giản |
| **Protobuf** | Không | Nhỏ | Bắt buộc | gRPC, internal service-to-service |
| **Avro** | Không | Nhỏ | Bắt buộc | Kafka, Hadoop, data pipeline |
| **YAML** | Có | Lớn hơn | Không bắt buộc | Config cho người sửa thủ công |

Không có format tốt nhất. Câu hỏi đúng là:

- Ai đọc dữ liệu này: người hay máy?
- Dữ liệu đi qua public API, internal RPC hay queue?
- Có cần schema registry không?
- Có bao nhiêu version producer/consumer cùng tồn tại?
- Cần tối ưu readability, size hay compatibility?

### JSON

JSON phổ biến vì dễ đọc, dễ debug, hầu như ngôn ngữ nào cũng hỗ trợ.

```json
{
  "id": 1,
  "name": "Nam",
  "interests": ["databases", "distributed systems"]
}
```

**Hợp khi:**

- Public REST API.
- Log/event nhỏ cần dễ đọc.
- Config đơn giản.
- Client đa dạng: browser, mobile, third-party integration.

**Đánh đổi:**

- Verbose: field name lặp lại trong từng record.
- Không có schema mặc định; validation phải làm ngoài.
- Kiểu dữ liệu không đủ chặt cho một số case: binary, decimal, timestamp, số nguyên rất lớn.
- Field bị đổi tên hoặc đổi meaning dễ phá client nếu không có versioning rõ.

JSON dễ dùng, nhưng đừng hiểu nhầm là không có schema. Schema vẫn tồn tại, chỉ là thường nằm trong documentation, validation code hoặc kỳ vọng ngầm giữa client/server.

### Protocol Buffers

Protobuf là binary format có schema rõ ràng. Schema định nghĩa message và field number.

```protobuf
message Person {
  string user_name = 1;
  optional int64 favorite_number = 2;
  repeated string interests = 3;
}
```

Điểm quan trọng: **field number là identity thật của field**, không phải field name.

Nếu đổi `user_name` thành `display_name` nhưng giữ field number `1`, binary compatibility thường vẫn ổn. Nhưng nếu tái sử dụng field number `1` cho meaning khác, dữ liệu có thể bị hiểu sai rất nguy hiểm.

**Hợp khi:**

- Internal microservices.
- gRPC.
- Cần contract rõ giữa client/server.
- Muốn payload nhỏ hơn JSON và encode/decode nhanh hơn.

**Rule quan trọng:**

- Không đổi field number.
- Không tái sử dụng field number đã xóa; đánh dấu `reserved`.
- Thêm field mới theo cách optional hoặc có default hợp lý.
- Không đổi meaning của field cũ.
- Consumer phải xử lý unknown enum value.

Protobuf hợp khi bạn kiểm soát cả hai phía hoặc có quy trình quản lý schema nghiêm túc.

### Apache Avro

Avro cũng là binary format có schema, nhưng khác Protobuf ở một điểm lớn: record không cần chứa field number trong từng message. Schema thường được lưu/tra cứu riêng.

Avro đặc biệt hợp khi có rất nhiều record dùng chung một schema.

```
File / topic:
  schema: {name: string, age: int}
  records:
    ["Nam", 30]
    ["Hoa", 28]
    ["Linh", 25]
```

Vì không lặp field name hoặc field number trong từng record, Avro compact cho data pipeline.

**Hợp khi:**

- Kafka topic có schema registry.
- Hadoop/data lake file chứa nhiều record cùng schema.
- Data pipeline cần schema evolution rõ ràng.

**Đánh đổi:**

- Debug khó hơn JSON vì payload là binary.
- Decode cần biết schema writer đã dùng.
- Cần quản lý schema registry hoặc metadata cẩn thận.

### Avro Schema Evolution

Avro dùng hai schema khi đọc:

- **Writer schema:** schema được dùng khi ghi data.
- **Reader schema:** schema code hiện tại muốn đọc.

Ví dụ:

```
Writer schema v1:
  {name: string, age: int}

Reader schema v2:
  {name: string, age: int, email: string = "unknown"}
```

Khi đọc record cũ bằng schema mới:

```
name  -> có trong writer, đọc bình thường
age   -> có trong writer, đọc bình thường
email -> không có trong writer, dùng default "unknown"
```

Nếu writer có field mà reader không cần, reader bỏ qua field đó.

Đây là cơ chế giúp Avro hỗ trợ schema evolution tốt trong Kafka/Hadoop, nơi dữ liệu cũ có thể tồn tại rất lâu.

### Rule chung cho schema evolution

Các rule này áp dụng cho hầu hết format có schema, không riêng Protobuf hay Avro.

| Thay đổi | Thường an toàn? | Ghi chú |
|----------|-----------------|---------|
| Thêm optional field | Có | Reader cũ bỏ qua, reader mới có default khi đọc data cũ |
| Xóa field đang còn được đọc | Không | Chỉ xóa sau khi chắc chắn không còn consumer cần |
| Đổi tên field | Tùy format | JSON client có thể vỡ; Protobuf giữ field number thì ổn hơn |
| Đổi type field | Nguy hiểm | Có thể decode lỗi hoặc hiểu sai dữ liệu |
| Đổi meaning field | Rất nguy hiểm | Binary vẫn đọc được nhưng semantics sai |
| Thêm enum value | Cẩn thận | Consumer cũ phải xử lý unknown value |

Rule thực tế: **thêm trước, deploy reader trước, rồi mới deploy writer, cuối cùng mới dọn field cũ.**

Ví dụ đổi `name` thành `first_name` + `last_name`:

1. Deploy code đọc được cả `name` và `first_name/last_name`.
2. Deploy code bắt đầu ghi cả field cũ và field mới.
3. Backfill dữ liệu cũ nếu cần.
4. Chờ tất cả consumer cũ biến mất.
5. Ngừng ghi field cũ.
6. Sau một thời gian an toàn, xóa logic đọc field cũ.

### Dataflow 1: Qua Database

Database là nơi compatibility kéo dài lâu nhất, vì dữ liệu cũ có thể nằm đó nhiều năm.

```
App v1 -> write row without email
App v2 -> read old row -> phải handle email missing

App v2 -> write row with email
App v1 -> read new row -> phải ignore/không vỡ vì field mới
```

Với database, backward compatibility gần như luôn cần. Forward compatibility cũng quan trọng trong rolling deploy, vì app v1 và v2 có thể cùng đọc/ghi một bảng.

Nguyên tắc:

- Không đổi schema theo kiểu làm code cũ crash ngay.
- Thêm column nullable/default trước.
- Deploy code đọc được cả format cũ và mới.
- Backfill dần nếu bảng lớn.
- Chỉ enforce constraint chặt sau khi dữ liệu và code đã sẵn sàng.

### Dataflow 2: Qua Services

Service-to-service communication thường dùng REST/JSON hoặc gRPC/Protobuf.

```
Service A -> request -> Service B
Service A <- response <- Service B
```

Trong rolling deploy:

```
A v1 gọi B v2
A v2 gọi B v1
```

Điều này nghĩa là API phải giữ compatibility trong một khoảng thời gian, không chỉ tại một thời điểm.

Nguyên tắc:

- Thêm field response thường an toàn nếu client bỏ qua field lạ.
- Thêm required field vào request thường nguy hiểm vì client cũ không gửi.
- Đổi meaning của field nguy hiểm hơn đổi tên.
- Với public API, cần versioning hoặc deprecation policy rõ.
- Với internal API, schema contract và compatibility check trong CI rất hữu ích.

### Dataflow 3: Qua Message Queues

Queue và log như Kafka làm compatibility khó hơn vì producer và consumer tách rời theo thời gian.

```
Producer v1 -> topic -> Consumer v2
Producer v2 -> topic -> Consumer v1
```

Khác với request/response, message có thể nằm trong queue lâu, hoặc consumer có thể replay dữ liệu cũ từ đầu topic.

Vì vậy message schema cần ổn định hơn API thông thường.

Nguyên tắc:

- Consumer phải chịu được message cũ.
- Consumer cũ phải bỏ qua field mới nếu còn chạy.
- Không xóa field ngay khi producer mới không dùng nữa; replay có thể vẫn gặp message cũ.
- Dùng schema registry nếu có nhiều producer/consumer.
- Event nên mô tả sự kiện đã xảy ra, tránh phụ thuộc quá nhiều vào state hiện tại của service khác.

### Chọn format nào?

| Tình huống | Nghiêng về |
|------------|------------|
| Public REST API | JSON |
| Browser/mobile client | JSON |
| Internal RPC hiệu năng cao | Protobuf + gRPC |
| Kafka topic nhiều consumer | Avro hoặc Protobuf với schema registry |
| Hadoop/data lake file | Avro/Parquet/ORC tùy workload |
| Config người đọc/sửa thủ công | YAML hoặc JSON |
| Analytics columnar file | Parquet/ORC |

### Kết luận

Encoding format là một phần của contract hệ thống. Chọn format sai không chỉ làm payload lớn hơn; nó còn làm rolling deploy, replay queue, schema migration và backward compatibility khó hơn.

Rule of thumb:

- Public/debug cần dễ đọc: JSON.
- Internal RPC cần contract chặt và payload nhỏ: Protobuf.
- Data pipeline nhiều record cùng schema: Avro, Parquet hoặc ORC.
- Bất kỳ format nào cũng cần rule schema evolution rõ ràng.

---

[← 3. Storage Engines](./03-storage-engines.md) | [5. Replication →](../part2-distributed/05-replication.md)
