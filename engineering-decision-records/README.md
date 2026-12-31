# Engineering Decision Records

[English](README.en.md)

Sáu quyết định kiến trúc có điều kiện xem xét lại.

## ADR-01 · Cache quyền hay địa chỉ?

Link phải khóa sau 10 giây. Cache địa chỉ lâu, kiểm tra quyền bằng hạn ngắn. Chấp nhận từ chối tạm thời khi không xác thực được. Đo tuổi quyền lúc chuyển hướng, giảm TTL nếu chưa đủ dư địa cho sai số đồng hồ.

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/system-design-primer/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)

## ADR-02 · Thêm index cho báo cáo?

Báo cáo lấy 90% bảng mỗi đêm. Giữ quét tuần tự nếu ít trang đọc hơn, tránh chi phí ghi index. Đo lại nếu cửa sổ báo cáo thu hẹp xuống một giờ.

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/awesome-database-learning/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)

## ADR-03 · Queue hay xử lý đồng bộ?

Email không quyết định kết quả thanh toán. Ghi outbox cùng giao dịch, chấp nhận email trễ và xử lý trùng. Theo dõi tuổi thư cũ nhất. Nếu cần xác thực ngay, thiết kế luồng riêng.

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/awesome-scalability/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)
[Học tiếp trên Udemy · Payment System](https://dub.sh/payment-udemy)

## ADR-04 · PostgreSQL hay kho tài liệu?

Đơn hàng và kho phải đổi cùng nhau. Chọn giao dịch quan hệ, chấp nhận quản lý schema. Đánh giá kho tài liệu khi cập nhật độc lập theo từng tài liệu và hình dạng thay đổi thường xuyên.

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/awesome-postgres/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)

## ADR-05 · Khi nào cân nhắc Kafka?

Một worker gửi mail chỉ cần hàng đợi có xác nhận. Tránh vận hành log phân vùng khi chưa cần đọc lại. Đánh giá Kafka khi nhiều nhóm độc lập cần phát lại lịch sử theo khóa.

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/microservices-demo/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)

## ADR-06 · Đọc từ replica sau ghi?

Sau đổi mật khẩu, ưu tiên nguồn có thể xác minh phiên bản mới. Đổi lại primary nhận thêm tải. Chuyển về replica khi đã chứng minh theo kịp mốc ghi.

[Thử tình huống liên quan](https://techcraft-official.github.io/awesome-engineering/repo/talent-plan/vi/?utm_source=github&utm_medium=referral&utm_campaign=engineering-decision-records)

---

[Góp ý bằng một ví dụ có thể tái hiện](https://github.com/techcraft-official/system-design-visualized/issues/new) · [Lưu repo bằng Star](https://github.com/techcraft-official/system-design-visualized)
