[← Trang chủ](../README.md) | **Phần I — Nền tảng**

## 2. Dữ liệu được mô hình hóa như thế nào?

> **TL;DR:** Mục này giải thích ba mô hình dữ liệu chính — Relational (SQL), Document (NoSQL), và Graph — mỗi loại phù hợp với một bài toán khác nhau. Relational model mạnh về JOIN và ACID, Document model tối ưu cho dữ liệu dạng cây ít quan hệ chéo, còn Graph model lý tưởng khi dữ liệu chủ yếu là mối quan hệ. Chọn sai data model ngay từ đầu sẽ gây đau đầu khi scale, vì vậy cần hiểu trade-off của từng loại trước khi quyết định.

Data model quyết định bạn biểu diễn dữ liệu thế nào, query dữ liệu ra sao, và khi dữ liệu lớn lên thì điểm đau sẽ nằm ở đâu. Không có model nào "tốt nhất" cho mọi bài toán: mỗi model tối ưu cho một kiểu truy cập khác nhau.

### Relational Model (SQL)

**Ý tưởng:** Dữ liệu = bảng + hàng + cột. Bảng kết nối nhau qua foreign keys.

**Ví dụ — CV/LinkedIn:**
```sql
users:  id, name, email
jobs:   id, user_id, company, title   ← user_id là foreign key
skills: id, user_id, skill_name
```

Đọc đầy đủ: dùng JOIN
```sql
SELECT u.name, j.company, s.skill
FROM users u
JOIN jobs   j ON j.user_id = u.id
JOIN skills s ON s.user_id = u.id
WHERE u.id = 1;
```

**Ưu điểm:** JOIN mạnh, ACID transactions, schema chặt, mature ecosystem.
**Nhược điểm:** Object-relational mismatch; scale ngang phức tạp hơn khi dữ liệu có nhiều JOIN/transaction xuyên shard.

**Object-Relational Mismatch:** Code thường dùng objects/arrays, còn database quan hệ lưu thành bảng phẳng. ORM giúp convert qua lại, nhưng cũng thêm complexity: lazy loading, N+1 query, mapping khó hiểu, migration schema.

**Khi SQL hợp:** dữ liệu có quan hệ rõ, cần constraint, cần transaction mạnh, cần query linh hoạt. Ví dụ: đơn hàng, thanh toán, kế toán, inventory.

### Document Model (NoSQL — MongoDB)

**Ý tưởng:** Lưu dữ liệu dưới dạng documents tự chứa (JSON/BSON).

```json
{
  "_id": 1,
  "name": "Nguyen Nam",
  "jobs": [
    {"company": "Google", "title": "Engineer"},
    {"company": "Facebook", "title": "Sr Engineer"}
  ],
  "skills": ["Python", "Go"]
}
```

**Ưu điểm:**
- **Locality:** Tất cả thông tin thường đọc cùng nhau nằm trong 1 document → read 1 lần thay vì JOIN nhiều bảng
- **Schema flexible:** Thêm field mới dễ hơn, không nhất thiết phải migrate toàn bộ ngay
- **Dễ partition hơn trong một số workload:** Nếu query chủ yếu theo document id hoặc tenant id, có thể phân tán theo key khá tự nhiên

**Nhược điểm:** JOIN yếu hoặc phải làm ở application layer, constraint yếu hơn SQL, dễ sinh dữ liệu không đồng nhất nếu app không kiểm soát schema.

> ⚠️ **Khi nào KHÔNG dùng Document Model:**
> - Khi cần nhiều-nhiều relationships thường xuyên
> - Khi cần ACID transactions cross-documents thường xuyên
> - Khi schema cần được enforce nghiêm ngặt

**Câu hỏi quan trọng:** dữ liệu này thường được đọc theo "một cây" hay theo "nhiều quan hệ chéo"?

```
Hợp với document:
User profile → addresses → preferences
Đọc profile thường cần cả cụm này cùng lúc

Không hợp bằng:
User ↔ groups ↔ permissions ↔ projects
Query thường đi qua nhiều quan hệ nhiều-nhiều
```

### Schema-on-write vs Schema-on-read (Chi tiết)

