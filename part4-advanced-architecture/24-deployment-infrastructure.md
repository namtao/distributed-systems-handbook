[← Trang chủ](../README.md) | **Phần IV — Kiến trúc nâng cao**

---

## 24. Deployment & Infrastructure

> **TL;DR:** Chọn deployment strategy phù hợp rủi ro chấp nhận được: Blue-Green cho rollback nhanh, Canary cho giảm blast radius, Rolling Update khi không có extra infrastructure. Kubernetes chuẩn hóa container orchestration với pods, deployments, services, ingress — cần cấu hình requests/limits hợp lý để tránh noisy neighbor. GitOps biến Git thành source of truth cho cluster state — rollback bằng git revert. Database migrations phải backward-compatible và chạy như bước deploy được kiểm soát, không để nhiều app pods tự chạy race nhau khi start.

### Deployment Patterns

**Blue-Green:**
```
Traffic: 100% → [Blue (v1)]    [Green (v2)] — idle
Deploy:  test Green
Switch:  Traffic: 0% Blue → 100% Green
```
- Rollback nhanh: switch traffic lại Blue nếu database/schema vẫn compatible
- Cost: chạy 2 environments song song

**Canary:**
```
Traffic: 95% → [v1]    5% → [v2]
Monitor v2: nếu OK → dần dần tăng % cho v2
```
- Giảm risk: chỉ 5% users bị ảnh hưởng nếu có bug
- Cần feature flags, monitoring tốt

**Rolling Update:**
```
[v1][v1][v1][v1] → [v2][v1][v1][v1] → [v2][v2][v1][v1] → [v2][v2][v2][v2]
```
- Không cần extra infrastructure
- Rollback chậm hơn

### Multi-Region Architecture

**Active-Passive:** Primary region xử lý traffic. Secondary region dự phòng, tự động failover khi primary chết.
- RTO: vài phút (failover time)
- Cost: thấp hơn active-active

**Active-Active:** Cả hai region xử lý traffic. Data sync hai chiều.
- RTO: ~0 (không có failover)
- Phức tạp: conflict resolution, data consistency

**Khi nào dùng multi-region:**
- RPO/RTO yêu cầu thấp (không chấp nhận mất data hay downtime)
- Users ở nhiều vùng địa lý → giảm latency
- Compliance/GDPR yêu cầu data locality

### Container & Kubernetes

**Docker:** Đóng gói app + dependencies thành container. "Works on my machine" → "Works everywhere".

**Kubernetes (K8s):**
```
K8s Cluster:
  [Master Node]: API Server, Scheduler, Controller Manager
  [Worker Nodes]: Pod 1 (container), Pod 2 (container), ...
```

**Core concepts:**
- **Pod:** Đơn vị nhỏ nhất, chứa 1+ containers — cùng network namespace, cùng storage
- **Deployment:** Manages pod replicas, rolling updates, rollback
- **Service:** Stable DNS endpoint cho pods (ClusterIP — internal; NodePort — external port; LoadBalancer — cloud LB)
- **Ingress:** HTTP/HTTPS routing rules → services (thường dùng nginx-ingress hoặc Traefik)
- **ConfigMap:** Non-sensitive config (env vars, config files)
- **Secret:** Sensitive data (passwords, tokens) — base64 encoded (KHÔNG phải encrypted — dùng Vault hoặc Sealed Secrets cho production)
- **PersistentVolumeClaim (PVC):** Request storage cho stateful workloads
- **HorizontalPodAutoscaler (HPA):** Tự động scale pods dựa trên CPU/memory/custom metrics

**Resource Requests/Limits — Quan trọng trong production:**
```yaml
resources:
  requests:        # Kubernetes dùng để schedule pod lên node phù hợp
    cpu: "250m"    # 250 millicores = 0.25 CPU
    memory: "256Mi"
  limits:          # Pod bị kill nếu vượt memory limit (OOMKilled)
    cpu: "500m"    # CPU throttled nếu vượt, không bị kill
    memory: "512Mi"
```
→ Không set requests/limits hợp lý → scheduler khó phân bổ tài nguyên, một pod lỗi có thể gây ảnh hưởng pod khác. Với memory, limit giúp chặn pod chiếm quá nhiều RAM nhưng có thể gây OOMKilled; với CPU, limit quá thấp có thể tạo throttling và làm latency xấu. Cần đo workload để đặt số phù hợp.

**Kubernetes Networking:**
```
Pod → Service (ClusterIP) → Pod target (kube-proxy routing)
Client → LoadBalancer → NodePort → Service → Pod
Client → Ingress (L7 routing by URL/host) → Service → Pod
```

### CI/CD Pipeline

```
Code commit → [CI: build + test] → [CD: deploy to staging] → [Manual gate] → [CD: deploy to prod]
```

- **Feature flags:** Deploy code nhưng chưa bật tính năng → decouple deploy và release
- **Infrastructure as Code:** Terraform, Helm — version control cho infrastructure

**GitOps:**
```
Truyền thống: Engineer chạy "kubectl apply" trực tiếp lên cluster
              → Không có audit trail, ai đã apply gì, khi nào?

GitOps:       Git repo = source of truth cho cluster state
              ArgoCD/Flux watch repo → auto-sync vào cluster
              → Mọi thay đổi = pull request → reviewed → merged → auto-deployed
              → Rollback = git revert → auto-applied
```

**Database Migrations trong CI/CD:**
```
Sai: Ứng dụng tự chạy migration khi start → nhiều pods race nhau
Đúng: Migration chạy trong CI/CD step riêng, trước khi deploy

Rule: Migrations phải backward-compatible với version cũ
  → Thêm column: add nullable first → backfill → add NOT NULL sau
  → Xóa column: remove from code first → deploy → remove column sau
  → Rename column: add new column → dual-write → migrate → remove old
```

### Database Backup Strategy

```
RPO = Recovery Point Objective = tối đa bao nhiêu data mất được?
RTO = Recovery Time Objective = tối đa bao lâu để recover?

Strategy phổ biến:
  Full backup: hàng tuần (baseline)
  Incremental backup: hàng ngày (changes từ full backup)
  WAL archiving/binlog: liên tục (point-in-time recovery)

Ví dụ: RPO = 1 giờ
→ WAL archive mỗi giờ → nếu crash: restore latest backup + replay WAL

Test backups thường xuyên! Backup không tested = không có backup.
```

---

[← 23. API Gateway & Service Mesh](./23-api-gateway-service-mesh.md) | [25. Data Architecture →](./25-data-architecture.md)
