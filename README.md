# System Design Visualized (Tiếng Việt)

> Thư viện sơ đồ kiến trúc hệ thống bằng **Mermaid** (hiển thị trực tiếp ngay trên GitHub), đi kèm bảng so sánh **trade-off**, **khi nào nên dùng / không nên dùng** và **các cạm bẫy Production** thực tế.

**Ví dụ thực tế** · Mô hình giả lập với 10.000 lượt đọc cùng key trên 8 tiến trình. Nếu mỗi lượt trượt cache đều đọc DB, có 10.000 lần đọc. Nếu mỗi tiến trình gom các yêu cầu đồng thời cho key đó, chỉ còn 8 lần khi cả 8 tiến trình đều có yêu cầu và mỗi nhóm chồng lấp hoàn toàn.

**Example** · Model 10,000 simultaneous misses on one key across eight processes. One database read per miss means 10,000 reads. Coalescing in each process yields eight reads if every process participates and each group fully overlaps.

[Thử mô phỏng](https://techcraft-official.github.io/playgrounds/stampede/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=system-design-visualized) · [Try the simulation](https://techcraft-official.github.io/playgrounds/stampede/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons&utm_content=system-design-visualized)

Triết lý của **TechCraft**: Không vẽ sơ đồ đẹp để "nhét thêm hộp Redis/Kafka". Mỗi thành phần được thêm vào đều phải trả lời được: *bỏ nó đi thì điều gì hỏng, và giữ nó lại thì ta phải trả giá gì?*

---

> **Điều gì xảy ra khi hàng nghìn request cùng gặp cache miss?**
> [Đọc ví dụ miễn phí](./diagrams/01-caching-strategies.md)
>
> [Thử trực tiếp · Khóa link trong 10 giây](https://techcraft-official.github.io/playgrounds/cache/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons)
>
> [English · Revoke a cached link in 10 seconds](https://techcraft-official.github.io/playgrounds/cache/en/?utm_source=github&utm_medium=referral&utm_campaign=engineering-lessons)

**[Engineering Decision Records](engineering-decision-records/README.md)** · [English](engineering-decision-records/README.en.md)
Sáu quyết định kiến trúc có điều kiện xem xét lại.

## Mẫu thực hành miễn phí · Free templates

- [Phiếu tự chấm phỏng vấn thiết kế hệ thống](./templates/interview-scorecard.md) · [System design interview scorecard](./templates/interview-scorecard.en.md)

## Kiến trúc Request Production tổng quan

```mermaid
flowchart LR
  C["Client"] --> CDN["CDN / Edge"]
  CDN --> GW["Load Balancer & API Gateway"]
  GW --> SVC["Stateless API Service"]
  SVC --> REDIS["Redis Cache (Singleflight + Jitter)"]
  SVC --> DB["Primary DB (Keyset + Lock)"]
  SVC --> MQ["Message Broker (Kafka / RabbitMQ + DLQ)"]
```

## Danh mục `8` sơ đồ System Design cốt lõi

| # | Sơ đồ | Quyết định kiến trúc trọng tâm |
|---:|---|---|
| **01** | [Caching Strategies & Stampede](./diagrams/01-caching-strategies.md) | `Cache-Aside` vs `Write-Through` vs `Write-Behind`, `Singleflight` & TTL Jitter |
| **02** | [Rate Limiting Algorithms](./diagrams/02-rate-limiting-algorithms.md) | `Fixed Window` burst trap vs `Sliding Window`, `Token Bucket`, `Leaky Bucket` |
| **03** | [Realtime Communication](./diagrams/03-realtime-communication.md) | `Polling` vs `SSE` vs `WebSocket` — vì sao Chat AI ưu tiên SSE? |
| **04** | [Load Balancer, API Gateway & CDN](./diagrams/04-load-balancer-api-gateway-cdn.md) | `L4` vs `L7`, Reverse Proxy vs CDN, giữ Gateway mỏng để không thành bottleneck |
| **05** | [Async Messaging: Kafka vs RabbitMQ](./diagrams/05-async-messaging-kafka-vs-rabbitmq.md) | Work Queue vs Append-Only Log, Rebalance Storm, DLQ & Poison Pill |
| **06** | [Pagination: OFFSET vs Cursor](./diagrams/06-pagination-offset-vs-cursor.md) | Vì sao `OFFSET 100.000` giết DB và cách dùng Keyset kèm tie-breaker ID |
| **07** | [Partitioning vs Sharding](./diagrams/07-partitioning-vs-sharding.md) | Khi nào chỉ cần Partitioning 1 node, Consistent Hashing & bẫy cross-shard |
| **08** | [Modular Monolith vs Microservices](./diagrams/08-modular-monolith-vs-microservices.md) | Ranh giới module, đường tách Strangler Fig & ngưỡng quy mô team |

---

## Tự kiểm chứng · Reproduce the result

Stampede · Trong một tiến trình, gộp 8 lượt đọc cùng khóa còn một lượt gọi nguồn. [Xem sơ đồ cache](./diagrams/01-caching-strategies.md).

Stampede · Origin reads in one process, 8 → 1.

[Chạy 6 lab bằng Python](https://github.com/techcraft-official/production-incident-handbook/tree/main/production-failure-labs) · [Run the six labs](https://github.com/techcraft-official/production-incident-handbook/blob/main/production-failure-labs/README.en.md)

Trong thư mục `production-failure-labs` · From the lab directory

```sh
python -X utf8 labs.py stampede --lang vi
python -X utf8 labs.py stampede --lang en
```

Kết quả mô phỏng · Simulated results, not production benchmarks.

## Học tiếp · Further study

Thử thiết kế đường đọc khi hàng nghìn request cùng trượt cache. *Design a read path for thousands of simultaneous cache misses.*

- [Dev Insider · Data Architecture (VI)](https://www.patreon.com/collection/2451327)
- [Udemy · Backend Engineering (VI)](https://dub.sh/backend-udemy)

<details>
<summary>Khám phá tài liệu khác · More resources</summary>

- [Dev Insider · Đọc miễn phí bài đầu](https://www.patreon.com/posts/155821288?collection=2114789)
- [Dev Insider · Backend Internals](https://www.patreon.com/collection/2114789)
- [Dev Insider · Event Sourcing & CQRS (P1–P30)](https://www.patreon.com/collection/2388709)
- [Dev Insider · Production Database Design (P1–P35)](https://www.patreon.com/collection/2489303)
- [Udemy · Production Database Design](https://dub.sh/db-design-udemy)
- [Udemy · Payment System · Thiết kế hệ thống thanh toán](https://dub.sh/payment-udemy)

</details>

- **Tài liệu liên quan trên GitHub:** [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap) · [`distributed-systems-patterns`](https://github.com/techcraft-official/distributed-systems-patterns) · [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook) · [`database-internals`](https://github.com/techcraft-official/database-internals)

Giấy phép: [MIT](./LICENSE)
