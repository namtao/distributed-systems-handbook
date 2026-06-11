[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 18. Bảo mật & Phân quyền

> **TL;DR:** Bảo mật cần được thiết kế từ đầu, không phải thêm vào sau. Authentication xác minh danh tính (ai đang gọi?), Authorization xác minh quyền (họ được làm gì?). JWT rất phổ biến nhưng có nhiều pitfall nguy hiểm. SQL Injection vẫn là lỗi phổ biến và nghiêm trọng dù đã có giải pháp rõ ràng là parameterized queries. OWASP Top 10 là danh sách tham chiếu chuẩn để review bảo mật hệ thống.

### Authentication (Xác thực danh tính)

**Password Storage:** Không bao giờ lưu raw password hoặc tự hash bằng SHA/MD5. Dùng password hashing chuyên dụng như Argon2id, bcrypt hoặc PBKDF2 với salt ngẫu nhiên và cost factor phù hợp.

**Session-based:** Server tạo session, lưu trên server (stateful). Dễ revoke khi logout.

**JWT (JSON Web Token):** Token tự chứa, ký số, stateless. Khó revoke trước hạn.

**OAuth2:** Framework ủy quyền cho phép app truy cập tài nguyên thay mặt user mà không cần biết password của user.

**OpenID Connect (OIDC):** Lớp authentication xây trên OAuth2, dùng cho "Login with Google/Facebook". Nói ngắn gọn: OAuth2 trả lời "app này được quyền làm gì?", OIDC trả lời thêm "user này là ai?".

**MFA:** Kết hợp ≥2 yếu tố: password + OTP/hardware key.

### Authorization (Phân quyền)

**RBAC (Role-Based):** User có roles, roles có permissions.
```
User → Role (Admin/Editor/Viewer) → Permissions (read/write/delete)
```

**ABAC (Attribute-Based):** Quyết định dựa trên attributes của user, resource, và context.
```
User(dept=HR) CAN access Resource(type=employee_data) IF time IS working_hours
```

### Bảo mật API

**Chống XSS:** Escape/encode mọi user input khi hiển thị HTML. Dùng Content Security Policy.

**Chống CSRF:** CSRF token trong form, cookie `SameSite=Lax/Strict`, và không dùng GET cho thao tác thay đổi dữ liệu.

**Cookie flags quan trọng:**
- `Secure`: chỉ gửi qua HTTPS
- `HttpOnly`: chặn JavaScript đọc (ngăn XSS đánh cắp session)
- `SameSite=Lax` hoặc `Strict`: giảm rủi ro gửi cookie cross-site; chọn `Strict` có thể ảnh hưởng UX login/redirect

**Rate Limiting:** Bảo vệ khỏi brute force, DDoS. Chi tiết ở [Phần 29](../part5-interviews/29-rate-limiting.md).

**SQL Injection — Lỗi phổ biến và nghiêm trọng:**
```python
# ❌ NGUY HIỂM — user nhập vào: ' OR '1'='1
query = f"SELECT * FROM users WHERE name = '{user_input}'"
# → "SELECT * FROM users WHERE name = '' OR '1'='1'"
# → Trả về TẤT CẢ users!

# ✅ ĐÚNG — dùng parameterized queries
cursor.execute("SELECT * FROM users WHERE name = %s", (user_input,))
```

**JWT Security Pitfalls:**
```
Vấn đề 1: Lưu JWT trong localStorage
→ Dễ bị XSS steal → dùng httpOnly cookie thay thế

Vấn đề 2: Không validate JWT đúng cách
→ alg=none attack: tắt signature verification
→ ALWAYS specify expected algorithm explicitly

Vấn đề 3: Access token sống quá lâu
→ Nếu bị steal → attacker có 7 ngày
→ Access token: 15 phút; Refresh token: 7 ngày (revocable)

Vấn đề 4: Sensitive data trong payload
→ JWT payload không mã hóa, chỉ base64 encode
→ Bất kỳ ai có token đều đọc được payload
→ Không lưu password, credit card, PII trong JWT
```

### OWASP Top 10 — Quick Reference

| # | Vulnerability | Phòng chống |
|---|--------------|-------------|
| 1 | Broken Access Control | RBAC/ABAC đúng cách, deny-by-default |
| 2 | Cryptographic Failures | TLS đúng cấu hình, secret management, password hashing chuyên dụng |
| 3 | Injection (SQL, XSS) | Parameterized queries, input validation |
| 4 | Insecure Design | Threat modeling, security by design |
| 5 | Security Misconfiguration | IaC, config audit, disable defaults |
| 6 | Vulnerable Components | Dependency scanning (Snyk, Dependabot) |
| 7 | Auth Failures | MFA, strong password policy, rate limit login |
| 8 | Software Integrity Failures | Verify dependencies (checksums, signatures) |
| 9 | Logging Failures | Log all auth events, centralize logs |
| 10 | SSRF | Validate URLs, block internal IPs |

---

[← 17. Fault Tolerance & HA](./17-fault-tolerance-ha.md) | [19. Monitoring & Observability →](./19-monitoring-observability.md)
