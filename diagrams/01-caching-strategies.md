# 01 — Caching Strategies & Chặn Cache Stampede

## Sơ đồ luồng Cache-Aside & Singleflight

```mermaid
sequenceDiagram
    participant C1 as Client 1..500
    participant App as App Server (Singleflight)
    participant Redis as Redis Cache
    participant DB as PostgreSQL
    C1->>App: GET /product/hot-sku
    App->>Redis: GET product:hot-sku
    Redis-->>App: MISS (vừa hết TTL)
    Note over App: Singleflight gộp 500 req cùng key → 1 lời gọi DB
    App->>DB: SELECT * FROM products WHERE id = ...
    DB-->>App: Product data
    App->>Redis: SET product:hot-sku (TTL + random jitter)
    App-->>C1: Trả kết quả cho cả 500 client
```

## So sánh các chiến lược Cache

| Chiến lược | Đọc / Ghi | Điểm mạnh | Trade-off / Rủi ro |
|---|---|---|---|
| **Cache-Aside (Lazy)** | App tự đọc Cache → miss thì đọc DB và nạp lại | Đơn giản, chỉ cache dữ liệu thật sự nóng, chịu được Redis down tạm | Cache miss đầu chậm hơn; dễ lệch dữ liệu (stale) nếu quên invalidate |
| **Write-Through** | Ghi qua Cache rồi đồng bộ xuống DB | Dữ liệu đọc luôn mới, ít miss | Tăng độ trễ ghi; tốn RAM cache cả dữ liệu ít khi đọc |
| **Write-Behind (Write-Back)** | Ghi Cache trả OK ngay, xả DB nền theo batch | Throughput ghi cực cao | **Nguy cơ mất dữ liệu** nếu cache node crash trước khi flush |

## Cạm bẫy Production cần chặn trước

1. **Cache Stampede (Thundering Herd):** 1 hot key hết TTL đúng giờ cao điểm → hàng nghìn request xuyên thẳng xuống DB. Chặn bằng **Singleflight / Mutex lock** hoặc **Background refresh (early expiration)**.
2. **Cache Avalanche:** hàng vạn key hết TTL cùng lúc → luôn cộng **TTL Jitter** (ví dụ `300s + random(0..60s)`).
3. **Cache Penetration:** liên tục truy vấn ID không tồn tại → cache giá trị rỗng ngắn hạn (`null` TTL `30–60s`) hoặc dùng **Bloom Filter**.
4. **Cache Key Leak:** thiếu `tenant_id` / `user_id` / `locale` trong cache key có thể làm lộ dữ liệu người dùng A sang B!

---

> **Thử trên TechCraft Hub** · [Gộp lượt đọc khi cache hết hạn](https://techcraft-official.github.io/playgrounds/stampede/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_01) · **EN** [Coalesce cache misses](https://techcraft-official.github.io/playgrounds/stampede/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_01)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Sơ đồ này gói gọn luồng Cache-Aside và Singleflight trên 1 trang; bản chuyên sâu phân tích versioned invalidation, trade-off nhất quán và kịch bản chịu tải đột biến.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [Cache Stampede & Redis Failover](https://github.com/techcraft-official/production-incident-handbook/blob/main/playbooks/02-cache-stampede-redis-failover.md)