**Schema-on-write (SQL):** Database enforce schema khi ghi — nếu sai format thì từ chối.

Đổi schema = migrate database:
```sql
-- ALTER TABLE trên 10 triệu rows:
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
-- → Có thể mất hàng giờ, lock bảng → downtime!
-- Production scale: phải dùng pt-online-schema-change (Percona) hoặc gh-ost (GitHub)
-- hoặc: thêm nullable column trước → backfill dần → add NOT NULL constraint sau
```

**Schema-on-read (MongoDB):** Không enforce → xử lý trong application:
```python
# Code cũ: user có field "name"
# Code mới: user có "first_name" + "last_name"

def get_display_name(user):
    if "name" in user:              # Handle format cũ
        return user["name"]
    elif "first_name" in user:      # Handle format mới
        return f"{user['first_name']} {user['last_name']}"
    else:
        return "Unknown"
```
→ Không cần downtime để migrate, nhưng code application phức tạp hơn — phải handle nhiều versions.

### Declarative vs Imperative Queries

**Imperative (code từng bước):**
```javascript
// Lọc sharks — tự viết vòng lặp
const sharks = [];
for (const animal of animals) {
    if (animal.family === "Sharks") {
        sharks.push(animal);
    }
}
```

**Declarative (SQL — nói "muốn gì", không nói "làm thế nào"):**
```sql
SELECT * FROM animals WHERE family = 'Sharks';
```

**Tại sao declarative mạnh hơn:**
- DB query optimizer tự tìm execution plan tối ưu (index nào dùng, join order thế nào)
- Nếu DB thêm index mới → query tự động nhanh hơn, không cần sửa code
- Nếu DB parallel execution → query tự tận dụng
- Code ngắn, ít bug, dễ đọc

### Khi Document Model gặp giới hạn

Document model tốt khi dữ liệu là **"cây" (tree)** — 1 document chứa đủ thông tin.

Nhưng khi xuất hiện **quan hệ nhiều-nhiều (many-to-many):**
```json
// Lưu skill dưới dạng free text:
{"name": "Nam", "skills": ["Python", "python", "Python 3"]}
// → "Python" vs "python" vs "Python 3" → search không chính xác
// → Muốn tìm users biết cả Python VÀ Go → join-like query khó

// Giải pháp: normalize (giống SQL)
// Skills collection: {_id: 1, name: "Python", category: "Programming"}
// User: {name: "Nam", skill_ids: [1, 3]}
// → Document model giờ trông giống relational model
```
→ Document DB không làm biến mất nhu cầu JOIN. Nó chỉ chuyển JOIN sang application layer, denormalize dữ liệu, hoặc giới hạn kiểu query bạn có thể chạy hiệu quả.

### Graph Model (Neo4j)

Khi dữ liệu chủ yếu là **mối quan hệ**: mạng xã hội, recommendation, bản đồ.

```cypher
-- Tìm bạn bè của bạn bè (dễ với Cypher, khó với SQL)
MATCH (me)-[:KNOWS*2]->(friends_of_friends)
WHERE me.name = 'Nam'
RETURN DISTINCT friends_of_friends.name
```

### Khi nào chọn gì?

| Tình huống | Chọn |
|-----------|------|
| Dữ liệu có quan hệ phức tạp, cần analytics linh hoạt | SQL |
| Data "cây" ít nested, schema thay đổi thường | Document (MongoDB) |
| Mạng xã hội, recommendation, shortest path | Graph (Neo4j) |
| Full-text search | Elasticsearch |
| Key-value access rất lớn, query theo key rõ ràng | DynamoDB, Redis |

**Rule of thumb:** chọn data model theo query quan trọng nhất, không chọn theo tên công nghệ. Nếu 90% request là `get_user_profile(user_id)`, document/key-value có thể hợp. Nếu 90% request là "lọc, JOIN, aggregate theo nhiều chiều", relational hoặc analytical database thường hợp hơn.

---

[← Ba mục tiêu của mọi hệ thống](./01-system-goals.md) | [Tiếp theo: Database lưu dữ liệu thế nào bên trong? →](./03-storage-engines.md)
