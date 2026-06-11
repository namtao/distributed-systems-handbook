[← Trang chủ](../README.md) | **Phần I — Nền tảng**

## 1. Ba mục tiêu của mọi hệ thống

> **TL;DR:** Mục này giải thích ba thuộc tính cốt lõi mà mọi hệ thống dữ liệu đều phải đạt được: Reliability (hoạt động đúng khi có sự cố), Scalability (đáp ứng khi tải tăng), và Maintainability (dễ vận hành và phát triển về lâu dài). Hiểu ba mục tiêu này giúp bạn đưa ra quyết định thiết kế có lý do rõ ràng thay vì đoán mò. Đây là nền tảng tư duy trước khi đi vào chi tiết kỹ thuật.

Mọi hệ thống dữ liệu — dù là website đơn giản hay hệ thống xử lý tỉ giao dịch — đều cần đạt 3 mục tiêu này.

### Reliability — Đáng tin cậy

**Là:** Hệ thống hoạt động đúng kể cả khi có sự cố.

Điểm quan trọng: reliability không có nghĩa là "không bao giờ lỗi". Hệ thống thực tế luôn có lỗi: server chết, network chập chờn, disk đầy, deploy lỗi, con người thao tác sai. Reliability nghĩa là **lỗi cục bộ không dễ biến thành sự cố toàn hệ thống**, và khi có sự cố thì hệ thống phục hồi được trong giới hạn chấp nhận được.

#### 1. Fault khác Failure

**Fault** là lỗi ở một thành phần. **Failure** là hệ thống không còn phục vụ đúng cho người dùng.

```
Fault:
  Một app server chết
  Một replica DB lag
  Một request đến payment gateway timeout

Failure:
  User không checkout được
  Tiền bị trừ hai lần
  Dữ liệu đã commit bị mất
```

Mục tiêu là **fault tolerance**: thiết kế để fault không dễ dẫn đến failure.

Ví dụ:

```
Không fault-tolerant:
  1 app server chết → toàn bộ website down

Fault-tolerant hơn:
  1 app server chết → load balancer bỏ node đó → node khác tiếp tục serve
```

#### 2. Ba nhóm lỗi chính

| Loại | Ví dụ | Giải pháp |
|------|-------|-----------|
| **Hardware** | Disk hỏng, máy chết, AZ mất điện | Replication, redundant servers, multi-AZ |
| **Software** | Bug, memory leak, deadlock, deploy lỗi | Tests, canary, rollback, circuit breaker |
| **Human** | Xóa nhầm data, config sai, chạy script sai môi trường | Approval, audit log, safe defaults, runbook |

Hardware fault thường dễ hình dung, nhưng software và human fault mới là nguồn outage rất phổ biến trong production.

#### 3. Reliability gồm nhiều mục tiêu nhỏ

Reliability không chỉ là uptime.

| Mục tiêu | Câu hỏi cần trả lời |
|----------|---------------------|
| **Availability** | Hệ thống có phục vụ request không? |
| **Durability** | Data đã commit có bị mất không? |
| **Correctness** | Hệ thống có trả kết quả đúng không? |
| **Recovery** | Khi lỗi xảy ra, mất bao lâu để phục hồi? |
| **Isolation** | Lỗi ở một phần có lan sang phần khác không? |

Ví dụ payment system: uptime 99.99% vẫn chưa đủ nếu thỉnh thoảng charge tiền hai lần. Với hệ thống tài chính, **correctness** có thể quan trọng hơn availability.

#### 4. Các chỉ số hay dùng

| Chỉ số | Nghĩa |
|--------|-------|
| **MTBF** | Mean Time Between Failures — trung bình bao lâu xảy ra lỗi |
| **MTTR** | Mean Time To Recovery — trung bình bao lâu phục hồi |
| **RTO** | Recovery Time Objective — business chịu downtime tối đa bao lâu |
| **RPO** | Recovery Point Objective — business chịu mất tối đa bao nhiêu data |
| **Error rate** | Tỷ lệ request lỗi |

Hai hệ thống cùng uptime 99.9% có thể rất khác nhau:

```
Hệ A: mỗi tháng down 1 lần, mỗi lần 43 phút
Hệ B: mỗi ngày lỗi lặt vặt vài phút
```

Tổng downtime có thể gần giống nhau, nhưng trải nghiệm vận hành và user impact khác nhau. Vì vậy cần nhìn cả MTTR, error rate, blast radius, và loại user journey bị ảnh hưởng.

#### 5. Pattern tăng reliability

