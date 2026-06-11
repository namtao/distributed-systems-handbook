[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 30. Real-time Communication

> **TL;DR:** Realtime communication có nhiều mức: polling đơn giản nhưng lãng phí, long polling giảm độ trễ hơn, SSE phù hợp server push một chiều, WebSocket phù hợp hai chiều như chat/collaboration/game. Protocol chỉ giải quyết kênh truyền; message ordering, persistence, ACK, retry, missed message sync và idempotency vẫn phải được thiết kế ở tầng application.

Không phải mọi "realtime" đều cần WebSocket. Hãy hỏi:

- Client có cần gửi liên tục lên server không?
- Server chỉ push updates xuống client thôi có đủ không?
- Delay chấp nhận được là giây hay mili-giây?
- Message có được phép mất không?
- Có cần resume sau reconnect không?

### So sánh nhanh

| Cơ chế | Direction | Hợp khi | Điểm đau |
|--------|-----------|---------|----------|
| **Short polling** | Client hỏi định kỳ | Đơn giản, update thưa | Lãng phí request, latency phụ thuộc interval |
| **Long polling** | Client giữ request chờ data | Cần push giả lập qua HTTP | Quản lý reconnect/timeout |
| **SSE** | Server -> client | Notification, progress, stream text/event | Một chiều |
| **WebSocket** | Hai chiều | Chat, collaboration, game, trading UI | Quản lý connection state/backpressure |
| **Push notification** | Server -> mobile OS -> device | User offline/mobile | Không đảm bảo realtime tuyệt đối, phụ thuộc platform |

### Short polling

Client gọi định kỳ:

```
GET /notifications every 10s
```

Ưu điểm: dễ làm, dễ cache, dùng HTTP bình thường.

Nhược điểm: nhiều request rỗng, delay tối đa gần bằng polling interval.

Hợp khi update không thường xuyên và delay vài giây/chục giây chấp nhận được.

### Long polling

Client gửi request, server giữ mở cho tới khi có data hoặc timeout.

```
Client -> GET /events
Server giữ request
Có event -> trả response
Client reconnect ngay
```

Hợp khi cần server push nhưng chưa muốn WebSocket/SSE hoặc môi trường proxy hạn chế.

### Server-Sent Events (SSE)

SSE là HTTP response dạng `text/event-stream`, server đẩy event xuống client.

```http
GET /events
Accept: text/event-stream
```

```
event: notification
data: {"message":"Order shipped"}
```

**Hợp khi:**

- Server push một chiều.
- Live notification.
- Progress update.
- Streaming text/event.

**Không hợp khi:**

- Client cần gửi realtime liên tục.
- Cần binary frame.
- Cần control protocol hai chiều.

### WebSocket

WebSocket mở connection persistent hai chiều.

```
Client <-> WebSocket Server
```

**Hợp khi:**

- Chat.
- Multiplayer game.
- Collaborative editing.
- Live cursor/presence.
- Trading/market dashboard cần interaction hai chiều.

**Đánh đổi:**

- Server phải giữ connection state.
- Cần heartbeat/ping-pong.
- Cần reconnect/resume.
- Load balancer/proxy timeout phải cấu hình đúng.
- Backpressure khi client đọc chậm.

### Scale WebSocket

Một user đang nối vào một WebSocket server cụ thể.

```
User A -> WS Server 1
User B -> WS Server 2

A gửi B:
WS1 -> message bus/store -> WS2 -> B
```

Các thành phần thường có:

- connection registry: user nào đang ở server nào,
- message bus giữa WS servers,
- persistent store cho message quan trọng,
- heartbeat để phát hiện connection chết,
- reconnect protocol.

Redis Pub/Sub có thể dùng cho prototype hoặc message không cần persistence. Với chat/notification quan trọng, cần store hoặc broker/log có persistence, hoặc database inbox để client sync missed messages.

### Delivery semantics

WebSocket không tự đảm bảo message business đã được lưu hoặc đã đến người nhận.

Với chat quan trọng:

```
1. Client gửi message với client_message_id.
2. Server validate và lưu vào message store.
3. Server gán server_message_id/sequence.
4. Server publish tới recipient connection.
5. Recipient ACK.
6. Nếu reconnect, client sync messages after last_seen_id.
```

Cần:

- message ID,
- idempotency/deduplication,
- persistence trước khi ACK với sender nếu không được mất,
- retry/resync sau reconnect,
- ordering theo conversation nếu cần.

### Presence và typing indicator

Presence/typing thường không cần durability mạnh.

```
heartbeat mỗi N giây
Redis key presence:{user_id} TTL
typing event TTL ngắn
```

Stale vài giây thường chấp nhận được. Đừng dùng cùng guarantee đắt như message persistence cho presence nếu không cần.

### Decision tree

```
Chỉ cần cập nhật thỉnh thoảng?
  -> Short polling

Cần server push nhưng một chiều?
  -> SSE

Cần hai chiều, latency thấp?
  -> WebSocket

Mobile user offline?
  -> Push notification + inbox/sync khi mở app

Message không được mất?
  -> Persistent store + ACK + resync, bất kể protocol nào
```

### Checklist

- [ ] Delay tối đa chấp nhận được là bao nhiêu?
- [ ] Một chiều hay hai chiều?
- [ ] Có cần binary không?
- [ ] Message có được mất không?
- [ ] Có cần ordering theo user/conversation không?
- [ ] Reconnect sync thế nào?
- [ ] Backpressure khi client chậm thế nào?
- [ ] Presence có cần chính xác tuyệt đối không?

### Kết luận

WebSocket không phải câu trả lời mặc định cho realtime. Chọn protocol theo direction, latency và delivery requirement. Với dữ liệu quan trọng, persistence/ACK/resync quan trọng hơn bản thân protocol.

---

[← 29. Rate Limiting](./29-rate-limiting.md) | [31. Distributed Cache & ID Generation →](./31-distributed-cache-ids.md)
