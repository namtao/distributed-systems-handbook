[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 32. Object Storage & File Handling

> **TL;DR:** Object storage như S3/GCS/Azure Blob phù hợp cho media, backup, static assets và file lớn. Nó khác block storage cho database/disk và file storage cho shared filesystem. Presigned URL giúp client upload trực tiếp lên object storage, giảm tải app server. File upload production cần validate size/type, scan malware nếu file được chia sẻ, xử lý trạng thái `uploaded -> scanned -> processed -> ready`, và dùng CDN/signed URL để serve an toàn.

### 1. Storage types

| | Object Storage | Block Storage | File Storage |
|-|----------------|---------------|--------------|
| Access | HTTP/API theo object key | Block device | Filesystem path |
| Ví dụ | S3, GCS, Azure Blob | EBS, persistent disk | NFS, EFS, SMB |
| Hợp khi | media, backup, static file, data lake | database, OS disk | shared filesystem |
| Không hợp khi | random update từng block nhỏ | share file nhiều host trực tiếp | object-scale/data lake lớn |

Object storage thường đọc/ghi theo object, không tối ưu cho database update random từng page. Đổi lại, nó scale lớn, durability cao và chi phí/GB thường tốt cho file/blob.

### 2. Upload qua app server vs presigned URL

Không tốt cho file lớn:

```
Client -> App Server -> Object Storage
```

App server chịu bandwidth và timeout upload.

Tốt hơn:

```
1. Client -> App Server: xin upload
2. App Server tạo upload URL ngắn hạn cho đúng key/policy
3. Client -> Object Storage: upload trực tiếp
4. Client -> App Server: báo upload hoàn tất
5. Backend validate/scan/process
```

### Presigned URL cần giới hạn

Presigned URL nên:

- sống ngắn,
- giới hạn method (`PUT`/`POST`),
- giới hạn object key/prefix theo user/tenant,
- giới hạn size/content-type nếu nền tảng hỗ trợ policy,
- không cho ghi đè object của user khác,
- không dùng filename user làm key trực tiếp.

Object key nên do server tạo:

```
uploads/{tenant_id}/{user_id}/{uuid}
```

### 3. Multipart upload

Multipart upload chia file lớn thành nhiều part để upload song song/resume.

```
file lớn
  -> part 1
  -> part 2
  -> part 3
  -> complete multipart upload
```

Hợp khi file lớn hoặc network không ổn định. Với object storage cụ thể, giới hạn part size, số part và ngưỡng bắt buộc dùng multipart phải xem tài liệu vendor đang dùng.

Cần lifecycle rule để cleanup multipart upload chưa hoàn tất, vì uploaded parts có thể vẫn tính phí lưu trữ.

### 4. Processing pipeline

```
Client upload raw object
  -> object created event
  -> scan/validate worker
  -> image/video processor
  -> processed bucket/prefix
  -> CDN
  -> user download/view
```

Ví dụ image:

- validate magic bytes/MIME,
- scan malware nếu file có thể chia sẻ/tải xuống,
- resize thumbnail/medium/large,
- strip metadata nếu cần privacy,
- convert format nếu phù hợp,
- mark file `ready`.

Không nên expose file cho user khác trước khi scan/validation xong.

### 5. File metadata

Lưu metadata trong database:

```text
files:
  id
  owner_id
  object_key
  status
  size_bytes
  content_type
  checksum
  created_at
  processed_at
```

Status:

```text
created -> uploaded -> scanned -> processed -> ready
                       \-> rejected
                       \-> failed
```

Database lưu metadata và permission; object storage lưu bytes.

### 6. Download/serve

Các cách serve:

- Public CDN cho asset public.
- Signed URL/signed cookie cho file private.
- App server proxy chỉ khi cần kiểm soát chặt hoặc file nhỏ.
- Range request cho video/download resume nếu client cần.

Với file private, không để bucket public. Cho user lấy signed URL sau khi authz.

### 7. Security checklist

- [ ] Bucket private by default.
- [ ] Public access chỉ qua CDN/signed URL khi cần.
- [ ] Object key do server tạo, không tin filename.
- [ ] Validate size và content type bằng nội dung, không chỉ header.
- [ ] Malware scan nếu file được chia sẻ/tải xuống.
- [ ] Metadata/EXIF xử lý theo privacy requirement.
- [ ] Lifecycle policy cho raw/temp/multipart.
- [ ] Encryption at rest/in transit theo policy.
- [ ] Access log/audit cho file nhạy cảm.

### 8. Lifecycle và cost

Object storage dễ phình chi phí nếu không có lifecycle.

Policy thường gặp:

- raw upload chưa confirm -> xóa sau vài giờ/ngày,
- processed thumbnails -> giữ cùng file chính,
- backup -> chuyển storage class lạnh sau N ngày,
- logs -> retention theo compliance,
- multipart incomplete -> abort tự động.

### Kết luận

Object storage nên là nơi lưu bytes; database giữ metadata, ownership và trạng thái xử lý. Upload/download an toàn cần presigned URL giới hạn, validation, scan, status machine và lifecycle policy.

---

[← 31. Distributed Cache & ID Generation](./31-distributed-cache-ids.md) | [33. Network Fundamentals →](./33-network-fundamentals.md)
