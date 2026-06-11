[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 32. Object Storage & File Handling

> **TL;DR:** Object Storage (S3/GCS) dùng HTTP API cho media và static files — khác với Block Storage (EBS) cho databases và File Storage (NFS) cho shared filesystems. Dùng Presigned URL để client upload thẳng lên S3, tránh App Server chịu tải. Multipart Upload cho file > 100MB hỗ trợ resume khi mất kết nối.

### Storage Types

| | Object Storage | Block Storage | File Storage |
|-|---------------|--------------|-------------|
| Ví dụ | S3, GCS | EBS, disk | NFS, EFS |
| Access | HTTP API | Low-level I/O | File system |
| Phù hợp | Media, backup, static files | Database, OS | Shared file system |

**Object storage khác filesystem:** object thường được đọc/ghi nguyên object qua key, không phù hợp cho workload update ngẫu nhiên từng block nhỏ như database. Đổi lại, nó rẻ, bền, scale lớn và hợp với media/static assets/backups.

### Upload Architecture

**Presigned URL (cho phép client upload trực tiếp lên S3):**
```
Client → App Server: "Tôi muốn upload file"
App Server → S3: Tạo presigned URL (hết hạn sau 15 phút)
App Server → Client: URL
Client → S3: Upload trực tiếp (bypass App Server)
Client → App Server: "Upload xong, key là: ..."
```
App server không chịu tải upload.

Production cần validate sau upload: file size, content type, virus/malware scan nếu cần, và kiểm tra object key thuộc đúng user/tenant. Presigned URL chỉ nên sống ngắn và giới hạn method/key/size càng chặt càng tốt.

**Multipart Upload (cho file lớn, > 100MB):**
```
5GB file → chia 100 parts × 50MB
Upload 100 parts song song
S3 ghép lại
```
Resume được nếu mất kết nối.

Nhớ cleanup multipart uploads chưa hoàn tất, vì các parts đã upload vẫn có thể bị tính phí lưu trữ.

### Image Processing Pipeline

```
User upload → Presigned URL → S3 raw bucket
                                    ↓ (S3 event trigger)
                              Lambda/Worker
                                    ↓
                         Resize (thumbnail, medium, large)
                         Convert to WebP
                                    ↓
                              S3 processed bucket
                                    ↓
                              CloudFront CDN
                                    ↓
                           User sees optimized image
```

**Tại sao không resize ngay khi upload:**
- Upload nên nhanh → không block user
- Có thể cần nhiều kích thước khác nhau sau này
- Worker có thể retry nếu resize fail

### Security & lifecycle

Checklist tối thiểu:
- Bucket private by default; public access đi qua CDN hoặc signed URL
- Object key không dùng trực tiếp filename user gửi lên
- Validate MIME type bằng nội dung file, không chỉ tin header
- Scan malware nếu file có thể được người khác tải xuống
- Lifecycle policy: raw upload hết hạn? thumbnail giữ bao lâu?
- Versioning hoặc object lock nếu dùng cho audit/backup

Với ảnh/video, thường lưu metadata trong database:

```
files:
  id, owner_id, object_key, status, size, content_type, created_at

status:
  uploaded → scanned → processed → ready
```

Client chỉ nên thấy file khi status đã `ready`, tránh expose file chưa scan hoặc resize lỗi.

---

[← 31. Distributed Cache & ID Generation](./31-distributed-cache-ids.md) | [Trang chủ](../README.md) | [33. Network Fundamentals →](./33-network-fundamentals.md)
