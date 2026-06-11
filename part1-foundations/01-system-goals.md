[← Trang chủ](../README.md) | **Phần I — Nền tảng**

## 1. Ba mục tiêu của mọi hệ thống

> **TL;DR:** Hệ thống tốt không chỉ là "chạy được". Nó phải đáng tin cậy khi có lỗi, mở rộng được khi tải tăng, và dễ vận hành/thay đổi trong nhiều năm. Ba mục tiêu nền tảng là **Reliability** (hoạt động đúng trong fault model đã định nghĩa), **Scalability** (giữ hiệu năng chấp nhận được khi tải tăng), và **Maintainability** (team có thể hiểu, vận hành, sửa và phát triển hệ thống an toàn).

Mọi quyết định kiến trúc đều là trade-off giữa ba mục tiêu này.

```
Reliable nhưng quá phức tạp -> khó maintain
Scale rất xa nhưng vận hành đắt -> chưa chắc phù hợp
Code nhanh ra mắt nhưng không có backup -> rủi ro production
```

### So sánh nhanh

| Mục tiêu | Câu hỏi chính | Ví dụ failure nếu làm kém |
|----------|---------------|----------------------------|
| **Reliability** | Khi có lỗi, hệ thống có phục vụ đúng không? | mất dữ liệu, double charge, checkout down |
| **Scalability** | Khi tải tăng, latency/cost có còn chấp nhận được không? | DB quá tải, P99 tăng mạnh, queue lag |
| **Maintainability** | Team có hiểu, vận hành và thay đổi hệ thống an toàn không? | deploy sợ hãi, debug mò, migration nguy hiểm |

Không có hệ thống nào tối ưu mọi thứ vô hạn. Ta cần biết mục tiêu nào quan trọng nhất với từng bài toán.

### 1. Reliability

Reliability nghĩa là hệ thống tiếp tục phục vụ đúng trong các lỗi đã dự đoán.

Điểm quan trọng: reliability không có nghĩa là "không bao giờ lỗi". Production luôn có lỗi:

- server chết,
- disk đầy,
- network timeout,
- deploy lỗi,
- dependency chậm,
- người vận hành thao tác sai.

Reliability là thiết kế để lỗi cục bộ không dễ biến thành sự cố toàn hệ thống.

### Fault vs Failure

| Khái niệm | Nghĩa |
|-----------|------|
| **Fault** | Một thành phần bị lỗi |
| **Failure** | Hệ thống không còn phục vụ đúng cho user |

Ví dụ:

```
Fault:
  một app server chết
  một replica DB lag
  payment gateway timeout

Failure:
  user không checkout được
  tiền bị trừ hai lần
  data đã commit bị mất
```

Mục tiêu là fault tolerance: fault xảy ra nhưng không dễ dẫn đến failure.

### Reliability không chỉ là uptime

| Mục tiêu nhỏ | Câu hỏi |
|--------------|---------|
| **Availability** | Hệ thống có trả lời request không? |
| **Durability** | Data đã commit có mất không? |
| **Correctness** | Kết quả có đúng không? |
| **Recovery** | Lỗi xảy ra thì phục hồi bao lâu? |
| **Isolation** | Lỗi ở một phần có lan sang phần khác không? |

Ví dụ payment: uptime cao vẫn chưa đủ nếu thỉnh thoảng charge hai lần. Với hệ tài chính, correctness có thể quan trọng hơn availability.

### Chỉ số reliability

| Chỉ số | Nghĩa |
|--------|------|
| **MTBF** | Trung bình bao lâu xảy ra lỗi |
| **MTTR** | Trung bình bao lâu phục hồi |
| **RTO** | Business chịu downtime tối đa bao lâu |
| **RPO** | Business chịu mất tối đa bao nhiêu data |
| **Error rate** | Tỷ lệ request lỗi |
| **Blast radius** | Lỗi ảnh hưởng bao nhiêu user/tính năng |

RTO/RPO là business decision. Kỹ thuật chỉ đưa ra cost và phương án.

### Pattern tăng reliability

