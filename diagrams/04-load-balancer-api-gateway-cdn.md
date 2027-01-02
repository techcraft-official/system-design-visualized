# 04 — Load Balancer, Reverse Proxy, API Gateway & CDN

## Sơ đồ phân tầng trước khi request chạm Backend

```mermaid
flowchart LR
    U["Users"] --> CDN["CDN (Edge Cache / Static / WAF)"]
    CDN --> LB["Load Balancer (L4/L7)"]
    LB --> GW["API Gateway (Auth / Rate Limit / Routing)"]
    GW --> S1["Service A"]
    GW --> S2["Service B"]
    S1 --> DB["Database"]
```

## Phân biệt rõ vai trò từng lớp

| Thành phần | Tầng mạng | Nhiệm vụ chính | Sai lầm thường gặp |
|---|---|---|---|
| **CDN** | Edge toàn cầu (HTTP/DNS) | Phục vụ ảnh/JS/CSS/video gần user nhất, chống DDoS tầng biên | Đưa nhầm API cá nhân hóa vào cache public gây lộ dữ liệu user |
| **Load Balancer (L4)** | TCP/UDP | Chia tải cực nhanh theo IP/Port, ít tốn CPU | Không định tuyến theo HTTP path/header được |
| **Reverse Proxy / LB (L7)** | HTTP/HTTPS | TLS termination, routing theo host/path, health check | Đặt timeout dài hơn hoặc ngắn lệch hẳn so với app server |
| **API Gateway** | HTTP (Application edge) | Auth JWT, rate limit, versioning, logging tập trung | **Nhét business logic / join dữ liệu nặng** biến Gateway thành monolith mới khó deploy |

## Quy tắc thiết kế quan trọng

1. **Giữ API Gateway mỏng (Thin Gateway):** chỉ đặt các cross-cutting concern (TLS, auth, rate limit, routing, correlation ID) — không viết logic nghiệp vụ đơn hàng/thanh toán bên trong Gateway.
2. **Timeout Budget giảm dần từ ngoài vào trong:**
   - Client timeout (`10s`) > LB/Gateway timeout (`8s`) > Downstream service timeout (`3–5s`) > DB `statement_timeout` (`2s`).
3. **Phân biệt Liveness và Readiness probe:** **đừng** kiểm tra Database trong `/health/live` — khi DB chập chờn `3s`, Kubernetes sẽ restart đồng loạt cả cụm app làm sự cố nặng gấp đôi!

---

> **Thử trên TechCraft Hub** · [Bớt một máy khi đang có tải](https://techcraft-official.github.io/playgrounds/load-balancer/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_04) · **EN** [Remove a server under load](https://techcraft-official.github.io/playgrounds/load-balancer/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_04)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Sơ đồ trên giúp phân vai L4/L7, Gateway và CDN rõ ràng; bản đầy đủ phân tích connection reuse, TLS termination, chính sách cache biên và cách giữ Gateway không thành điểm nghẽn.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [`engineering-cheatsheets/http-status-and-timeouts.md`](https://github.com/techcraft-official/engineering-cheatsheets/blob/main/cheatsheets/http-status-and-timeouts.md)
