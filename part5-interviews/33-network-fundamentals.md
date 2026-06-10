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
- **DNS Failover:** Auto xóa IP unhealthy
- **TTL thấp** trước khi migrate

### TCP vs UDP

| | TCP | UDP |
|-|-----|-----|
| Kết nối | 3-way handshake | Không |
| Tin cậy | Đảm bảo đến đúng, đủ, đúng thứ tự | Không đảm bảo |
| Dùng khi | File transfer, HTTP, database | Video call, game, DNS, streaming |

### HTTP Evolution

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|-|----------|--------|--------|
| Transport | TCP | TCP | QUIC (UDP) |
| Multiplexing | HOL blocking | Có | Có |
| Header compression | Không | HPACK | QPACK |
| 0-RTT reconnect | Không | Không | Có |

*HOL Blocking:* Một packet bị mất → toàn bộ stream đợi. HTTP/3 dùng QUIC/UDP giải quyết TCP-level HOL blocking.

### TLS/mTLS

**TLS:** Client verify server certificate. Mọi HTTPS đều dùng TLS.

**mTLS (mutual TLS):** Cả client VÀ server đều xác thực lẫn nhau. Dùng trong service-to-service (Service Mesh).

**TLS Handshake (simplified):**
```
Client → Server: "Tôi hỗ trợ TLS 1.3, cipher suites: [AES-GCM, ChaCha20...]"
Server → Client: Certificate (public key + CA signature) + Chosen cipher
Client:          Verify certificate với trusted CA
Client → Server: Encrypted with server's public key
                 [Negotiate session keys using ECDH key exchange]
Both:            Symmetric encryption với session keys
→ Từ đây tất cả communication được mã hóa với session keys
```

**Certificate management thực tế:**
- **Let's Encrypt:** Free TLS certificates, auto-renew → không lý do gì không dùng HTTPS
- **cert-manager (Kubernetes):** Tự động request, renew, rotate certificates
- **Certificate pinning:** Mobile app chỉ trust specific certificate → chống MITM nhưng cứng đầu khi cần rotate

---

[← 32. Object Storage & File Handling](./32-object-storage.md) | [Trang chủ](../README.md) | [34. Consensus & Coordination →](./34-consensus-coordination.md)
