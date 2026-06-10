[← Trang chủ](../README.md) | **Phần V — Topics chuyên sâu & Interview**

## 30. Real-time Communication

> **TL;DR:** Có 4 cơ chế realtime: Short Polling (đơn giản nhưng lãng phí), Long Polling (ít real-time), SSE (server push một chiều, tốt cho streaming), WebSocket (bidirectional, tốt nhất cho chat/game). Scale WebSocket qua Redis Pub/Sub để route message giữa nhiều servers.

### Polling

**Short Polling:** Client hỏi server định kỳ. Đơn giản, lãng phí khi không có data.

**Long Polling:** Client giữ kết nối mở, server reply khi có data, client reconnect ngay sau.

### Server-Sent Events (SSE)

Server đẩy data xuống client qua 1 HTTP connection tồn tại lâu dài. **Chỉ một chiều.**

```
Client: GET /events
Server: Content-Type: text/event-stream
        data: {"type": "notification", "msg": "Order shipped"}
        data: {"type": "ping"}  ← tiếp tục push
```

- Đơn giản, auto-reconnect, native browser support
- Phù hợp: live feed, AI streaming responses, progress updates

### WebSocket

**Bidirectional, persistent connection.**
```
Client → [WS Handshake] → Server → [Connection established]
Client ←→ Server (full-duplex, low latency)
```

- Phù hợp: chat, game multiplayer, live collaboration

### So sánh

| | Short Poll | Long Poll | SSE | WebSocket |
|-|-----------|----------|-----|-----------|
| Direction | Client→Server | Client→Server | Server→Client | Bidirectional |
| Protocol | HTTP | HTTP | HTTP | WS |
| Latency | Cao | Trung bình | Thấp | Thấp nhất |
| Dùng khi | Đơn giản, ít real-time | Cần ít real-time | Push notifications, streaming | Chat, game |

### Scale WebSocket

1 WebSocket = 1 kết nối mở. 1 server xử lý ~100K concurrent connections (max).

**Vấn đề:** User A (server 1) muốn nhắn tin User B (server 2)?

```
[Client A] → [WS Server 1] → [Redis Pub/Sub] → [WS Server 2] → [Client B]
```

Redis Pub/Sub là message bus giữa WS servers → session không cần sticky.

### Decision Tree: Chọn Realtime Protocol

```
Cần bidirectional real-time?
  Yes → WebSocket
  No → Chỉ cần server push?
    Yes → SSE (simpler, auto-reconnect, HTTP/2 friendly)
    No → Cần thỉnh thoảng check?
      Delay < 30s OK → Long Polling
      Delay không quan trọng → Short Polling

Use SSE khi:
- Server push notifications, live updates
- AI streaming responses (ChatGPT dùng SSE)
- News feeds, live scores
- Không cần send từ client sau khi connect

Use WebSocket khi:
- Chat applications
- Real-time collaboration (Google Docs)
- Multiplayer games
- Trading platforms (bi-directional tick data)
```

---

[← 29. Rate Limiting](./29-rate-limiting.md) | [Trang chủ](../README.md) | [31. Distributed Cache & ID Generation →](./31-distributed-cache-ids.md)
