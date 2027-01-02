# 06 — Pagination: `OFFSET` vs Cursor (Keyset)

## Vì sao đơn 104 xuất hiện ở cả hai trang?

Có sáu đơn từ 101 đến 106. Mỗi trang hiển thị ba đơn theo ID giảm dần. Trước khi bạn mở trang 2, cửa hàng nhận thêm đơn 107.

| Lần đọc | Ba ID trả về |
|---|---|
| Trang 1 trước khi có đơn mới | 106, 105, **104** |
| Trang 2 với `OFFSET 3` sau khi có đơn mới | **104**, 103, 102 |
| Trang 2 với `WHERE id < 104` sau khi có đơn mới | 103, 102, 101 |

Với OFFSET 3, lần đọc thứ hai bỏ qua 107, 106 và 105. Đơn 104 bị đẩy sang vị trí thứ tư. Nếu xếp theo thời điểm tạo, hãy lưu cả `created_at` và `id` làm mốc như câu SQL bên dưới. Ví dụ giả định hai cột này không có giá trị NULL và thứ tự của các đơn cũ không đổi.

## Tại sao `LIMIT 20 OFFSET 100000` làm Database chậm dần?

```mermaid
flowchart LR
    OFF["OFFSET 100.000 LIMIT 20"] --> S1["Bỏ qua 100.000 dòng đầu → trả tối đa 20 dòng"]
    KEY["Cursor: WHERE (created_at, id) < ($ts, $id) LIMIT 20"] --> S2["Index phù hợp → tìm từ mốc và lấy tối đa 20 kết quả"]
```

Với [OFFSET](https://www.postgresql.org/docs/current/queries-limit.html), PostgreSQL vẫn phải tính các dòng bị bỏ qua. Với [index khớp thứ tự](https://www.postgresql.org/docs/current/indexes-ordering.html), truy vấn dùng mốc có thể tránh quét lại phần đầu. Hãy so kế hoạch thực thi trên dữ liệu đại diện.

## So sánh hai cách phân trang

| Tiêu chí | `OFFSET / LIMIT` | **Cursor (Keyset) Pagination** |
|---|---|---|
| Tốc độ ở trang sâu (`100k+`) | Chi phí thường tăng theo số dòng bỏ qua | Phụ thuộc index, điều kiện lọc và kế hoạch thực thi |
| Chịu được insert/delete khi cuộn | Dễ trùng / sót dòng | Giảm trùng do thêm dòng trước mốc. Nếu khóa sắp xếp thay đổi, vẫn có thể trùng hoặc sót. Mỗi lần đọc có thể thấy một tập dữ liệu khác nhau. |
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

<details>
<summary>Thử trên máy · Chèn đơn 107 giữa hai lần đọc / Run locally · Insert order 107 between reads</summary>

Python 3.13.3 · SQLite 3.49.1 · 2027-01-02 · Dữ liệu giả lập / Synthetic data

```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE orders(id INTEGER PRIMARY KEY)")
db.executemany("INSERT INTO orders VALUES (?)",
               [(i,) for i in range(101, 107)])
def page(tail="", offset=0):
    sql = "SELECT id FROM orders " + tail
    sql += " ORDER BY id DESC LIMIT 3 OFFSET ?"
    return [r[0] for r in db.execute(sql, (offset,))]
first = page()
db.execute("INSERT INTO orders VALUES (107)")
second = page(offset=3)
cursor = page("WHERE id < 104")
assert first == [106, 105, 104]
assert second == [104, 103, 102]
assert cursor == [103, 102, 101]
print(first, second, cursor)
```

Kết quả / Output

```text
[106, 105, 104] [104, 103, 102] [103, 102, 101]
```

104 lặp lại với OFFSET. Nếu cột sắp xếp thay đổi giữa hai lần đọc, cursor cũng có thể bỏ sót dòng.

OFFSET repeats 104. A mutable sort key can also cause a cursor to skip rows.

</details>

> **Thử trên TechCraft Hub** · [Chèn đơn 107 và đọc trang kế tiếp](https://techcraft-official.github.io/playgrounds/pagination/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_06) · **EN** [Insert order 107 and fetch the next page](https://techcraft-official.github.io/playgrounds/pagination/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_06)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Sơ đồ trên chỉ rõ vì sao OFFSET sâu tốn I/O; bản chuyên sâu đi kỹ vào keyset traversal với tie-breaker, ổn định thứ tự khi có insert đồng thời và benchmark kế hoạch thực thi.
> - **Đọc chuyên sâu:** [Database Optimization (Dev Insider)](https://www.patreon.com/collection/2555584)
> - **Xem giáo trình và học phí:** [Database Internals (Udemy)](https://dub.sh/database-udemy)
> - **Tài liệu liên quan trên GitHub:** [`database-internals/01-storage-pages-and-btree`](https://github.com/techcraft-official/database-internals/blob/main/01-storage-pages-and-btree/README.md)
