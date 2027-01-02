# 05 — Async Messaging: Kafka vs RabbitMQ / SQS

## Hai kiến trúc hoàn toàn khác nhau

```mermaid
flowchart TD
    subgraph RMQ["Work Queue (RabbitMQ / SQS)"]
        P1["Producer"] --> Q["Queue"]
        Q --> W1["Worker 1 (ACK xong → xóa tin)"]
        Q --> W2["Worker 2"]
    end
    subgraph KFK["Event Log (Apache Kafka)"]
        P2["Producer"] --> T["Topic / Partitions (giữ lại theo retention)"]
        T --> CG1["Consumer Group A (Order, đọc offset riêng)"]
        T --> CG2["Consumer Group B (Analytics, đọc lại được)"]
    end
```

## So sánh nhanh để chọn đúng công cụ

| Tiêu chí | RabbitMQ / Amazon SQS | Apache Kafka |
|---|---|---|
| Mô hình | Smart broker, dumb consumer (push/pull work queue) | Append-only distributed log (pull theo offset) |
| Giữ lại message sau khi xử lý | **Không** (xóa sau `ACK`) | **Có** (theo thời gian/dung lượng, replay được) |
| Routing phức tạp (exchange, delay, per-msg TTL) | Rất mạnh | Không phải thế mạnh gốc |
| Throughput & nhiều team cùng đọc 1 event | Tốt ở quy mô vừa | **Cực mạnh** ở stream lớn, event backbone |
| Độ phức tạp vận hành | Nhẹ (đặc biệt SQS managed) | Cao (partition, rebalance, offset, disk/retention) |

## Hai cạm bẫy Production lớn nhất với Kafka

1. **Consumer Group Rebalance Storm:** scale pod lên gấp đôi hoặc 1 message xử lý chậm hơn `max.poll.interval.ms` → broker tưởng worker chết và **tái phân phối toàn bộ partition**, khiến cả nhóm ngừng xử lý liên tục trong khi Lag dựng đứng!
2. **Poison Pill Message:** 1 JSON lỗi parse cứ crash → retry → kẹt vĩnh viễn tại đúng offset đó, chặn đứng `50.000` đơn hợp lệ xếp sau. Bắt buộc tách **Dead Letter Queue (DLQ)** sau số lần retry giới hạn và giữ log `offset`/`error` để replay có kiểm soát.

## Gợi ý thực tế cho team nhỏ (`<= 8` dev)

- Nếu chỉ cần gửi email, xuất báo cáo PDF, gọi webhook nền: bắt đầu với **PostgreSQL Queue (`SKIP LOCKED`)** hoặc **SQS / RabbitMQ** — đừng vội ôm Kafka khi chưa thật sự cần event replay đa consumer hay throughput cực lớn.

---

> **Thử trên TechCraft Hub** · [Đo độ dài hàng đợi](https://techcraft-official.github.io/playgrounds/queue/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_05) · **EN** [Model queue growth](https://techcraft-official.github.io/playgrounds/queue/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_05)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Bảng này so sánh nhanh Work Queue và Append-Only Log; series chuyên sâu đào sâu consumer offset, rebalance storm, event ordering và thiết kế consumer idempotent.
> - **Đọc chuyên sâu:** [Event Sourcing & CQRS (Dev Insider · trọn bộ P1–P30)](https://www.patreon.com/collection/2388709)
> - **Xem giáo trình và học phí:** [Payment System (Udemy)](https://dub.sh/payment-udemy) · [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [Retry Storm & Poison Pill DLQ](https://github.com/techcraft-official/production-incident-handbook/blob/main/playbooks/05-retry-storm-poison-pill-dlq.md)
