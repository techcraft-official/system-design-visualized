# 02 — Rate Limiting Algorithms & Bẫy Fixed Window

## Vì sao Fixed Window `100 req/phút` vẫn lọt `200 req`?

```mermaid
flowchart LR
    W1["00:00 - 00:59<br/>(100 req ở giây 00:58)"] --> B["Giao điểm 01:00<br/>= 200 req trong 4 giây!"]
    W2["01:00 - 01:59<br/>(100 req ở giây 01:02)"] --> B
```

Fixed Window đếm theo khung giờ cứng (`00:00–00:59`, `01:00–01:59`), nên kẻ gọi có thể dồn sát biên phút cũ và biên phút mới để **nhân đôi lưu lượng tức thời** đè bẹp backend.

## So sánh 4 thuật toán phổ biến

| Thuật toán | Cho phép Burst? | Bộ nhớ | Độ chính xác | Phù hợp nhất cho |
|---|:---:|---|---|---|
| **Fixed Window Counter** | Có (tới `2×` ở biên!) | Rất thấp (1 số nguyên) | Thấp ở sát biên | Bảo vệ sơ bộ chi phí thấp |
| **Sliding Window Counter** | Hạn chế tốt | Thấp (2 khung kề nhau) | Tốt (ước lượng mượt) | **Mặc định khuyến nghị** cho API public |
| **Token Bucket** | Có kiểm soát (cỡ bucket) | Thấp | Cao | API cần cho burst ngắn tự nhiên (mobile mở app) |
| **Leaky Bucket** | **Không** (nhịp ra đều đặn) | Trung bình | Cao | Bảo vệ downstream cứng nhắc (payment, third-party quota) |

## Cạm bẫy Production

1. **Giới hạn trong RAM từng pod (in-memory):** có `10` pod thì quota thực tế nhân `10×` → dùng **Redis Lua Script** (hoặc atomic `INCR` + `EXPIRE`) khi cần limit toàn cục chính xác.
2. **Định danh key sai:** giới hạn mỗi IP có thể chặn nhầm cả văn phòng/mạng di động NAT — kết hợp linh hoạt theo `user_id` / `api_key` cho traffic đã xác thực và `ip` cho anonymous.
3. **Redis limit down thì Fail-Open hay Fail-Closed?** Với endpoint đọc thường thường chọn **Fail-Open** (có fallback local limiter); với login/OTP/chuyển tiền cân nhắc **Fail-Closed** hoặc ngưỡng local chặt.
4. **Luôn trả `429 Too Many Requests` kèm `Retry-After`** để client chuẩn tự lùi nhịp thay vì spam retry ngay lập tức.

---

> **Thử trên TechCraft Hub** · [Đặt ngưỡng cho API](https://techcraft-official.github.io/playgrounds/rate-limit/vi/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_02) · **EN** [Set an API rate limit](https://techcraft-official.github.io/playgrounds/rate-limit/en/?utm_source=github&utm_medium=referral&utm_campaign=github-docs&utm_content=design_02)
>
> **Đi sâu hơn từ chủ đề này (TechCraft):** Bản vẽ trên so sánh 4 thuật toán giới hạn lưu lượng ở mức nền; nội dung đầy đủ đi sâu độ chính xác phân tán trên Redis, xử lý burst hợp lệ và cô lập theo tenant.
> - **Đọc chuyên sâu:** [Backend Internals (Dev Insider)](https://www.patreon.com/collection/2114789)
> - **Xem giáo trình và học phí:** [Backend Engineering chuẩn Production (Udemy)](https://dub.sh/backend-udemy)
> - **Tài liệu liên quan trên GitHub:** [`distributed-systems-patterns/03-retry-backoff-full-jitter.md`](https://github.com/techcraft-official/distributed-systems-patterns/blob/main/patterns/03-retry-backoff-full-jitter.md)
