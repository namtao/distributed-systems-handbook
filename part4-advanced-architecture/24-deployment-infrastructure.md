[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 24. Deployment & Infrastructure

> **TL;DR:** Deployment strategy quyết định blast radius và rollback: rolling update đơn giản, blue-green rollback nhanh nhưng tốn tài nguyên, canary giảm rủi ro nếu monitoring tốt. Kubernetes chuẩn hóa container orchestration nhưng cần requests/limits, probes và rollout config đúng. GitOps dùng Git làm source of truth cho cluster state. Database migration phải backward-compatible và được triển khai theo nhiều bước, không để nhiều app instance tự chạy migration cạnh tranh khi start.

Infrastructure tốt không chỉ là "chạy được". Nó phải:

- deploy lặp lại được,
- rollback được,
- quan sát được,
- chịu lỗi được,
- có backup/restore thật,
- có audit trail.

### 1. Deployment patterns

| Pattern | Cách làm | Hợp khi | Đánh đổi |
|---------|----------|---------|----------|
| **Rolling update** | Thay instance từng phần | Mặc định phổ biến | Rollback không tức thì, version cũ/mới cùng tồn tại |
| **Blue-green** | Chạy hai environment, switch traffic | Cần rollback nhanh | Tốn tài nguyên, DB schema phải compatible |
| **Canary** | Cho một phần nhỏ traffic vào version mới | Muốn giảm blast radius | Cần metrics/alert tốt |
| **Feature flag** | Deploy code trước, bật tính năng sau | Tách deploy khỏi release | Flag lifecycle phải quản lý |

### Rolling update

```
[v1][v1][v1][v1]
[v2][v1][v1][v1]
[v2][v2][v1][v1]
[v2][v2][v2][v2]
```

Trong rolling update, version cũ và mới chạy song song. Vì vậy API, schema và message format phải backward/forward compatible trong giai đoạn deploy.

### Blue-green

```
Blue:  live v1
Green: idle v2

Deploy/test Green
Switch traffic Blue -> Green
Rollback = switch lại Blue
```

Rollback nhanh chỉ đúng nếu database/schema và external side effects vẫn tương thích. Nếu v2 đã chạy migration phá v1, switch traffic lại Blue có thể không rollback được.

### Canary

```
1% traffic -> v2
5% traffic -> v2
25% traffic -> v2
100% traffic -> v2
```

Canary cần:

- metric theo version,
- error budget/abort condition,
- tự động hoặc thủ công tăng traffic,
- rollback rõ.

Không có observability tốt thì canary chỉ là rolling update chậm hơn.

### 2. Kubernetes concepts

| Thành phần | Nghĩa |
|------------|------|
| **Pod** | Đơn vị chạy container, chia sẻ network/storage namespace |
| **Deployment** | Quản lý replicas và rollout cho stateless app |
| **StatefulSet** | Quản lý workload stateful cần identity ổn định |
| **Service** | Endpoint ổn định cho một nhóm pod |
| **Ingress/Gateway** | HTTP routing từ ngoài vào service |
| **ConfigMap** | Config không nhạy cảm |
| **Secret** | Dữ liệu nhạy cảm được Kubernetes quản lý; cần cấu hình bảo vệ phù hợp |
| **HPA** | Scale pod theo metric |
| **PVC** | Yêu cầu persistent storage |

Kubernetes Secret không nên bị hiểu là "đã an toàn tuyệt đối". Secret được base64 encode khi manifest hiển thị; việc mã hóa at rest, RBAC, audit, external secret manager phụ thuộc cấu hình cluster.

### Probes

| Probe | Dùng để |
|-------|---------|
| **Liveness** | Process kẹt/chết thì restart |
| **Readiness** | Pod đã sẵn sàng nhận traffic chưa |
| **Startup** | App start chậm, tránh liveness kill quá sớm |

Readiness rất quan trọng trong rollout. Pod sống nhưng chưa connect DB/cache hoặc chưa warm up thì không nên nhận traffic.

### Requests và limits

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

Requests giúp scheduler đặt pod lên node phù hợp. Limits giới hạn tài nguyên pod được dùng.

Lưu ý:

- Memory vượt limit thường dẫn tới OOM kill.
- CPU limit có thể gây throttling và làm latency xấu.
- Requests quá thấp làm node bị overcommit.
- Requests quá cao làm lãng phí capacity.

Đặt số bằng đo đạc workload, không copy từ template.

### 3. CI/CD

Pipeline cơ bản:

```
Commit
  -> build
  -> test
  -> security/dependency checks
  -> build image/artifact
  -> deploy staging
  -> approval/automated gate
  -> deploy production
  -> post-deploy verification
```

Điểm quan trọng:

- Artifact immutable.
- Config tách khỏi code.
- Rollback plan rõ.
- Migration plan rõ.
- Observability gắn với release version.

### 4. GitOps

GitOps dùng Git làm source of truth cho desired state.

```
Pull request thay đổi manifest/Helm/Kustomize
Merge vào main
Argo CD/Flux sync cluster về state trong Git
Rollback = git revert
```

Ưu điểm:

- Audit trail.
- Review trước khi apply.
- Drift detection.
- Rollback rõ.

Đánh đổi:

- Secret management cần tích hợp đúng.
- Emergency change ngoài Git phải reconcile.
- Team cần kỷ luật repository/environment.

### 5. Database migrations

Migration nguy hiểm vì app version cũ/mới có thể chạy song song.

Quy tắc expand/contract:

```
1. Expand: thêm schema backward-compatible
2. Deploy code đọc/ghi được cả cũ và mới
3. Backfill dữ liệu
4. Switch read/write sang schema mới
5. Contract: xóa schema cũ sau khi chắc chắn không còn dùng
```

Ví dụ rename column:

```
Không làm ngay:
  RENAME COLUMN name TO full_name

An toàn hơn:
  add full_name nullable
  deploy dual-write name + full_name
  backfill full_name
  deploy read full_name
  ngừng dùng name
  sau một thời gian mới drop name
```

Không nên để nhiều pod app tự chạy migration khi start nếu migration không được lock/điều phối rõ. Tốt hơn là chạy migration như một bước deploy được kiểm soát.

### 6. Backup và restore

Backup chưa test restore thì chưa thể tin.

Khái niệm:

| Khái niệm | Nghĩa |
|-----------|------|
| **RPO** | Mất tối đa bao nhiêu dữ liệu |
| **RTO** | Phục hồi trong bao lâu |
| **PITR** | Point-in-time recovery |

Chiến lược thường gồm:

- full backup,
- incremental/differential backup,
- WAL/binlog archiving cho PITR,
- backup encryption,
- retention policy,
- restore drill định kỳ.

Phải test:

- restore ra environment riêng,
- data có đọc được không,
- app có chạy được không,
- thời gian restore có đạt RTO không.

### 7. Multi-region

| Mô hình | Hợp khi | Đánh đổi |
|---------|---------|----------|
| **Active-passive** | DR, failover sang region dự phòng | RTO phụ thuộc failover, region phụ có thể lạnh |
| **Active-active** | User toàn cầu, latency thấp, availability cao | Conflict, consistency, routing phức tạp |
| **Read replicas multi-region** | Đọc gần user | Stale read, write vẫn về primary |

Multi-region không chỉ là bật thêm region. Cần data replication, DNS/traffic routing, failover test, compliance/data residency và runbook.

### Checklist

- [ ] Deployment có rollback thật không?
- [ ] Version cũ/mới có chạy song song an toàn không?
- [ ] Canary có abort condition dựa trên metric user không?
- [ ] Probes có phân biệt liveness/readiness/startup không?
- [ ] Requests/limits dựa trên đo đạc chưa?
- [ ] Migration có backward-compatible không?
- [ ] Backup restore đã test chưa?
- [ ] Secret có được quản lý và audit đúng không?
- [ ] Multi-region failover đã diễn tập chưa?

### Kết luận

Deployment tốt giảm rủi ro thay đổi. Infrastructure tốt làm trạng thái hệ thống có thể tái tạo, quan sát và phục hồi. Phần khó không phải viết YAML, mà là đảm bảo rollout, migration, rollback và restore đều hoạt động khi có sự cố thật.

---

[← 23. API Gateway & Service Mesh](./23-api-gateway-service-mesh.md) | [25. Data Architecture →](./25-data-architecture.md)