| Pattern | Giải quyết |
|---------|------------|
| **Replication** | Node chết vẫn còn bản sao |
| **Health check + load balancer** | Không route traffic vào node lỗi |
| **Timeout** | Không chờ vô hạn |
| **Retry + backoff + jitter** | Vượt lỗi tạm thời mà không tạo retry storm |
| **Circuit breaker** | Downstream lỗi không kéo sập caller |
| **Bulkhead** | Cô lập tài nguyên giữa dependency |
| **Idempotency key** | Retry mutating request không tạo side effect trùng |
| **Backup + restore test** | Phục hồi khi data hỏng/xóa nhầm |

Retry dễ dùng sai:

```
Tốt:
  retry request idempotent với backoff + jitter

Nguy hiểm:
  payment timeout -> retry mù -> double charge
  10,000 client retry ngay -> dependency càng sập
```

### 2. Scalability

Scalability nghĩa là hệ thống giữ được hiệu năng/cost chấp nhận được khi tải tăng.

Scalable không đồng nghĩa nhanh. Một hệ thống có thể nhanh ở 1,000 RPS nhưng sập ở 2,000 RPS.

Khi nói "scale", phải nói rõ:

- tải tăng theo chiều nào?
- từ mức nào lên mức nào?
- chỉ số nào vẫn phải giữ?

Ví dụ câu hỏi tốt:

- P99 latency có dưới 200ms khi RPS tăng 10 lần không?
- Dữ liệu từ 100GB lên 10TB thì backup/query còn chạy được không?
- Một tenant lớn bất thường có làm nóng một shard không?
- Queue lag tăng thì hệ thống degrade thế nào?

### Load parameters

| Loại tải | Ví dụ |
|----------|-------|
| **Traffic** | RPS/QPS, peak factor, concurrent connections |
| **Data size** | tổng dung lượng, rows/documents, growth/day |
| **Read/write ratio** | 99% read khác rất xa 50/50 |
| **Fan-out** | một action tạo bao nhiêu work phía sau |
| **Hot key/tenant** | một key/user/tenant nhận traffic vượt trội |
| **Payload size** | response 1KB khác response 5MB |

Không có load parameter thì câu "hệ thống scale được không" gần như vô nghĩa.

### Percentile latency

Không chỉ nhìn average. Dùng percentile:

| Metric | Nghĩa |
|--------|------|
| **P50** | 50% request nhanh hơn mức này |
| **P95** | 95% request nhanh hơn mức này |
| **P99** | 99% request nhanh hơn mức này |

Tail latency thường là nơi user thật khó chịu nhất.

```
99 request: 10ms
1 request: 1000ms

Average nhìn ổn hơn thực tế,
nhưng vẫn có user chờ 1 giây.
```

### Scale up vs scale out

**Vertical scaling / scale-up**

```
1 server 64GB RAM -> 1 server 128GB RAM
```

Đơn giản hơn, nhưng có giới hạn phần cứng và chi phí tăng nhanh.

**Horizontal scaling / scale-out**

```
4 servers -> 8 servers
```

Đi xa hơn, nhưng tạo vấn đề distributed systems: load balancing, replication, partitioning, consistency, observability.

### Stateless service

Tầng app dễ scale hơn nếu stateless.

```
Stateful:
  session nằm trong RAM server 1
  request sau vào server 2 -> không biết user

Stateless:
  session/token/cache nằm ngoài app server
  bất kỳ server nào xử lý được
```

Nhưng scale app server không giải quyết bottleneck DB. Nếu DB là cổ chai, thêm app server chỉ làm DB quá tải nhanh hơn.

### Pattern tăng scalability

| Pattern | Khi dùng |
|---------|----------|
| **Cache** | Read-heavy, stale chấp nhận được |
| **Read replica** | Tách read khỏi primary, chấp nhận lag |
| **Queue** | Xử lý async, hấp thụ spike |
| **Partitioning/sharding** | Data/load quá lớn cho một node |
| **CDN** | Static/media/public content gần user |
| **Precompute/materialized view** | Query đắt nhưng pattern lặp lại |
| **Backpressure/rate limit** | Bảo vệ hệ thống khi overload |

### 3. Maintainability

