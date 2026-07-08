[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 26. Domain-Driven Design (DDD)

> **TL;DR:** DDD giúp team thiết kế phần mềm theo domain thật, không chỉ theo bảng database hoặc framework. Strategic Design tập trung vào bounded context và context map. Tactical Design dùng entity, value object, aggregate, domain event và repository để giữ business rule trong domain model. DDD hữu ích khi domain phức tạp; với CRUD đơn giản, áp dụng quá nhiều pattern DDD có thể làm code nặng không cần thiết.

DDD bắt đầu từ vấn đề giao tiếp:

```
Business nói: "khách hàng đã xác nhận đơn"
Code nói: user.status = 3
DB nói: flag_confirmed = true
```

Khi ngôn ngữ lệch nhau, bug nghiệp vụ dễ xuất hiện. DDD cố đưa ngôn ngữ business vào code.

### Khi nào DDD hữu ích?

Hữu ích khi:

- Domain phức tạp, nhiều rule.
- Cùng một từ có nghĩa khác nhau ở các phòng ban.
- Business rule thay đổi thường xuyên.
- Sai rule gây hậu quả lớn.
- Team dev cần nói chuyện sâu với domain expert.

Không cần quá nặng khi:

- CRUD đơn giản.
- Logic chủ yếu là nhập/xuất dữ liệu.
- Domain ít rule.
- Team nhỏ cần ship nhanh và complexity thấp.

### 1. Ubiquitous Language

Ubiquitous Language là ngôn ngữ chung giữa business và engineering.

Không tốt:

```python
user.status = "inactive"
```

Tốt hơn nếu domain thật sự nói như vậy:

```python
customer.deactivate_account(reason)
```

Tên class/method/event nên phản ánh business concept, không chỉ database column.

### 2. Bounded Context

Bounded Context là ranh giới nơi một model có nghĩa nhất quán.

Ví dụ "Customer":

```
Sales Context:
  Customer = lead/prospect/người có thể mua

Billing Context:
  Customer = payer với invoice/payment method

Support Context:
  Customer = người tạo ticket cần hỗ trợ

Shipping Context:
  Customer = thông tin người nhận hàng/địa chỉ
```

Không nên ép tất cả dùng chung một `Customer` model khổng lồ. Nó sẽ chứa field và rule của mọi context, rồi không ai hiểu hết.

### 3. Context Map

Context map mô tả quan hệ giữa bounded contexts.

| Quan hệ | Nghĩa |
|---------|------|
| **Customer/Supplier** | Upstream cung cấp API/model cho downstream |
| **Conformist** | Downstream chấp nhận model của upstream |
| **Anti-Corruption Layer** | Downstream dịch model upstream sang model riêng |
| **Shared Kernel** | Hai context chia sẻ một phần model nhỏ và được quản lý chặt |
| **Published Language** | Giao tiếp qua contract/schema công khai |

Anti-Corruption Layer hữu ích khi tích hợp legacy hoặc third-party API có model không muốn lan vào domain nội bộ.

### 4. Entity

Entity có identity và vòng đời.

```python
class Order:
    id: OrderId
    status: OrderStatus
    items: list[OrderItem]
```

Hai order có cùng items vẫn là hai entity khác nhau vì identity khác nhau.

### 5. Value Object

Value Object được định nghĩa bởi giá trị, thường immutable.

```python
@dataclass(frozen=True)
class Money:
    amount: Decimal
    currency: str
```

`Money(100, "USD")` bằng một `Money(100, "USD")` khác nếu giá trị giống nhau.

Value Object hợp cho:

- Money,
- Email,
- Address,
- DateRange,
- Quantity.

Nó giúp gom validation và behavior vào đúng chỗ.

### 6. Aggregate

Aggregate là cụm object được thay đổi như một đơn vị nhất quán. Aggregate Root là entry point.

```
Order (Aggregate Root)
  -> OrderItem
  -> ShippingAddress
  -> AppliedDiscount
```

Rule:

- Bên ngoài chỉ gọi method trên aggregate root.
- Aggregate bảo vệ invariant nội bộ.
- Transaction thường commit một aggregate hoặc một số ít aggregate.
- Không để object bên ngoài sửa child entity tùy tiện.

Ví dụ:

```python
class Order:
    def add_item(self, product_id: str, quantity: int, price: Money) -> None:
        if self.status != OrderStatus.DRAFT:
            raise InvalidOperation("Cannot change confirmed order")
        if quantity <= 0:
            raise InvalidOperation("Quantity must be positive")
        self.items.append(OrderItem(product_id, quantity, price))
```

Business rule nằm trong domain, không rải rác ở controller.

### 7. Domain Event

Domain event là sự kiện quan trọng đã xảy ra trong domain.

```python
@dataclass(frozen=True)
class OrderConfirmed:
    order_id: str
    customer_id: str
    confirmed_at: datetime
```

Domain event khác integration event:

| | Domain event | Integration event |
|-|--------------|-------------------|
| Phạm vi | Trong bounded context | Gửi ra ngoài context/service |
| Mục đích | Kích hoạt logic domain/app nội bộ | Tích hợp với hệ khác |
| Payload | Có thể dùng model nội bộ | Nên là contract ổn định |

Không phải domain event nào cũng cần publish ra Kafka. Có thể chỉ dùng trong cùng process để tách logic.

### 8. Repository

Repository cung cấp collection-like interface cho aggregate.

```python
class OrderRepository(Protocol):
    def find_by_id(self, order_id: str) -> Order | None: ...
    def save(self, order: Order) -> None: ...
```

Domain không cần biết PostgreSQL, MongoDB hay ORM cụ thể.

Lưu ý: repository không nên trở thành nơi chứa business logic. Nó là abstraction persistence, không phải domain service.

### 9. Domain Service

Domain service dùng khi logic nghiệp vụ không tự nhiên thuộc về một entity/value object cụ thể.

Ví dụ:

- pricing policy cần nhiều aggregate,
- fraud scoring domain rule,
- currency conversion rule.

Đừng biến mọi helper thành domain service. Nếu behavior thuộc về aggregate, đặt nó trong aggregate.

### Ví dụ E-commerce Context Map

```
Catalog Context
  Product = thông tin hiển thị/bán hàng

Inventory Context
  StockItem = số lượng tồn/kho/vị trí

Ordering Context
  Order = giỏ hàng đã checkout, trạng thái đơn

Payment Context
  Payment = authorization/capture/refund

Shipping Context
  Shipment = kiện hàng/vận chuyển/tracking
```

`Product` trong Catalog không nên tự động là `StockItem` trong Inventory. Chúng có thể chia sẻ `product_id`, nhưng model và rule khác nhau.

### Checklist DDD

- [ ] Domain có đủ phức tạp để cần DDD không?
- [ ] Ubiquitous language đã rõ chưa?
- [ ] Bounded context nào đang bị trộn?
- [ ] Từ nào có nhiều nghĩa ở nhiều context?
- [ ] Aggregate nào bảo vệ invariant nào?
- [ ] Transaction boundary có khớp aggregate không?
- [ ] Domain event nào cần nội bộ, event nào cần publish ra ngoài?
- [ ] Có Anti-Corruption Layer cho legacy/third-party không?

### Kết luận

DDD không phải bộ pattern để làm code "enterprise". Nó là cách giữ model phần mềm khớp với domain. Dùng DDD khi domain phức tạp và ngôn ngữ chung quan trọng; đừng áp dụng máy móc cho CRUD đơn giản.

---

[← 25. Data Architecture](./25-data-architecture.md) | [27. Capacity Planning →](./27-capacity-planning.md)
