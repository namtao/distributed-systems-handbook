[← Trang chủ](../README.md) | **Phần III — System Design**

---

## 16. Idempotency & Locking

> **TL;DR:** Idempotency giúp retry an toàn: một logical request chạy nhiều lần không được tạo side effect trùng. Nó đặc biệt quan trọng cho payment, order, webhook và queue consumer. Locking giúp bảo vệ dữ liệu khi nhiều transaction cạnh tranh: pessimistic locking khóa trước, optimistic locking kiểm tra version lúc ghi. Với distributed lock, lock lease chưa đủ; nếu lock bảo vệ tài nguyên bên ngoài, cần fencing token.

Distributed systems luôn có retry:

- Client timeout rồi gửi lại request.
- Load balancer retry.
- Worker crash rồi process lại message.
- Webhook receiver trả 500, sender retry.

Nếu operation không idempotent, retry có thể tạo lỗi nghiêm trọng.

### 1. Idempotency là gì?

Idempotent nghĩa là gọi cùng một logical operation nhiều lần có cùng hiệu ứng như gọi một lần.

```
POST /payments
idempotency_key = abc
amount = 100

Gọi 1 lần hay 5 lần:
  -> chỉ được charge một lần
  -> các lần sau trả lại kết quả cũ hoặc trạng thái đang xử lý
```

Response có thể khác nhau về status code hoặc metadata, nhưng side effect nghiệp vụ không được lặp.

### 2. Khi nào cần idempotency key?

| Operation | Cần không? | Vì sao |
|-----------|------------|--------|
| `GET /orders/1` | Thường không | Không tạo side effect |
| `PUT /profile` | Thường idempotent theo resource | Replace cùng payload nhiều lần ổn |
| `POST /payments` | Có | Tránh double charge |
| `POST /orders` | Có nếu client có thể retry | Tránh tạo đơn trùng |
| Queue consumer gửi email | Có hoặc dedupe | Tránh gửi trùng quá nhiều |
| Webhook receiver | Có | Sender có thể retry cùng event |

### 3. Idempotency record

Server nên lưu idempotency key cùng:

- Request payload hash.
- Trạng thái: `processing`, `succeeded`, `failed`.
- Kết quả response hoặc business reference.
- Thời gian tạo/expire.
- Owner/user/tenant để tránh key collision giữa khách hàng.

```
idempotency_key: pay_abc
tenant_id: t1
payload_hash: sha256(...)
status: succeeded
resource_id: payment_123
response_body: {...}
expires_at: ...
```

Nếu client dùng lại key với payload khác, server nên reject.

### 4. Flow an toàn hơn cho payment/order

```
1. Client gửi request kèm idempotency key.
2. Server insert idempotency record với unique constraint.
3. Nếu key đã tồn tại:
   - payload hash khác -> reject
   - succeeded -> trả kết quả cũ
   - processing -> trả 409/202 hoặc chờ tùy thiết kế
4. Server xử lý business operation.
5. Server lưu kết quả vào idempotency record.
```

Với operation quan trọng, nên lưu idempotency record trong database transaction cùng business state nếu có thể.

Ví dụ schema đơn giản:

```sql
CREATE TABLE idempotency_keys (
  tenant_id text NOT NULL,
  key text NOT NULL,
  payload_hash text NOT NULL,
  status text NOT NULL,
  response_json jsonb,
  resource_id text,
  created_at timestamptz NOT NULL DEFAULT now(),
  expires_at timestamptz,
  PRIMARY KEY (tenant_id, key)
);
```

### 5. Redis lock chỉ là minh họa

Redis có thể dùng để giảm duplicate concurrent processing, nhưng không nên coi một lock Redis ngắn là đủ cho payment correctness.

Rủi ro:

- Process crash sau khi gọi payment provider nhưng trước khi lưu kết quả.
- Lock hết hạn trong khi request vẫn đang xử lý.
- Redis failover/loss tùy cấu hình.
- Payload khác dùng lại cùng key.

Với payment, nên:

- Gửi idempotency key tới payment provider nếu provider hỗ trợ.
- Lưu state trong database bền.
- Có reconciliation job.
- Thiết kế retry dựa trên trạng thái nghiệp vụ.

### 6. Locking

Locking bảo vệ critical section hoặc invariant khi nhiều transaction cạnh tranh.

| | Pessimistic locking | Optimistic locking |
|-|---------------------|--------------------|
| Giả định | Conflict dễ xảy ra | Conflict hiếm |
| Cách làm | Lock trước khi thao tác | Ghi kèm check version |
| Khi conflict | Request chờ/timeout/deadlock | Một request fail và retry |
| Hợp khi | Correctness quan trọng, conflict cao | Read nhiều write ít |

### Pessimistic locking

Ví dụ SQL:

```sql
BEGIN;

SELECT *
FROM inventory
WHERE product_id = 123
FOR UPDATE;

UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = 123
  AND quantity > 0;

COMMIT;
```

Điểm cần chú ý:

- Transaction phải ngắn.
- Luôn lock theo thứ tự nhất quán để giảm deadlock.
- Có timeout.
- Không gọi external API khi đang giữ lock nếu tránh được.

### Optimistic locking

Thêm version column.

```sql
UPDATE products
SET name = 'New name',
    version = version + 1
WHERE id = 123
  AND version = 7;
```

Nếu affected rows = 0, nghĩa là có người đã update trước. App đọc lại và retry hoặc báo conflict.

Hợp khi:

- Conflict thấp.
- User có thể retry.
- Muốn tránh giữ lock lâu.

### Atomic conditional update

Nhiều bài toán không cần lock explicit nếu dùng update có điều kiện.

```sql
UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = 123
  AND quantity > 0;
```

Nếu affected rows = 1, reserve thành công. Nếu 0, hết hàng.

Đây thường là cách tốt cho decrement một row. Với invariant nhiều row, cần isolation/lock/constraint mạnh hơn.

### Distributed lock và fencing token

Distributed lock qua Redis/ZooKeeper/etcd có thể giúp coordination, nhưng lease có thể hết hạn trong lúc process bị pause.

```
Node A acquire lock -> token 10
Node A pause
Lock expire
Node B acquire lock -> token 11
Node A resume -> cố write với token 10
Storage phải reject token 10
```

Nếu storage không kiểm tra fencing token, stale owner vẫn có thể ghi.

Rule: distributed lock bảo vệ tài nguyên bên ngoài thì tài nguyên đó phải enforce token/version.

### Checklist

- [ ] Operation có thể được retry không?
- [ ] Idempotency key scope theo tenant/user chưa?
- [ ] Có lưu payload hash để phát hiện reuse sai không?
- [ ] Có trạng thái `processing/succeeded/failed` không?
- [ ] Crash giữa external call và lưu kết quả xử lý thế nào?
- [ ] Consumer/webhook có dedupe theo event id không?
- [ ] Lock có timeout không?
- [ ] Có tránh giữ lock khi gọi external dependency không?
- [ ] Distributed lock có fencing token không?

### Kết luận

Idempotency xử lý retry an toàn. Locking xử lý cạnh tranh khi ghi. Hai thứ này thường đi cùng nhau trong payment, order, inventory, webhook và queue consumer. Đừng chỉ thêm lock; hãy xác định side effect nào không được lặp và invariant nào không được phá.

---

[← 15. API Design](./15-api-design.md) | [17. Fault Tolerance & HA →](./17-fault-tolerance-ha.md)