| Pattern | Giải quyết vấn đề |
|---------|-------------------|
| **Replication** | Một node chết vẫn còn bản sao khác |
| **Health check + load balancer** | Không gửi traffic vào node lỗi |
| **Timeout** | Không chờ vô hạn khi dependency treo |
| **Retry + backoff + jitter** | Vượt qua lỗi tạm thời mà không tạo retry storm |
| **Circuit breaker** | Downstream lỗi không kéo sập toàn hệ thống |
| **Bulkhead** | Cô lập tài nguyên để lỗi không lan rộng |
| **Idempotency key** | Retry request ghi mà không tạo side effect trùng |
| **Backup + restore test** | Có thể phục hồi khi data hỏng hoặc bị xóa |

Retry là ví dụ dễ dùng sai:

```
Đúng:
  Timeout gọi service A → retry 2-3 lần với backoff + jitter
  Operation idempotent hoặc có idempotency key

Sai:
  Payment timeout → retry mù → có thể charge 2 lần
  10,000 clients cùng retry ngay lập tức → downstream càng chết nhanh
```

#### 6. Checklist khi đánh giá reliability

1. Nếu một app server chết, traffic có tự chuyển sang node khác không?
2. Nếu database primary chết, failover mất bao lâu và có mất data không?
3. Nếu downstream chậm, service có timeout/circuit breaker không?
4. Retry có idempotency và backoff không?
5. Backup có được restore thử định kỳ không, hay chỉ "có backup" trên giấy?
6. Deploy lỗi có rollback nhanh không?
7. Có monitor đúng user journey quan trọng như login, checkout, payment không?
8. Lỗi ở tính năng phụ có làm chết core flow không?

### Scalability — Khả năng mở rộng

**Là:** Hệ thống vẫn giữ được hiệu năng chấp nhận được khi tải tăng.

Điểm dễ nhầm: **scalable không có nghĩa là "nhanh"**. Một hệ thống có thể rất nhanh ở 1,000 requests/giây nhưng sập ở 2,000 requests/giây. Khi nói một hệ thống "scale được", luôn phải nói rõ:

> Nếu tải tăng theo cách nào, từ mức nào lên mức nào, hệ thống sẽ phản ứng ra sao?

Ví dụ câu hỏi đúng:
- Nếu request/giây tăng từ 1,000 lên 10,000, latency P99 có còn dưới 200ms không?
- Nếu số user tăng 10 lần, database có cần shard không?
- Nếu dữ liệu tăng từ 100GB lên 10TB, backup và query analytics còn chạy được không?
- Nếu một user có 30 triệu followers đăng bài, hệ thống có bị nghẽn không?

#### 1. Mô tả tải trước khi nói scale

Muốn bàn về scalability, trước hết phải biết **load parameters** — các con số mô tả tải của hệ thống.

| Loại tải | Ví dụ |
|----------|-------|
| **Traffic** | requests/giây, peak traffic, số kết nối đồng thời |
| **Dữ liệu** | tổng dung lượng, tốc độ ghi mới, số row/document |
| **Tỉ lệ read/write** | 95% read + 5% write khác hoàn toàn 50/50 |
| **Fan-out** | 1 hành động tạo ra bao nhiêu việc phía sau |
| **Hot key / hot user** | một key, một user, hoặc một topic nhận traffic vượt trội |

Không có load parameter thì câu "hệ thống này scale được không?" gần như vô nghĩa.

**Ví dụ Twitter (2012):**
- Post tweet: 4,600 requests/giây, peak khoảng 12,000 requests/giây
- Đọc home timeline: khoảng 300,000 requests/giây

Từ hai số này có thể thấy Twitter không bị khó chủ yếu ở việc đăng tweet. Bài toán lớn hơn là **đọc timeline**, vì số lần đọc lớn hơn số lần ghi rất nhiều.

#### 2. Mô tả hiệu năng bằng percentile

Sau khi biết tải, cần nói hệ thống phản ứng thế nào. Thường dùng:

| Chỉ số | Nghĩa | Dùng để hiểu |
|--------|-------|--------------|
| **Throughput** | Xử lý được bao nhiêu request/giây | Sức chứa của hệ thống |
| **Latency / response time** | Một request mất bao lâu để hoàn thành | Trải nghiệm người dùng |
| **P50** | 50% requests nhanh hơn mức này | Trải nghiệm bình thường |
| **P95** | 95% requests nhanh hơn mức này | Nhóm chậm bắt đầu đáng chú ý |
| **P99** | 99% requests nhanh hơn mức này | Tail latency, thường gây khó chịu nhất |

Không nên chỉ nhìn **average latency**. Ví dụ: 99 request mất 10ms, 1 request mất 1000ms.

```
Average = (99 × 10ms + 1 × 1000ms) / 100 = 19.9ms
```

Average nhìn có vẻ ổn, nhưng vẫn có một người dùng phải chờ 1 giây. Ở hệ thống lớn, 1% request chậm có thể là hàng nghìn user mỗi phút.

**Head-of-line blocking** làm vấn đề này nặng hơn:

