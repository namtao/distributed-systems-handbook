[← Trang chủ](../README.md) | **Phần I — Nền tảng**

## 2. Dữ liệu được mô hình hóa như thế nào?

> **TL;DR:** Mục này giải thích ba mô hình dữ liệu chính — Relational (SQL), Document (NoSQL), và Graph — mỗi loại phù hợp với một bài toán khác nhau. Relational model mạnh về JOIN và ACID, Document model tối ưu cho dữ liệu dạng cây ít quan hệ chéo, còn Graph model lý tưởng khi dữ liệu chủ yếu là mối quan hệ. Chọn sai data model ngay từ đầu sẽ gây đau đầu khi scale, vì vậy cần hiểu trade-off của từng loại trước khi quyết định.

Data model quyết định bạn có thể làm gì với dữ liệu, và hệ thống có scale được không.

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
**Nhược điểm:** Object-relational mismatch, khó scale horizontal.

**Object-Relational Mismatch:** Code dùng objects/arrays, DB lưu thành bảng phẳng. Cần ORM để convert qua lại → thêm complexity.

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
- **Locality:** Tất cả thông tin của 1 object ở 1 chỗ → read 1 lần thay vì JOIN nhiều bảng
- **Schema flexible:** Thêm field mới không cần migrate
- **Dễ scale horizontal:** Không có JOIN → dễ phân tán

**Nhược điểm:** JOIN yếu, không có safety net schema, khó query nhiều chiều.

> ⚠️ **Khi nào KHÔNG dùng Document Model:**
> - Khi cần nhiều-nhiều relationships thường xuyên
> - Khi cần ACID transactions cross-documents
> - Khi schema cần được enforce nghiêm ngặt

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
→ Document DB không thể thoát khỏi JOIN — chỉ là JOIN được thực hiện ở application layer thay vì DB layer.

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
| Cần scale horizontal cực cao, key-value đơn giản | DynamoDB, Redis |

---

[← Ba mục tiêu của mọi hệ thống](./01-system-goals.md) | [Tiếp theo: Database lưu dữ liệu thế nào bên trong? →](./03-storage-engines.md)
