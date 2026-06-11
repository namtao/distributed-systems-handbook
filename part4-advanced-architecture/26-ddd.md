[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 26. Domain-Driven Design (DDD)

> **TL;DR:** DDD giải quyết vấn đề khi code và business nói "ngôn ngữ khác nhau" dẫn đến miscommunication và bugs. Strategic Design xác định Bounded Contexts — ranh giới mà một model có ý nghĩa nhất quán (cùng từ "Customer" nhưng mỗi context có nghĩa khác). Tactical Design cung cấp building blocks: Entity (có identity), Value Object (immutable, không có identity), Aggregate (nhóm nhất quán với một Root), Domain Events (sự kiện quan trọng trong domain), và Repository (tách domain khỏi persistence). Ubiquitous Language đảm bảo code phản ánh đúng ngôn ngữ business.

### Tại sao DDD?

Khi hệ thống phức tạp, code và business dần "nói ngôn ngữ khác nhau" → miscommunication → bugs.

DDD: Dùng **cùng một ngôn ngữ** trong code và business conversation.

### Strategic Design (cấp độ kiến trúc)

**Bounded Context:** Ranh giới rõ ràng, trong đó một model có ý nghĩa nhất quán.
```
Sales Context:         "Customer" = người mua tiềm năng
Support Context:       "Customer" = người đã mua + có vấn đề cần hỗ trợ
Shipping Context:      "Customer" = địa chỉ nhận hàng
```
"Customer" trong 3 contexts có nghĩa khác nhau → **không được share** cùng một model!

**Context Map — Quan hệ giữa contexts:**

| Quan hệ | Mô tả |
|---------|-------|
| Shared Kernel | Hai team dùng chung một phần model |
| Customer-Supplier | Upstream cung cấp API, downstream tiêu thụ |
| Anti-Corruption Layer | Tạo lớp translation để cô lập legacy system |

### Tactical Design (code level)

**Entity:** Object có identity duy nhất, tồn tại qua thời gian.
```python
class Order:
    id: OrderId      # Identity — 2 orders với cùng items vẫn là 2 objects khác nhau
    status: OrderStatus
    items: List[OrderItem]
```

**Value Object:** Không có identity — được định nghĩa bởi giá trị. Immutable.
```python
class Money:
    amount: Decimal
    currency: str
    # Không có ID — Money(100, "VND") == Money(100, "VND")
```

**Aggregate:** Nhóm Entity + Value Object, xử lý như 1 đơn vị nhất quán. **Aggregate Root** là entry point duy nhất.
```
Order (Aggregate Root)
  ├── OrderItem (Entity)
  └── ShippingAddress (Value Object)

# Rule: Chỉ tương tác qua Order, không gọi OrderItem trực tiếp
```

**Ubiquitous Language:** Code phải phản ánh business language.
```python
# Sai — technical language
userRecord.status = "INACTIVE"

# Đúng — domain language  
customer.deactivateAccount()  # developer và BA đều hiểu
```

### Domain Events

Events phát sinh từ trong domain (khác với integration events gửi ra ngoài):

```python
@dataclass
class OrderConfirmed:
    order_id: str
    customer_id: str
    total_amount: Decimal
    confirmed_at: datetime
    items: List[OrderItem]

class Order:
    def confirm(self, confirmed_at: datetime) -> List[DomainEvent]:
        if self.status != OrderStatus.PENDING:
            raise InvalidOperationError("Only pending orders can be confirmed")
        self.status = OrderStatus.CONFIRMED
        return [OrderConfirmed(
            order_id=self.id,
            customer_id=self.customer_id,
            total_amount=self.total_amount(),
            confirmed_at=confirmed_at,
            items=self.items
        )]
```

Domain events được raise bên trong domain → Application layer lắng nghe và dispatch. Thời gian hiện tại nên được truyền từ application layer/clock abstraction vào domain thay vì gọi `datetime.now()` trực tiếp, để test dễ và tránh phụ thuộc hạ tầng trong domain model.

### Repository Pattern

Tách biệt domain logic khỏi persistence:

```python
class OrderRepository(ABC):
    @abstractmethod
    def find_by_id(self, order_id: str) -> Optional[Order]: ...
    
    @abstractmethod
    def save(self, order: Order) -> None: ...

# Implementation (infrastructure layer):
class PostgresOrderRepository(OrderRepository):
    def find_by_id(self, order_id: str) -> Optional[Order]:
        row = self.db.query("SELECT * FROM orders WHERE id = %s", order_id)
        return self._map_to_order(row) if row else None
```

Domain không biết PostgreSQL tồn tại. Test dễ dàng với InMemoryOrderRepository.

### Ví dụ thực tế — E-commerce Domain Map

```
[Sales BC]          [Inventory BC]       [Shipping BC]
Product (catalog)   Product (stock item) Product (physical item)
Customer (lead)     ─────────────────    Customer (delivery address)
Order               StockReservation     Shipment
                    
[Payment BC]        [Support BC]
Customer (payer)    Customer (ticket raiser)
Transaction         Ticket
Invoice             
```

Anti-Corruption Layer ví dụ:
```python
# Shipping BC muốn dùng "Customer" từ Sales BC
# Nhưng Sales BC có nhiều fields không liên quan

class ShippingCustomerAdapter:  # ACL
    def from_sales_customer(self, sales_customer: SalesCustomer) -> ShippingAddress:
        return ShippingAddress(
            name=sales_customer.full_name,
            street=sales_customer.primary_address.street,
            city=sales_customer.primary_address.city,
            # Bỏ qua credit_limit, lead_source, purchase_history...
        )
```

---

[← 25. Data Architecture](./25-data-architecture.md) | [27. Capacity Planning →](./27-capacity-planning.md)
