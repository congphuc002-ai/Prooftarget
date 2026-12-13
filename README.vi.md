# ProofTarget Free 0.16.2 beta

[English](README.md) · [Bản phát hành v0.16.2-beta.1](../../releases/tag/v0.16.2-beta.1)

Đối chiếu tệp CSV sau khi chỉnh sửa với danh sách thay đổi đã được duyệt riêng. ProofTarget dùng ID ổn định để tìm thay đổi bị bỏ sót hoặc nằm ngoài kế hoạch, kể cả khi thứ tự dòng thay đổi. Công cụ không xác định ai đã sửa và không theo dõi các bước trung gian.

1. Tải **ProofTarget-Free-0162.zip** trong phần Assets, không tải **Source code** tự tạo. Giải nén, nhấp đúp tệp HTML bằng Edge hoặc Chrome. Không cần tài khoản hay cài đặt.
2. Chọn ba tệp before, plan và after trong Examples, dùng cột `sku`. Kết quả mẫu: một thay đổi đúng, một bị bỏ sót, hai ngoài kế hoạch. Đổi tệp cuối thành `04-corrected.csv`: hai thay đổi đúng, không còn sai lệch.
3. Có thể thử thêm [danh mục 40 dòng](demo/40/) với dữ liệu giả.

Free xử lý tại máy và giới hạn 100 dòng dữ liệu mỗi tệp. Xem điều khoản và quyền riêng tư trong ZIP. Không công bố kho mã nguồn phát triển. JavaScript bên trong HTML chạy trên trình duyệt có thể xem được.

Beta đã được thử bằng Chromium/Linux; chưa có kết quả Windows 11 cho đúng ZIP khách hàng **0.16.2**. Pro phát hành riêng; repo này không nhận thanh toán.