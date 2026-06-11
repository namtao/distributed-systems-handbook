[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 16. Idempotency & Locking

> **TL;DR:** Idempotency giúp retry an toàn — cùng một logical request chạy nhiều lần không được tạo side effect trùng. Implement bằng idempotency key, lưu trạng thái/kết quả xử lý một cách atomic, và kiểm tra payload không bị đổi khi reuse key. Locking có hai chiến lược: Pessimistic (lock trước, hợp khi conflict cao/correctness quan trọng) và Optimistic (check khi commit, hợp khi ít conflict). Chọn sai chiến lược có thể dẫn đến deadlock, lost update hoặc double charge.

### Idempotency — Tính lặp lại an toàn

Thực hiện cùng một request nhiều lần phải tạo ra **cùng một hiệu ứng** như thực hiện một lần. Response có thể được trả lại từ cache, nhưng side effect như trừ tiền, tạo đơn, gửi email không được lặp lại ngoài ý muốn.

**Tại sao quan trọng:** Mạng có thể lỗi → client retry → nếu không idempotent → đơn hàng trùng, trừ tiền 2 lần.

**Implement:** Gắn **idempotency key** (UUID) vào request. Server lưu key cùng trạng thái xử lý và kết quả → nếu request retry với cùng key, server trả lại kết quả cũ hoặc báo request đang xử lý.

GET, PUT, DELETE mặc định idempotent. POST và PATCH cần xử lý thêm.

Điểm quan trọng: idempotency key phải gắn với **cùng payload**. Nếu client dùng lại key cũ nhưng đổi `amount`, server nên reject thay vì trả kết quả cũ mù quáng.

### Implement Idempotency Key (Python example)

```python
import uuid
import json
import redis

r = redis.Redis()

def process_payment(amount: float, idempotency_key: str):
    result_key = f"idem:result:{idempotency_key}"
    lock_key = f"idem:lock:{idempotency_key}"
    lock_owner = str(uuid.uuid4())

    result = r.get(result_key)
    if result:
        return json.loads(result)  # Return cached result

    # Acquire a short lock so two identical retries cannot both charge.
    acquired = r.set(lock_key, lock_owner, nx=True, ex=60)
    if not acquired:
        raise RuntimeError("request is already being processed; retry later")

    # Process payment
    try:
        transaction_id = str(uuid.uuid4())
        # ... actual payment logic, also pass idempotency_key to payment provider if supported ...

        response = {"transaction_id": transaction_id, "status": "success", "amount": amount}

        # Cache result for 24 hours
        r.setex(result_key, 86400, json.dumps(response))
        return response
    finally:
        release_lock = """
        if redis.call("GET", KEYS[1]) == ARGV[1] then
            return redis.call("DEL", KEYS[1])
        end
        return 0
        """
        r.eval(release_lock, 1, lock_key, lock_owner)
```

Ví dụ trên minh họa ý tưởng, chưa phải implementation hoàn chỉnh cho payment production. Production thường lưu idempotency record trong database cùng transaction với business state, lưu hash của payload, có trạng thái `processing/succeeded/failed`, và có reconciliation nếu process crash sau khi gọi payment provider nhưng trước khi lưu kết quả.

**Flow hoạt động:**
```
Client → POST /payments { amount: 100, idempotency_key: "uuid-abc-123" }
Server → kiểm tra Redis/DB: key "idem:uuid-abc-123" có kết quả chưa?
  ├── Có → trả về kết quả đã lưu (không xử lý lại)
  └── Không → acquire lock/insert record → xử lý payment → lưu kết quả với TTL → trả về
```

### Pessimistic vs Optimistic Locking — Tham khảo [Phần 7](../part2-distributed/07-transactions.md)

| | Pessimistic | Optimistic |
|-|------------|-----------|
| Giả định | Luôn có conflict | Ít conflict |
| Cách | Lock trước khi thao tác | Check khi commit (version number) |
| Performance | Thấp khi concurrency cao | ✅ Cao |
| Risk | Deadlock | Retry khi conflict |
| Dùng khi | Giao dịch tài chính, xung đột thường xảy ra | Đọc nhiều ghi ít |

---

[← 15. API Design](./15-api-design.md) | [17. Fault Tolerance & HA →](./17-fault-tolerance-ha.md)
