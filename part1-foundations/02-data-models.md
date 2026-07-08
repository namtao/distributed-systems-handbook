[← Trang chủ](../README.md) | **Phần I — Nền tảng**

## 2. Dữ liệu được mô hình hóa như thế nào?

> **TL;DR:** Data model là cách bạn tổ chức dữ liệu để phục vụ các query quan trọng nhất. Relational model hợp khi dữ liệu có quan hệ rõ, cần constraint và transaction mạnh. Document model hợp khi dữ liệu thường được đọc/ghi theo từng cụm tự chứa. Graph model hợp khi câu hỏi chính là đi qua nhiều mối quan hệ. Đừng chọn database theo tên công nghệ; hãy chọn theo cách ứng dụng thực sự đọc, ghi và thay đổi dữ liệu.

Data model trả lời 3 câu hỏi:

1. **Dữ liệu được lưu theo hình dạng nào?** Bảng, document JSON, node/edge, key-value...
2. **Query chính là gì?** Đọc một object, join nhiều bảng, tìm đường đi qua quan hệ, aggregate...
3. **Đổi schema và scale sẽ đau ở đâu?** Migration, JOIN, denormalization, shard key, consistency...

Một model không tự nhiên "tốt hơn" model khác. Nó chỉ tốt hơn cho một kiểu truy cập cụ thể.

### So sánh nhanh

| Model | Cách nghĩ | Mạnh nhất khi | Yếu nhất khi |
|------|-----------|---------------|--------------|
| **Relational / SQL** | Dữ liệu là bảng; quan hệ nối bằng foreign key | Cần JOIN, constraint, transaction, query linh hoạt | Scale ngang với nhiều JOIN/transaction xuyên shard |
| **Document / NoSQL** | Dữ liệu là document tự chứa, thường giống JSON | Đọc/ghi cả cụm dữ liệu cùng lúc; schema hay thay đổi | Nhiều quan hệ chéo, nhiều-nhiều, cần constraint nghiêm |
| **Graph** | Dữ liệu là node và edge | Query đi qua nhiều tầng quan hệ: bạn của bạn, recommendation, shortest path | Query dạng báo cáo bảng, aggregate lớn, transaction nghiệp vụ phổ thông |

Ví dụ xuyên suốt: ta cần lưu dữ liệu kiểu LinkedIn/CV:

```
User có:
  - thông tin cá nhân
  - nhiều công việc
  - nhiều kỹ năng
  - quan hệ với công ty, trường học, người khác
```

Cùng một dữ liệu này có thể model theo nhiều cách. Khác biệt nằm ở query nào quan trọng nhất.

### 1. Relational Model (SQL)

**Ý tưởng:** chia dữ liệu thành các bảng. Mỗi bảng lưu một loại entity. Quan hệ giữa entity được biểu diễn bằng foreign key.

```sql
users:     id, name, email
jobs:      id, user_id, company_id, title, start_date, end_date
companies: id, name, industry
skills:    id, name
user_skills: user_id, skill_id
```

Muốn đọc một profile đầy đủ, ta JOIN các bảng:

```sql
SELECT u.name, c.name AS company, j.title, s.name AS skill
FROM users u
LEFT JOIN jobs j ON j.user_id = u.id
LEFT JOIN companies c ON c.id = j.company_id
LEFT JOIN user_skills us ON us.user_id = u.id
LEFT JOIN skills s ON s.id = us.skill_id
WHERE u.id = 1;
```

**SQL hợp khi:**

- Dữ liệu có nhiều quan hệ rõ ràng: user, order, payment, invoice, inventory.
- Cần rule chặt: email unique, payment phải thuộc về order, số tiền không được âm.
- Cần transaction: tạo order, trừ tồn kho, ghi payment phải cùng thành công hoặc cùng rollback.
- Cần query linh hoạt: hôm nay hỏi theo user, mai hỏi theo product, tuần sau aggregate theo region.

**Đánh đổi:**

- Dữ liệu trong code thường là object lồng nhau, nhưng SQL lưu thành bảng phẳng. Đây là **object-relational mismatch**.
- ORM giúp map object sang bảng, nhưng có thể sinh vấn đề như lazy loading, N+1 query, migration phức tạp.
- Khi scale ngang, JOIN hoặc transaction xuyên nhiều shard thường khó hơn so với query theo một key cố định.