Maintainability nghĩa là hệ thống dễ hiểu, dễ vận hành và dễ thay đổi.

Chi phí lớn của phần mềm thường nằm sau khi viết xong:

- debug production,
- onboarding người mới,
- migrate schema,
- thêm feature,
- xử lý incident,
- nâng cấp dependency,
- đổi requirement.

Một hệ thống chạy được hôm nay nhưng không ai dám sửa sau 6 tháng là hệ thống maintainability kém.

### Operability

Hệ thống dễ vận hành cần:

- metrics cho latency/error/traffic/saturation,
- logs có correlation ID,
- traces cho request qua nhiều service,
- alert ít nhưng đúng,
- runbook cho incident phổ biến,
- deploy/rollback rõ,
- ownership rõ.

Ví dụ:

```
Khó debug:
  user báo checkout chậm
  log rải ở 5 service, không có trace_id

Dễ debug hơn:
  trace cho thấy Inventory Service mất 2.5s
```

### Simplicity

Simplicity không phải ít dòng code nhất. Nó là ít khái niệm thừa, ít coupling ẩn, và mental model rõ.

Complexity thường đến từ:

- abstraction quá sớm,
- microservices khi domain chưa rõ,
- shared database giữa services,
- business rule rải rác,
- async flow không tracing,
- config quá nhiều nhánh.

Phân biệt:

| Loại complexity | Nghĩa |
|-----------------|------|
| **Essential** | Độ phức tạp vốn có của domain |
| **Accidental** | Độ phức tạp do thiết kế/implementation tạo thêm |

Mục tiêu là giảm accidental complexity.

### Evolvability

Hệ thống dễ thay đổi thường có:

- module/service boundary rõ,
- API backward-compatible,
- migration từng bước,
- tests cho invariant quan trọng,
- feature flag cho rollout,
- domain logic không dính chặt framework/persistence,
- ít dependency vòng tròn.

Ví dụ schema migration an toàn:

```
Muốn đổi user.name -> first_name + last_name

1. Add column mới nullable
2. Deploy code đọc được cả cũ và mới
3. Dual-write nếu cần
4. Backfill
5. Switch read sang field mới
6. Sau khi an toàn mới xóa field cũ
```

### Maintainability không phải over-engineering

| Quyết định | Nhận xét |
|------------|----------|
| Monolith cho team nhỏ | Thường hợp lý |
| Modular boundary rõ | Tốt nếu không quá nặng |
| 30 microservices khi domain chưa rõ | Rủi ro cao |
| Không backup production DB | Không chấp nhận được |
| Không test payment invariant | Rủi ro cao |

Maintainability tốt là chọn mức kỷ luật phù hợp với rủi ro.

### Checklist tổng hợp

**Reliability**

- [ ] Một instance chết thì traffic có chuyển hướng không?
- [ ] DB failover mất bao lâu và có mất data không?
- [ ] Dependency chậm có timeout/circuit breaker không?
- [ ] Retry có idempotency không?
- [ ] Backup đã restore test chưa?

**Scalability**

- [ ] Load parameter chính là gì?
- [ ] Bottleneck hiện ở đâu?
- [ ] P95/P99 thay đổi thế nào khi tải tăng?
- [ ] Có hot key/tenant không?
- [ ] Scale app có làm DB chết nhanh hơn không?

**Maintainability**

- [ ] Người mới hiểu flow chính được không?
- [ ] Có log/metric/trace đủ debug không?
- [ ] Deploy/rollback có an toàn không?
- [ ] Business rule quan trọng nằm ở đâu?
- [ ] Migration có backward-compatible không?
- [ ] Complexity là cần thiết hay do thiết kế tạo thêm?

### Kết luận

Ba mục tiêu này là khung đọc toàn bộ handbook. Mỗi chương sau đều là một cách cụ thể để đánh đổi giữa reliability, scalability và maintainability. Khi thiết kế hệ thống, hãy nói rõ mục tiêu nào quan trọng nhất và chi phí nào bạn chấp nhận.

---

[← Trang chủ](../README.md) | [2. Data Models →](./02-data-models.md)
