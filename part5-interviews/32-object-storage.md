[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 32. Object Storage & File Handling

> **TL;DR:** Object Storage (S3/GCS) dùng HTTP API cho media và static files — khác với Block Storage (EBS) cho databases và File Storage (NFS) cho shared filesystems. Dùng Presigned URL để client upload thẳng lên S3, tránh App Server chịu tải. Multipart Upload cho file > 100MB hỗ trợ resume khi mất kết nối.

### Storage Types

| | Object Storage | Block Storage | File Storage |
|-|---------------|--------------|-------------|
| Ví dụ | S3, GCS | EBS, disk | NFS, EFS |
| Access | HTTP API | Low-level I/O | File system |
| Phù hợp | Media, backup, static files | Database, OS | Shared file system |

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

**Multipart Upload (cho file lớn, > 100MB):**
```
5GB file → chia 100 parts × 50MB
Upload 100 parts song song
S3 ghép lại
```
Resume được nếu mất kết nối.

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

---

[← 31. Distributed Cache & ID Generation](./31-distributed-cache-ids.md) | [Trang chủ](../README.md) | [33. Network Fundamentals →](./33-network-fundamentals.md)
