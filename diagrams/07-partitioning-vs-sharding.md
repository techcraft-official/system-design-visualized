# 07 — Partitioning vs Sharding & Consistent Hashing

## Phân biệt nhanh bằng sơ đồ

```mermaid
flowchart TD
    subgraph PART["Partitioning (vẫn trên 1 Database node)"]
        T1["Bảng orders (logic)"] --> P1["orders_2026_11"]
        T1 --> P2["orders_2026_12"]
        T1 --> P3["orders_2027_01"]
    end
    subgraph SHARD["Sharding (chia sang nhiều máy chủ độc lập)"]
        R["App / Router (Consistent Hashing)"] --> D1["Shard DB 1 (user 0..33%)"]
        R --> D2["Shard DB 2 (user 34..66%)"]
        R --> D3["Shard DB 3 (user 67..100%)"]
    end
```

## Thang bậc nâng cấp đúng thứ tự (đừng nhảy thẳng lên Sharding!)

1. **Tối ưu Query & Index** (`EXPLAIN`, Covering Index, giảm N+1).
2. **Read Replica** (tách tải đọc báo cáo/dashboard ra khỏi Primary).
3. **Caching** (Redis cho hot read ít đổi).
4. **Partitioning** (chia bảng theo tháng/quý ngay trên 1 PostgreSQL Primary — giúp `DROP` lịch sử cực nhanh và thu nhỏ working set index).
5. **Sharding** *(biện pháp cuối cùng!)* khi **lượng ghi hoặc dung lượng** vượt hẳn khả năng của 1 node phần cứng mạnh.

## Bẫy chết người khi Sharding sớm

- **Cross-shard `JOIN` và transaction phân tán:** phá vỡ đơn giản của ACID cục bộ; bắt buộc thiết kế lại theo shard key (`tenant_id` / `user_id`).
- **Hot Shard (Celebrity Problem):** nếu shard theo `merchant_id`, 1 siêu shop chiếm `60%` traffic sẽ đốt cháy riêng Shard #2 trong khi các shard khác rảnh rỗi.
- **Rebalancing tốn kém:** khi thêm/bớt node vật lý, hash đơn giản `key % N` làm di chuyển gần như toàn bộ dữ liệu → dùng **Consistent Hashing** (kèm virtual nodes) để chỉ dịch chuyển `~1/N` key.

---

> **Thử trên TechCraft Hub** · [Tìm nút thắt khi tăng tải](https://techcraft-official.github.io/awesome-engineering/repo/awesome-scalability/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_07) · **EN** [Find a scaling bottleneck](https://techcraft-official.github.io/awesome-engineering/repo/awesome-scalability/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_07)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Trang này tóm gọn ranh giới giữa chia bảng 1 node và sharding; bản đầy đủ hướng dẫn chọn partition key, xử lý cross-shard query và tiêu chí quyết định trước khi tách node.
> - **Đọc chuyên sâu:** [Production Database Design (Dev Insider · trọn bộ P1–P35)](https://www.patreon.com/collection/2489303)
> - **Xem giáo trình và học phí:** [Production Database Design (Udemy)](https://dub.sh/db-design-udemy)
> - **Tài liệu liên quan trên GitHub:** [`database-internals`](https://github.com/techcraft-official/database-internals)