```
Queue xử lý request:
Request 1: 10ms
Request 2: 10ms
Request 3: 1000ms  ← request chậm
Request 4: phải chờ
Request 5: phải chờ
```

Request 4 và 5 có thể rất đơn giản, nhưng vẫn bị chậm vì đứng sau request 3. Vì vậy latency nên được đo **từ phía client** end-to-end, không chỉ đo thời gian xử lý bên trong server.

#### 3. Chọn chiến lược mở rộng

Có hai hướng cơ bản:

```
Vertical scaling (scale-up):
1 server 64GB RAM → 1 server 128GB RAM
```

Scale-up dễ hiểu, ít phải đổi kiến trúc, nhưng có giới hạn phần cứng và càng lên cao càng đắt.

```
Horizontal scaling (scale-out):
4 servers 16GB RAM → 8 servers 16GB RAM
```

Scale-out có thể đi xa hơn, nhưng buộc hệ thống phải xử lý các vấn đề phân tán: load balancing, replication, partitioning/sharding, consistency, deploy, monitoring.

Một pattern quan trọng để scale-out tầng application là **stateless service**.

```
Stateful:
User login → session nằm trong RAM của Server 1
Request sau vào Server 2 → Server 2 không biết user đã login

Stateless:
User login → session/token lưu ở Redis, database, hoặc ký trong JWT
Bất kỳ server nào cũng xử lý được request tiếp theo
```

Khi service stateless, cloud/load balancer có thể thêm hoặc bớt server dễ hơn:

```
Ngày thường:       App Server × 2
Flash sale 11/11:  App Server × 8
Sau flash sale:    App Server × 2
```

Auto-scaling chỉ giải quyết tốt tầng có thể nhân bản ngang. Nếu bottleneck nằm ở một database duy nhất, thêm 20 app servers có khi chỉ làm database chết nhanh hơn.

#### 4. Case study: Twitter timeline

Với Twitter, một tweet mới phải xuất hiện trong timeline của followers. Có hai cách thiết kế chính.

**Cách 1: Fan-out-on-read — tính timeline khi người dùng mở app**

Khi user mở home timeline, database tìm tất cả người mà user đang follow, lấy tweet mới nhất của họ, sort lại rồi trả về:

```sql
SELECT tweets.*, users.*
FROM tweets
JOIN users   ON tweets.sender_id = users.id
JOIN follows ON follows.followee_id = users.id
WHERE follows.follower_id = :current_user
ORDER BY tweets.created_at DESC
LIMIT 100;
```

Ưu điểm: đăng tweet rất rẻ, vì chỉ cần ghi một tweet.

Nhược điểm: đọc timeline rất đắt. Nếu chạy query này 300,000 lần/giây, database phải JOIN và sort liên tục trên dữ liệu lớn.

**Cách 2: Fan-out-on-write — tính timeline trước khi có người đọc**

Khi Alice đăng tweet, hệ thống ghi tweet đó vào timeline cache/inbox của từng follower.

```
Alice có 75 followers
1 tweet → ghi vào 75 timeline
```

Ưu điểm: đọc timeline rất nhanh, vì chỉ cần đọc danh sách đã chuẩn bị sẵn.

Nhược điểm: đăng tweet có thể rất đắt.

```
Celebrity có 30 triệu followers
1 tweet → 30 triệu writes
```

Vì vậy Twitter dùng hướng **hybrid**:

```
User bình thường:
  Fan-out-on-write
  → ghi trước vào timeline của followers, đọc rất nhanh

Celebrity / tài khoản có quá nhiều followers:
  Không fan-out toàn bộ khi write
  → khi đọc timeline mới trộn thêm tweet của các tài khoản lớn
```

Bài học: scalability thường là **đổi chi phí từ chỗ này sang chỗ khác**. Twitter chấp nhận write path phức tạp hơn để read path nhanh hơn, vì workload của họ read-heavy.

#### 5. Checklist khi đánh giá scalability

Trước khi kết luận một thiết kế scale được, hãy hỏi:

1. Load parameter chính là gì: request/giây, data size, fan-out, concurrent users, hay hot keys?
2. Bottleneck hiện nằm ở đâu: CPU, RAM, disk I/O, network, database, queue, lock, hay service bên ngoài?
3. Khi tải tăng 10 lần, latency P95/P99 thay đổi thế nào?
4. Có thể scale-out không, hay đang phụ thuộc vào một node duy nhất?
5. Nếu thêm server, bottleneck có biến mất hay chỉ chuyển sang database?
6. Có cần cache, queue, partitioning, replication, hoặc pre-computation không?

### Maintainability — Dễ bảo trì

**Là:** Hệ thống dễ vận hành, dễ hiểu, dễ sửa, và dễ thay đổi trong nhiều năm.

Thực tế: chi phí lớn nhất của phần mềm thường nằm **sau khi viết xong** — vận hành, debug, sửa bug, onboarding người mới, thêm tính năng, migrate dữ liệu, thay đổi requirement.

