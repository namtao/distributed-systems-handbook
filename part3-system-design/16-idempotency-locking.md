[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 16. Idempotency & Locking

> **TL;DR:** Idempotency đảm bảo retry an toàn — thực hiện cùng request nhiều lần cho kết quả như một lần. Implement bằng cách gắn idempotency key (UUID) vào request và cache kết quả trên server. Locking có hai chiến lược: Pessimistic (lock trước, an toàn hơn, dùng cho giao dịch tài chính) và Optimistic (check khi commit, hiệu năng cao hơn, dùng khi ít conflict). Chọn sai chiến lược có thể dẫn đến deadlock hoặc lost update.

### Idempotency — Tính bất biến

Thực hiện cùng request nhiều lần = thực hiện 1 lần.

**Tại sao quan trọng:** Mạng có thể lỗi → client retry → nếu không idempotent → đơn hàng trùng, trừ tiền 2 lần.

**Implement:** Gắn **idempotency key** (UUID) vào request. Server lưu key đã xử lý → trả kết quả cũ nếu key trùng.

GET, PUT, DELETE mặc định idempotent. POST và PATCH cần xử lý thêm.

### Implement Idempotency Key (Python example)

```python
import uuid
import json
import redis

r = redis.Redis()

def process_payment(amount: float, idempotency_key: str):
    # Check if already processed
    result = r.get(f"idem:{idempotency_key}")
    if result:
        return json.loads(result)  # Return cached result

    # Process payment
    transaction_id = str(uuid.uuid4())
    # ... actual payment logic ...

    response = {"transaction_id": transaction_id, "status": "success", "amount": amount}

    # Cache result for 24 hours
    r.setex(f"idem:{idempotency_key}", 86400, json.dumps(response))
    return response
```

**Flow hoạt động:**
```
Client → POST /payments { amount: 100, idempotency_key: "uuid-abc-123" }
Server → kiểm tra Redis: key "idem:uuid-abc-123" có không?
  ├── Có → trả về kết quả đã lưu (không xử lý lại)
  └── Không → xử lý payment → lưu kết quả vào Redis với TTL 24h → trả về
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
