# 03 — Realtime Communication: Polling vs SSE vs WebSocket

## Sơ đồ so sánh 3 mô hình kết nối

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: Short / Long Polling
    C->>S: GET /updates (lặp lại)
    S-->>C: Trả data hoặc rỗng
    Note over C,S: Server-Sent Events (SSE - 1 chiều)
    C->>S: GET /stream (HTTP giữ mở)
    S-->>C: event: token 1
    S-->>C: event: token 2
    Note over C,S: WebSocket (2 chiều full-duplex)
    C->>S: HTTP Upgrade → WS
    C->>S: gửi tin nhắn
    S-->>C: đẩy tin nhắn tức thời
```

## Bảng chọn đúng công nghệ

| Tiêu chí | Polling / Long Polling | **SSE (Server-Sent Events)** | **WebSocket** |
|---|---|---|---|
| Chiều dữ liệu | Client kéo (Pull) | **Server → Client (1 chiều)** | **2 chiều (Full-duplex)** |
| Giao thức nền | HTTP thường | HTTP thường (dễ qua proxy/CDN/HTTP2) | TCP Upgrade riêng (`ws://`/`wss://`) |
| Tự kết nối lại | Tự làm trong app | **Có sẵn trong `EventSource`** (`Last-Event-ID`) | Tự viết reconnect + heartbeat + backoff |
| Ví dụ phù hợp | Job status cập nhật chậm | **Chat AI streaming token**, bảng giá, thông báo đẩy | Game thời gian thực, chat nhóm tần suất cao, collaborative editing |

## Vì sao ứng dụng Chat AI thường chọn SSE thay vì WebSocket?

1. Người dùng gửi câu hỏi qua `POST /messages` (tận dụng đầy đủ auth, middleware, retry, logging HTTP chuẩn).
2. AI chỉ cần **stream token một chiều** từ server về trình duyệt → SSE giải quyết gọn gàng mà không phải gánh complexity của state/heartbeat WebSocket.
3. Khi kết nối đứt, chuẩn HTTP + `Last-Event-ID` dễ khôi phục vị trí stream hơn.

## Cạm bẫy Production

- **Proxy buffering:** Nginx/Ingress mặc định có thể buffer làm SSE không stream từng chunk → nhớ kiểm tra header `X-Accel-Buffering: no` và `Cache-Control: no-cache`.
- **Scaling đa pod:** khi dùng WebSocket/SSE trên nhiều pod, dùng Redis Pub/Sub (hoặc Kafka/NATS) làm backplane chuyển tin tới đúng pod đang giữ socket của user.
- **Heartbeat & idle timeout:** đặt ping/comment định kỳ ngắn hơn idle timeout của LB để kết nối không bị cắt âm thầm.

---

> **Thử trên TechCraft Hub** · [Đối soát khi mất webhook](https://techcraft-official.github.io/cases/payment-pending/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_03) · **EN** [Reconcile a lost webhook](https://techcraft-official.github.io/cases/payment-pending/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_03)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Trang này phác thảo sự khác biệt giữa Polling, SSE và WebSocket; bản chuyên sâu mổ xẻ giới hạn kết nối đồng thời, backpressure, reconnect storm và vận hành qua reverse proxy.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [`backend-engineering-roadmap/01-networking-http`](https://github.com/techcraft-official/backend-engineering-roadmap/blob/main/01-networking-http/README.md)