Nói ngắn gọn: **SQL đổi sự linh hoạt và tính đúng đắn lấy chi phí JOIN, migration và scale-out phức tạp hơn.**

### 2. Document Model (MongoDB-style)

**Ý tưởng:** lưu dữ liệu theo document tự chứa. Những gì thường đọc cùng nhau được đặt gần nhau.

```json
{
  "_id": 1,
  "name": "Nguyen Nam",
  "email": "nam@example.com",
  "jobs": [
    {"company": "Google", "title": "Engineer"},
    {"company": "Meta", "title": "Senior Engineer"}
  ],
  "skills": ["Python", "Go"]
}
```

Với model này, query `get_user_profile(user_id)` rất tự nhiên: đọc một document là có gần đủ dữ liệu.

**Document hợp khi:**

- Dữ liệu có dạng **cây**: một root object chứa nhiều object con.
- App thường đọc/ghi cả cụm dữ liệu cùng lúc, ví dụ user profile, product catalog, blog post + comments nhỏ.
- Schema thay đổi thường xuyên, không muốn migration đồng loạt ngay từ đầu.
- Query chủ yếu theo document id, tenant id, hoặc một key phân vùng rõ ràng.

**Đánh đổi:**

- JOIN yếu hơn SQL, hoặc phải làm ở application layer.
- Nếu cùng một dữ liệu bị copy vào nhiều document, update dễ lệch nhau.
- Constraint thường yếu hơn; app phải tự giữ dữ liệu sạch.
- Quan hệ nhiều-nhiều sẽ làm document model khó chịu.

Ví dụ vấn đề nhiều-nhiều:

```json
{"name": "Nam", "skills": ["Python", "python", "Python 3"]}
```

Lưu skill dạng text tự do thì search không chính xác. Muốn tìm "user biết cả Python và Go", hoặc muốn gom tất cả biến thể của Python, ta lại cần chuẩn hóa:

```json
// skills collection
{"_id": 1, "name": "Python", "category": "Programming"}

// users collection
{"_id": 1, "name": "Nam", "skill_ids": [1, 3]}
```

Lúc này document model bắt đầu giống relational model: có id, có reference, có join-like logic.

Nói ngắn gọn: **Document model đổi JOIN và constraint lấy locality, schema linh hoạt và query đơn giản theo một cụm dữ liệu.**

### 3. Graph Model (Neo4j-style)

**Ý tưởng:** dữ liệu là node và edge. Entity là node; mối quan hệ là edge.

```
(Nam)-[:WORKED_AT]->(Google)
(Nam)-[:KNOWS]->(Linh)
(Linh)-[:WORKED_AT]->(OpenAI)
(Google)-[:IN_INDUSTRY]->(Search)
```

Query graph mạnh khi câu hỏi chính là đi qua quan hệ:

```cypher
MATCH (me:User {name: 'Nam'})-[:KNOWS*2]->(person)
RETURN DISTINCT person.name
```

Ví dụ trên tìm người cách Nam 2 tầng quan hệ. Với SQL, vẫn làm được, nhưng query nhiều self-join hoặc recursive query sẽ khó đọc và khó tối ưu hơn.

**Graph hợp khi:**

- Mạng xã hội: bạn của bạn, mutual connection.
- Recommendation: người giống bạn cũng mua gì, ứng viên nào gần network này.
- Fraud detection: tài khoản, thiết bị, thẻ, địa chỉ có liên hệ bất thường.
- Bản đồ, dependency graph, permission graph.

**Đánh đổi:**

- Không phải lựa chọn mặc định cho CRUD nghiệp vụ phổ thông.
- Reporting dạng bảng lớn, aggregate theo nhiều chiều thường hợp SQL/OLAP hơn.
- Vận hành và tooling có thể kém phổ biến hơn relational database.

Nói ngắn gọn: **Graph model đổi sự phổ thông của bảng/document lấy khả năng traverse quan hệ rất tự nhiên.**

### Schema-on-write vs Schema-on-read

