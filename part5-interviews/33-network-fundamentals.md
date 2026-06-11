[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 33. Network Fundamentals

> **TL;DR:** DNS phân giải domain thành IP qua chuỗi Recursive Resolver → Root → TLD → Nameserver. TCP đảm bảo tin cậy (3-way handshake), UDP nhanh hơn nhưng không đảm bảo. HTTP/3 dùng QUIC/UDP để giải quyết HOL blocking của HTTP/2. TLS mã hóa tất cả traffic; mTLS dùng cho service-to-service authentication.

### DNS

```
Browser: "IP của api.example.com?"
→ Recursive Resolver → Root Server → .com TLD → example.com Nameserver → IP
```

| Record | Dùng cho |
|--------|---------|
| A | Domain → IPv4 |
| CNAME | Alias → domain khác |
| MX | Email server |
| TXT | Verification, SPF, DKIM |

**DNS cho System Design:**
- **GeoDNS:** Trả về IP gần nhất → giảm latency
- **DNS Failover:** Auto xóa IP unhealthy, nhưng không tức thì vì resolver/client có cache và TTL
- **TTL thấp** trước khi migrate

**Pitfall:** DNS không phải service discovery realtime. Nếu cần failover trong vài giây giữa instances nội bộ, dùng load balancer/service discovery; DNS phù hợp hơn cho routing cấp vùng hoặc endpoint ổn định.

### TCP vs UDP

| | TCP | UDP |
|-|-----|-----|
| Kết nối | 3-way handshake | Không |
| Tin cậy | Đảm bảo đến đúng, đủ, đúng thứ tự | Không đảm bảo |
| Dùng khi | File transfer, HTTP, database | Video call, game, DNS, streaming |

TCP tin cậy nhưng không miễn phí: handshake, congestion control và head-of-line blocking có thể tăng latency. UDP nhẹ hơn, nhưng nếu cần reliability thì application/protocol phía trên phải tự xử lý. QUIC là ví dụ: chạy trên UDP nhưng tự implement reliability, congestion control và encryption.

### HTTP Evolution

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|-|----------|--------|--------|
| Transport | TCP | TCP | QUIC (trên UDP) |
| Multiplexing | Hạn chế, thường cần nhiều connections | Có nhiều streams trên 1 TCP connection | Có nhiều streams trên QUIC |
| HOL blocking | Có ở request/connection level | Hết HOL ở HTTP layer, vẫn bị TCP-level HOL | Giảm TCP-level HOL vì QUIC multiplex ở user space |
| Header compression | Không | HPACK | QPACK |
| 0-RTT reconnect | Không | Không | Có, nhưng cần cẩn thận replay risk |

*HOL Blocking:* Một packet bị mất → toàn bộ stream đợi. HTTP/3 dùng QUIC/UDP giải quyết TCP-level HOL blocking.

### TLS/mTLS

**TLS:** Client verify server certificate. Mọi HTTPS đều dùng TLS.

**mTLS (mutual TLS):** Cả client VÀ server đều xác thực lẫn nhau. Dùng trong service-to-service (Service Mesh).

**TLS Handshake (simplified):**
```
Client → Server: "Tôi hỗ trợ TLS 1.3, cipher suites: [AES-GCM, ChaCha20...]"
Client/Server: Trao đổi key shares cho ECDHE
Server → Client: Certificate (public key + CA signature) + chosen cipher
Client:          Verify certificate với trusted CA
Both:            Tính session keys từ ECDHE shared secret
→ Từ đây tất cả communication được mã hóa với session keys
```

TLS hiện đại không mã hóa session key trực tiếp bằng public key của server như RSA key exchange cũ. TLS 1.3 dùng ephemeral Diffie-Hellman để có forward secrecy: lộ private key server sau này không tự động giải mã được traffic cũ đã capture.

**Certificate management thực tế:**
- **Let's Encrypt:** Free TLS certificates, auto-renew → không lý do gì không dùng HTTPS
- **cert-manager (Kubernetes):** Tự động request, renew, rotate certificates
- **Certificate pinning:** Mobile app chỉ trust specific certificate → chống MITM nhưng cứng đầu khi cần rotate

### Checklist network khi system design

1. Client ở vùng nào, latency budget là bao nhiêu?
2. Cần L4 load balancer hay L7 routing theo path/header?
3. Timeout giữa services đã được set chưa?
4. DNS TTL có phù hợp với kế hoạch failover/migration không?
5. Traffic internal có cần mTLS không?
6. Protocol cần bidirectional/streaming không, hay HTTP request-response đủ?

---

[← 32. Object Storage & File Handling](./32-object-storage.md) | [Trang chủ](../README.md) | [34. Consensus & Coordination →](./34-consensus-coordination.md)
