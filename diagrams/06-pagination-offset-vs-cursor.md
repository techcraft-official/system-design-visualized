# 06 — Pagination: `OFFSET` vs Cursor (Keyset)

## Tại sao `LIMIT 20 OFFSET 100000` làm Database chậm dần?

```mermaid
flowchart LR
    OFF["OFFSET 100.000 LIMIT 20"] --> S1["DB đọc & vứt bỏ 100.000 dòng đầu → trả 20 dòng"]
    KEY["Cursor: WHERE (created_at, id) < ($ts, $id) LIMIT 20"] --> S2["B+Tree nhảy thẳng tới mốc → đọc đúng 20 dòng"]
```

- Với `OFFSET`, trang `1` mất `2ms`, trang `500` mất `180ms`, trang `5.000` mất vài giây — và nếu có dòng mới chèn lên đầu giữa 2 lần cuộn trang, user sẽ bị **xem trùng hoặc bỏ sót** item!

## So sánh hai cách phân trang

| Tiêu chí | `OFFSET / LIMIT` | **Cursor (Keyset) Pagination** |
|---|---|---|
| Tốc độ ở trang sâu (`100k+`) | Chậm dần tuyến tính `O(N)` | **Ổn định `O(log N)`** nhờ B+Tree seek |
| Chịu được insert/delete khi cuộn | Dễ trùng / sót dòng | **Nhất quán**, không nhảy dòng |
| Nhảy thẳng tới trang #47 | Được | Không tự nhiên (chỉ Prev / Next / Infinite scroll) |
| Phù hợp cho | Admin table nhỏ, báo cáo ít trang | **Feed, lịch sử giao dịch, API public, export lô lớn** |

## Ba quy tắc bắt buộc khi làm Cursor Pagination

1. **Luôn thêm Tie-Breaker cột duy nhất (thường là `id`):** nếu 2 đơn hàng có cùng `created_at`, chỉ so `created_at < $ts` sẽ **bỏ sót** dòng thứ 2 → dùng tuple comparison khớp với index:
   ```sql
   -- Index: CREATE INDEX CONCURRENTLY idx_orders_keyset ON orders (created_at DESC, id DESC);
   SELECT id, created_at, total_amount
   FROM orders
   WHERE (created_at, id) < ($1, $2)
   ORDER BY created_at DESC, id DESC
   LIMIT 20;
   ```
2. **Kiểm tra Collation & Locale khi cursor là chuỗi text:** khác biệt collation giữa Postgres, OS (`glibc`/`ICU`) và app code có thể làm sai thứ tự sắp xếp khi migrate môi trường!
3. **Đừng chạy `SELECT COUNT(*)` toàn bảng** ở mỗi request phân trang trên bảng hàng chục triệu dòng — dùng ước lượng thống kê hoặc nút *"Xem thêm"* (*Next page* dựa trên `LIMIT 21`).

---

> **Đi sâu hơn từ chủ đề này (TechCraft):** Sơ đồ trên chỉ rõ vì sao OFFSET sâu tốn I/O; bản chuyên sâu đi kỹ vào keyset traversal với tie-breaker, ổn định thứ tự khi có insert đồng thời và benchmark kế hoạch thực thi.
> - **Đọc chuyên sâu:** [Database Optimization (Dev Insider · mở miễn phí P01–P05, trọn bộ P1–P41)](https://www.patreon.com/collection/2555584?view=expanded&source=github)
> - **Học qua lộ trình video thực chiến:** [Database Internals (Udemy · xem trước P01 & P02)](https://dub.sh/database-udemy)
> - **Tài liệu liên quan trên GitHub:** [`database-internals/01-storage-pages-and-btree`](https://github.com/techcraft-official/database-internals/blob/main/01-storage-pages-and-btree/README.md)
