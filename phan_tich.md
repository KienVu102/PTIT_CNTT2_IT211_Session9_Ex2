# Phân tích: Phân loại Cấp độ Log (Log Levels) cho Hệ thống

Để giải quyết vấn đề file log bị "ngập rác" và giúp người quản trị dễ dàng lọc thông tin, các sự kiện trong hệ thống cần được phân loại chính xác theo 3 cấp độ (Level) sau:

1. **Cấp độ INFO (Thông tin luồng chạy bình thường):**
    * **Áp dụng cho:** Trường hợp người dùng áp dụng mã "VIP" thành công.
    * **Lý do:** Đây là một hành vi nghiệp vụ diễn ra đúng kỳ vọng, không có lỗi hay bất thường xảy ra. Ghi nhận lại để theo dõi tiến trình hoạt động của hệ thống.

2. **Cấp độ WARN (Cảnh báo lỗi nghiệp vụ/người dùng):**
    * **Áp dụng cho:** Trường hợp mã giảm giá "EXPIRED" (hết hạn).
    * **Lý do:** Đây là lỗi xuất phát từ phía người dùng (nhập sai, dùng mã quá hạn), hệ thống vẫn kiểm soát được và không bị gián đoạn hoạt động. Đội ngũ vận hành không cần phải vào sửa code gấp, chỉ cần theo dõi tần suất để đánh giá hành vi khách hàng.

3. **Cấp độ ERROR (Lỗi hệ thống nghiêm trọng):**
    * **Áp dụng cho:** Trường hợp mất kết nối Database khi check mã.
    * **Lý do:** Đây là lỗi kỹ thuật nghiêm trọng từ phía hạ tầng hoặc logic code, khiến hệ thống không thể phục vụ bình thường. Cần được gắn tag `ERROR` để kích hoạt các hệ thống cảnh báo tự động (gửi mail, bắn tin nhắn Telegram/Slack) cho đội ngũ Dev vào kiểm tra và khắc phục ngay lập tức.