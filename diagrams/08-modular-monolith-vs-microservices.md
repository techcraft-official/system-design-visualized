# 08 — Modular Monolith vs Microservices

## Sự khác nhau cốt lõi nằm ở ranh giới module, không phải số container

```mermaid
flowchart LR
    subgraph MM["Modular Monolith (1 deploy unit, ranh giới chặt)"]
        M1["Billing Module"] -->|"Interface công khai"| M2["Order Module"]
        M2 -->|"Domain Event"| M3["Notification Module"]
    end
    subgraph MS["Microservices (N deploy units, N network hops)"]
        S1["Billing Svc"] -->|"HTTP/gRPC"| S2["Order Svc"]
        S2 -->|"Kafka/SQS"| S3["Notify Svc"]
    end
```

## Vì sao đội nhỏ tách `8` Microservices thường chậm gấp `3×`?

Một lệnh gọi hàm nội bộ mất **`~100 nanoseconds`**. Khi tách thành Microservice, nó biến thành:
- Serialization/Deserialization + TCP/TLS + Network RTT (`2–20ms`),
- Distributed tracing, contract versioning, retry/circuit breaker,
- Mất transaction ACID cục bộ → phải gánh thêm **Outbox / Saga / Idempotency**.

## Khi nào ĐÚNG LÚC tách Microservice?

| Tín hiệu | Đã nên tách? | Lý do |
|---|:---:|---|
| Team `4–10` dev, code còn rõ ranh giới | **Chưa** | Modular Monolith cho tốc độ phát triển & refactor nhanh nhất |
| 1 module có profile tài nguyên khác hẳn (AI/Video worker ngốn GPU) | **Có** | Scale độc lập GPU mà không nhân bản cả web API |
| Nhiều team (`> 20–30` dev) giẫm chân lịch release nhau | **Có** | Tách ranh giới quyền sở hữu (Conway's Law) |
| Yêu cầu bảo mật / cô lập lỗi cứng (Payment vault) | **Có** | Thu hẹp bán kính ảnh hưởng (*blast radius*) và phạm vi audit |

## Lộ trình tách an toàn: **Strangler Fig Pattern**

1. Rèn ranh giới rõ ngay trong Monolith trước (cấm module A query thẳng bảng nội bộ của module B).
2. Chọn **1 lát cắt nhỏ nhất** có lý do scale/team rõ ràng.
3. Chạy song song qua Router/Proxy, đối chiếu kết quả thực tế rồi chuyển dần traffic (`1% → 10% → 100%`) trước khi gỡ code cũ.

---

> **Thử trên TechCraft Hub** · [Xác định ranh giới dịch vụ](https://techcraft-official.github.io/awesome-engineering/repo/awesome-microservices/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_08) · **EN** [Explore service boundaries](https://techcraft-official.github.io/awesome-engineering/repo/awesome-microservices/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_08)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Sơ đồ này nêu khung chọn kiến trúc theo ranh giới module; series chuyên sâu phân tích data ownership, tách dịch vụ theo Strangler Fig và đánh đổi vận hành dài hạn.
> - **Đọc chuyên sâu:** [Data Architecture (Dev Insider · trọn bộ P1–P20)](https://www.patreon.com/collection/2451327)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [`distributed-systems-patterns`](https://github.com/techcraft-official/distributed-systems-patterns)
