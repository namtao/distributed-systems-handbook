[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 18. Bảo mật & Phân quyền

> **TL;DR:** Security phải được thiết kế từ đầu. Authentication trả lời "ai đang gọi?", authorization trả lời "người đó được làm gì?". Password phải hash bằng thuật toán chuyên dụng như Argon2id/bcrypt/PBKDF2, không dùng SHA/MD5 thường. JWT tiện nhưng dễ sai: khó revoke, payload không mã hóa, cần validate signature/issuer/audience/expiry đúng. OWASP Top 10 là tài liệu awareness chuẩn; bản hiện tại được OWASP công bố là Top 10:2025.

Security không phải một feature riêng lẻ. Nó nằm trong:

- design,
- code,
- dependency,
- deployment,
- monitoring,
- incident response.

### 1. Authentication

Authentication xác minh danh tính.

| Cơ chế | Dùng khi | Lưu ý |
|--------|----------|-------|
| **Session cookie** | Web app truyền thống | Dễ revoke server-side, cần CSRF protection |
| **JWT access token** | API/mobile/internal auth | Stateless hơn, revoke khó hơn |
| **OAuth2** | Ủy quyền cho app truy cập tài nguyên | OAuth2 là authorization framework |
| **OpenID Connect** | Login identity trên OAuth2 | OIDC trả lời user là ai |
| **MFA/WebAuthn** | Tăng bảo vệ tài khoản | Hardware/security key mạnh hơn OTP SMS |

### Password storage

Không bao giờ lưu raw password. Không tự hash bằng SHA-256/MD5.

Nên dùng password hashing chuyên dụng:

- Argon2id,
- bcrypt,
- PBKDF2 nếu cần compatibility/FIPS tùy môi trường.

Yêu cầu:

- salt ngẫu nhiên mỗi password,
- cost factor phù hợp và có thể tăng theo thời gian,
- rate limit login,
- MFA cho tài khoản quan trọng,
- reset password token ngắn hạn và dùng một lần.

### JWT pitfalls

JWT payload thường chỉ base64url-encoded, không được mã hóa mặc định. Ai có token đều có thể đọc payload.

Không lưu secret/PII nhạy cảm trong JWT nếu không có lý do và cơ chế bảo vệ phù hợp.

Checklist validate JWT:

- Verify signature.
- Chỉ cho phép algorithm mong đợi, không tin `alg` từ token một cách mù quáng.
- Check `exp`, `nbf`, `iat` nếu dùng.
- Check `iss` và `aud`.
- Xử lý key rotation qua `kid` cẩn thận.
- Access token nên ngắn hạn; refresh token cần revocation/rotation.

Lưu JWT ở đâu phụ thuộc client và threat model. Với browser app, httpOnly secure cookie giảm rủi ro token bị JavaScript đọc khi XSS, nhưng cần CSRF protection. LocalStorage dễ dùng nhưng nếu XSS xảy ra, token có thể bị đánh cắp.

### 2. Authorization

Authorization kiểm tra quyền.

| Model | Cách nghĩ | Hợp khi |
|-------|-----------|---------|
| **RBAC** | user -> role -> permission | Admin/editor/viewer, enterprise app đơn giản |
| **ABAC** | quyết định dựa trên attribute user/resource/context | Policy phức tạp theo phòng ban, region, time |
| **ReBAC** | quyền dựa trên quan hệ | Google Drive-style sharing, org graph |

Rule:

- Deny by default.
- Check quyền server-side, không tin client.
- Check ở object/resource level, không chỉ route level.
- Log các action nhạy cảm.
- Test broken access control bằng case "user A truy cập resource của user B".

### 3. API Security

**SQL Injection**

Sai:

```python
query = f"SELECT * FROM users WHERE email = '{email}'"
```

Đúng:

```python
cursor.execute("SELECT * FROM users WHERE email = %s", (email,))
```

Dùng parameterized queries/prepared statements. Input validation không thay thế parameterized query.

**XSS**

- Escape/encode output theo context HTML/JS/URL.
- Dùng framework escaping đúng cách.
- Content Security Policy giúp giảm impact nhưng không thay thế escaping.
- Không render HTML từ user input nếu không sanitize kỹ.

**CSRF**

Nếu dùng cookie auth:

- CSRF token cho state-changing request.
- `SameSite=Lax` hoặc `Strict` khi phù hợp.
- Không dùng `GET` cho operation thay đổi state.

**Cookie flags**

- `Secure`: chỉ gửi qua HTTPS.
- `HttpOnly`: JavaScript không đọc được cookie.
- `SameSite`: giảm cross-site request risk.

**Rate limiting**

Áp dụng cho:

- login,
- password reset,
- OTP/MFA,
- public API,
- expensive endpoint.

Rate limit không thay thế authz, nhưng giảm brute force và abuse.

### 4. Secrets và supply chain

Secrets:

- Không commit secret vào git.
- Dùng secret manager hoặc KMS phù hợp.
- Rotate secret.
- Tách secret theo environment.
- Log không được chứa token/password/API key.

Dependencies:

- Pin version hợp lý.
- Scan dependency vulnerability.
- Update định kỳ.
- Kiểm soát package source.
- Với build/deploy, bảo vệ CI/CD token và artifact integrity.

### 5. OWASP Top 10:2025

Theo trang chính thức của OWASP, bản hiện tại là **OWASP Top 10:2025**: <https://owasp.org/Top10/2025/>

| # | Risk | Hướng phòng chống |
|---|------|-------------------|
| A01 | Broken Access Control | deny-by-default, object-level authz, tests |
| A02 | Security Misconfiguration | secure defaults, config review, hardening |
| A03 | Software Supply Chain Failures | dependency scanning, artifact integrity, CI/CD security |
| A04 | Cryptographic Failures | TLS đúng, secret management, password hashing chuyên dụng |
| A05 | Injection | parameterized queries, output encoding, validation |
| A06 | Insecure Design | threat modeling, secure design review |
| A07 | Authentication Failures | MFA, session/token hygiene, rate limit |
| A08 | Software or Data Integrity Failures | signed artifacts, trusted updates, integrity checks |
| A09 | Security Logging and Alerting Failures | audit logs, alerting, incident detection |
| A10 | Mishandling of Exceptional Conditions | fail safe, không lộ lỗi nhạy cảm, xử lý exception nhất quán |

OWASP Top 10 là awareness document, không phải checklist đầy đủ cho mọi hệ thống. Với hệ quan trọng, cần threat modeling, secure code review, pentest, dependency review và incident playbook.

### Checklist security trong system design

- [ ] Ai là caller? Authn bằng gì?
- [ ] Caller được phép làm gì? Authz ở object level chưa?
- [ ] Token/session revoke thế nào?
- [ ] Password hash bằng thuật toán chuyên dụng chưa?
- [ ] API có rate limit cho endpoint nhạy cảm không?
- [ ] Input vào SQL/command/template có parameterized/escaped không?
- [ ] Cookie có `Secure`, `HttpOnly`, `SameSite` phù hợp không?
- [ ] Secret có nằm trong log/git/image không?
- [ ] Dependency/build pipeline có kiểm soát không?
- [ ] Có audit log cho action nhạy cảm không?

### Kết luận

Security tốt là kiểm soát identity, permission, input, secret, dependency và logging theo từng boundary. Đừng chỉ thêm JWT hoặc OAuth rồi coi là xong; phần khó nhất thường là authorization đúng ở resource level và vận hành token/secret/dependency an toàn.

---

[← 17. Fault Tolerance & HA](./17-fault-tolerance-ha.md) | [19. Monitoring & Observability →](./19-monitoring-observability.md)
