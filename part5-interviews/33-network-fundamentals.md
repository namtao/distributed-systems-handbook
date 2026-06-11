[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 33. Network Fundamentals

> **TL;DR:** System design cần hiểu DNS, TCP/UDP, HTTP evolution, TLS và load balancing. DNS phân giải tên thành endpoint nhưng không phải service discovery realtime. TCP cung cấp reliable ordered byte stream; UDP không đảm bảo nhưng là nền cho QUIC/HTTP/3. HTTP/2 multiplex nhiều stream trên một TCP connection nhưng vẫn chịu TCP-level head-of-line blocking. HTTP/3 chạy trên QUIC/UDP để giảm vấn đề này. TLS bảo vệ confidentiality/integrity; mTLS thêm xác thực client/service.

### 1. DNS

DNS phân giải domain thành record.

```
Browser hỏi: api.example.com?
  -> recursive resolver
  -> root
  -> TLD .com
  -> authoritative nameserver example.com
  -> IP/record
```

Record phổ biến:

| Record | Dùng cho |
|--------|----------|
| **A** | domain -> IPv4 |
| **AAAA** | domain -> IPv6 |
| **CNAME** | alias tới domain khác |
| **MX** | mail server |
| **TXT** | verification, SPF/DKIM/DMARC |
| **NS** | authoritative nameserver |

DNS có cache ở nhiều tầng: browser, OS, resolver, recursive DNS. TTL thấp giúp thay đổi nhanh hơn nhưng không đảm bảo failover tức thì vì client/resolver có thể cache hoặc behavior khác nhau.

### DNS trong system design

Hợp cho:

- routing cấp vùng,
- endpoint ổn định,
- traffic management cấp cao,
- migration có kế hoạch.

Không hợp cho:

- service discovery realtime giữa pod/instance thay đổi liên tục,
- failover vài giây tuyệt đối,
- health checking chi tiết từng request.

Trong nội bộ cluster, dùng load balancer/service discovery của platform thường phù hợp hơn.

### 2. TCP vs UDP

| | TCP | UDP |
|-|-----|-----|
| Kết nối | Có handshake | Không có connection theo nghĩa TCP |
| Reliability | Có retransmission | Không có mặc định |
| Ordering | Đảm bảo thứ tự byte stream | Không đảm bảo |
| Congestion control | Có | App/protocol tự xử lý nếu cần |
| Hợp khi | HTTP/1.1, HTTP/2, DB connection | DNS, voice/video, game, QUIC |

TCP cung cấp reliable ordered stream, nhưng nếu packet mất, dữ liệu sau đó có thể bị chặn tới khi packet bị mất được retransmit. Đây là một dạng head-of-line blocking.

UDP nhẹ hơn nhưng không đáng tin theo mặc định. Nếu cần reliability trên UDP, protocol tầng trên phải tự làm. QUIC là ví dụ.

### 3. HTTP evolution

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|-|----------|--------|--------|
| Transport | TCP | TCP | QUIC trên UDP |
| Multiplexing | Hạn chế, thường dùng nhiều connection | Nhiều stream trên một TCP connection | Nhiều stream trên QUIC |
| Header compression | Không như HTTP/2 | HPACK | QPACK |
| HOL blocking | Connection/request level | HTTP-layer giảm, TCP-level vẫn còn | Giảm TCP-level HOL giữa streams |

HTTP/2 cải thiện nhiều request song song qua một connection. Nhưng vì vẫn chạy trên TCP, mất packet có thể ảnh hưởng tất cả stream trên connection đó.

HTTP/3 chạy trên QUIC, multiplex stream ở tầng QUIC nên packet loss ở một stream không chặn tất cả stream theo cùng cách TCP.

### 4. TLS

TLS cung cấp:

- encryption,
- integrity,
- server authentication.

TLS hiện đại dùng key exchange tạm thời như ECDHE để có forward secrecy: nếu private key server bị lộ sau này, attacker không tự động giải mã được traffic cũ đã capture.

Đơn giản hóa TLS 1.3 handshake:

```
ClientHello: supported versions, cipher suites, key share
ServerHello: chosen parameters, key share, certificate
Client verifies certificate chain/hostname
Both derive session keys
Encrypted application data begins
```

Chi tiết phụ thuộc TLS version và configuration, nhưng điểm chính là client phải verify certificate đúng.

### 5. mTLS

TLS thường chỉ server trình certificate cho client. mTLS yêu cầu cả client cũng trình certificate.

```
Service A verifies Service B
Service B verifies Service A
```

Hợp khi:

- service-to-service authentication,
- zero-trust internal network,
- service mesh,
- workload identity.

Đánh đổi:

- certificate issuance/rotation,
- debugging khó hơn,
- clock/cert expiry issue,
- cần PKI/process rõ.

### 6. Load balancing network view

| Loại | Dựa trên | Hợp khi |
|------|----------|---------|
| **L4 LB** | IP/port/TCP/UDP | TCP generic, performance cao |
| **L7 LB** | HTTP host/path/header | API/web routing, canary, auth |
| **DNS routing** | DNS answer | region-level routing |
| **Client-side** | client chọn endpoint | SDK/service mesh/registry |

L7 có nhiều context hơn nhưng overhead và complexity cao hơn.

### 7. Timeouts

Network không đáng tin, nên mọi call cần timeout.

Timeout phải theo chain:

```
Client timeout > API timeout > downstream timeout
```

Nếu downstream timeout dài hơn caller timeout, downstream có thể vẫn xử lý sau khi caller đã bỏ cuộc, tạo retry/duplicate side effect.

### Checklist network

- [ ] Client ở region nào, latency budget là bao nhiêu?
- [ ] DNS TTL có phù hợp migration/failover không?
- [ ] Dùng L4 hay L7 load balancing?
- [ ] Service-to-service có cần mTLS không?
- [ ] Protocol cần request/response, streaming hay bidirectional?
- [ ] Timeout/retry có đồng bộ trên call chain không?
- [ ] Payload lớn có cần compression/CDN/range request không?
- [ ] HTTP/2/3 có thật sự giải quyết bottleneck hiện tại không?

### Kết luận

Network là phần dễ bị xem nhẹ trong system design. DNS, TCP/UDP, HTTP và TLS đều có trade-off trực tiếp tới latency, reliability, failover và security. Không cần nhớ mọi packet, nhưng phải biết boundary nào không đáng tin và timeout/routing/auth hoạt động ở đâu.

---

[← 32. Object Storage & File Handling](./32-object-storage.md) | [34. Consensus & Coordination →](./34-consensus-coordination.md)