Một hệ thống chạy được hôm nay nhưng không ai dám sửa sau 6 tháng thì maintainability kém.

#### 1. Operability — Dễ vận hành

Operability nghĩa là team có thể hiểu hệ thống đang chạy thế nào và xử lý sự cố mà không phải đoán mò.

Một hệ thống dễ vận hành thường có:
- Metrics cho latency, error rate, throughput, saturation
- Logs có correlation/request ID
- Distributed tracing cho request đi qua nhiều services
- Dashboard cho user journey quan trọng
- Alert ít nhưng đúng, không spam
- Runbook cho các sự cố phổ biến
- Deploy/rollback rõ ràng
- Ownership rõ: service này team nào chịu trách nhiệm

Ví dụ:

```
Khó vận hành:
  User báo checkout chậm
  Log rải ở 5 services, không có correlation ID
  Không biết chậm ở inventory, payment hay database

Dễ vận hành hơn:
  Trace cho request checkout cho thấy:
    API Gateway: 10ms
    Order Service: 40ms
    Inventory Service: 2.5s  ← bottleneck
    Payment Service: 80ms
```

#### 2. Simplicity — Giữ hệ thống đơn giản

Simplicity không có nghĩa là code ít dòng nhất. Nó nghĩa là hệ thống có ít khái niệm thừa, ít coupling ẩn, và người đọc có thể tạo mental model đúng.

Complexity thường đến từ:
- Abstraction quá sớm
- Microservices khi domain chưa rõ
- Shared database giữa nhiều services
- Config quá nhiều nhánh
- Logic business nằm rải rác ở controller, queue consumer, stored procedure
- Async flow không có tracing
- Data model không khớp với business

**Essential complexity** là độ phức tạp vốn có của bài toán. Ví dụ: tính thuế nhiều quốc gia vốn đã phức tạp.

**Accidental complexity** là độ phức tạp do implementation tạo thêm. Ví dụ: cùng một rule tính thuế nhưng nằm ở 4 services khác nhau và lệch nhau.

Mục tiêu không phải xóa mọi complexity, mà là **không tạo complexity không cần thiết**.

#### 3. Evolvability — Dễ thay đổi

Requirement luôn thay đổi. Hệ thống maintainable là hệ thống có thể thay đổi mà không phá vỡ quá nhiều thứ.

Các dấu hiệu evolvability tốt:
- Module/service boundaries rõ
- API có versioning và backward compatibility
- Database migration làm được từng bước
- Tests bảo vệ behavior quan trọng
- Code tách domain logic khỏi framework/persistence
- Có feature flag cho rollout từng phần
- Không có quá nhiều dependency vòng tròn

Ví dụ migration schema an toàn:

```
Muốn đổi user.name → user.first_name + user.last_name

Bước 1: Add columns mới, nullable
Bước 2: Deploy code dual-write cả field cũ và mới
Bước 3: Backfill data cũ
Bước 4: Deploy code đọc field mới
Bước 5: Sau khi chắc chắn không còn reader cũ, xóa field cũ
```

Làm kiểu này chậm hơn một bước `ALTER TABLE DROP COLUMN`, nhưng giảm rủi ro downtime và rollback lỗi.

#### 4. Maintainability là trade-off với tốc độ ban đầu

Không phải lúc nào cũng cần kiến trúc "đẹp" nhất ngay từ đầu. Prototype, MVP, internal tool có thể chấp nhận nợ kỹ thuật có kiểm soát.

Nhưng cần phân biệt:

| Loại quyết định | Có thể chấp nhận? |
|-----------------|-------------------|
| Hardcode tạm config cho prototype 1 ngày | Có thể |
| Không có backup cho production database | Không |
| Monolith cho team 5 người | Thường hợp lý |
| Tách 30 microservices khi domain chưa rõ | Rủi ro cao |
| Bỏ test cho payment flow | Không nên |

Maintainability tốt không phải là over-engineering. Nó là chọn mức kỷ luật phù hợp với rủi ro.

#### 5. Checklist khi đánh giá maintainability

1. Người mới có thể hiểu flow chính trong vài ngày không?
2. Khi production lỗi, có log/metric/trace đủ để debug không?
3. Có thể deploy và rollback mà không cần thao tác tay nguy hiểm không?
4. Business rule quan trọng nằm một chỗ hay rải rác nhiều nơi?
5. Database migration có backward-compatible không?
6. Tests có bảo vệ các invariant quan trọng không?
7. Service/module boundaries có theo business domain không?
8. Complexity hiện tại là do bài toán thật sự cần, hay do thiết kế tạo thêm?

---

[← Trang chủ](../README.md) | [Tiếp theo: Dữ liệu được mô hình hóa như thế nào? →](./02-data-models.md)