Đây là một trục so sánh khác, thường đi kèm SQL vs Document.

**Schema-on-write:** database kiểm tra schema khi ghi.

```sql
ALTER TABLE users ADD COLUMN phone VARCHAR(20);
```

Nếu dữ liệu sai kiểu, thiếu constraint, hoặc vi phạm foreign key, database từ chối. Ưu điểm là dữ liệu sạch hơn. Nhược điểm là đổi schema cần migration cẩn thận, nhất là bảng lớn.

**Schema-on-read:** database cho lưu linh hoạt hơn; application xử lý khác biệt khi đọc.

```python
def get_display_name(user):
    if "name" in user:
        return user["name"]
    if "first_name" in user and "last_name" in user:
        return f"{user['first_name']} {user['last_name']}"
    return "Unknown"
```

Ưu điểm là deploy schema mới dễ hơn. Nhược điểm là code phải chịu nhiều version dữ liệu cùng lúc.

### Declarative vs Imperative Queries

SQL là ví dụ điển hình của query declarative: bạn nói **muốn kết quả gì**, không chỉ từng bước làm thế nào.

```sql
SELECT * FROM animals WHERE family = 'Sharks';
```

Database optimizer tự chọn index, join order, execution plan, parallelism. Đây là lý do SQL sống rất lâu: nó tách ý định của người dùng khỏi cách thực thi bên dưới.

Code imperative thì ngược lại:

```javascript
const sharks = [];
for (const animal of animals) {
  if (animal.family === "Sharks") {
    sharks.push(animal);
  }
}
```

Imperative dễ hiểu ở quy mô nhỏ, nhưng database khó tự tối ưu nếu toàn bộ logic nằm trong application code.

### Checklist chọn model

Đừng bắt đầu bằng câu "dùng MongoDB hay PostgreSQL?". Hãy bắt đầu bằng các query thật:

| Câu hỏi | Nếu câu trả lời là có |
|---------|------------------------|
| Dữ liệu có nhiều quan hệ và cần constraint mạnh không? | Nghiêng về SQL |
| Có nhiều transaction cần đúng tuyệt đối không? | Nghiêng về SQL |
| Query chính có phải đọc một cụm dữ liệu theo id không? | Nghiêng về Document hoặc Key-value |
| Dữ liệu có dạng cây, ít quan hệ chéo không? | Nghiêng về Document |
| Query chính là đi qua nhiều tầng quan hệ không? | Nghiêng về Graph |
| Cần search text, ranking, typo tolerance không? | Dùng search engine như Elasticsearch/OpenSearch |
| Cần analytics scan nhiều dữ liệu lịch sử không? | Nghĩ tới OLAP/columnar database |

### Sai lầm thường gặp

**1. Chọn theo trend thay vì query.**
"NoSQL scale tốt hơn" là câu quá chung. Một relational database được index tốt có thể phục vụ workload lớn hơn nhiều so với document database model sai.

**2. Denormalize quá sớm.**
Copy dữ liệu để đọc nhanh hơn là hợp lý, nhưng phải biết update ở đâu, đồng bộ thế nào, và chấp nhận stale data bao lâu.

**3. Nghĩ document database không cần schema.**
Schema vẫn tồn tại, chỉ là nó nằm trong application code, validation, convention, hoặc dữ liệu production. Không quản lý schema thì dữ liệu sẽ bẩn.

**4. Dùng graph cho mọi quan hệ.**
SQL cũng xử lý quan hệ rất tốt. Graph chỉ thật sự sáng khi query cần traverse nhiều bước và cấu trúc quan hệ là trung tâm của bài toán.

### Kết luận

Rule of thumb: **chọn data model theo access pattern quan trọng nhất.**

Nếu 90% request là `get_user_profile(user_id)`, document hoặc key-value có thể rất hợp. Nếu 90% request là lọc, JOIN, aggregate theo nhiều chiều, relational database thường hợp hơn. Nếu câu hỏi quan trọng là "A liên quan tới B qua những đường nào?", graph đáng cân nhắc.

---

[← 1. Ba mục tiêu của mọi hệ thống](./01-system-goals.md) | [3. Storage Engines →](./03-storage-engines.md)
