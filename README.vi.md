# ProofTarget Free 0.16.2 beta

[English](README.md) · [Bản phát hành v0.16.2-beta.1](https://github.com/congphuc002-ai/Prooftarget/releases/tag/v0.16.2-beta.1)

Đối chiếu tệp CSV sau khi chỉnh sửa với danh sách thay đổi đã được duyệt riêng. ProofTarget dùng ID ổn định để tìm thay đổi bị bỏ sót hoặc nằm ngoài kế hoạch, kể cả khi thứ tự dòng thay đổi. Công cụ không xác định ai đã sửa và không theo dõi các bước trung gian.

1. Tải **ProofTarget-Free-0162.zip** trong phần Assets, không tải **Source code** tự tạo. Giải nén, nhấp đúp tệp HTML bằng Edge hoặc Chrome. Không cần tài khoản hay cài đặt.
2. Chọn ba tệp before, plan và after trong Examples, dùng cột `sku`. Kết quả mẫu: một thay đổi đúng, một bị bỏ sót, hai ngoài kế hoạch. Đổi tệp cuối thành `04-corrected.csv`: hai thay đổi đúng, không còn sai lệch.
3. Có thể thử thêm [danh mục 40 dòng](demo/40/) với dữ liệu giả.

Free xử lý tại máy và giới hạn 100 dòng dữ liệu mỗi tệp. Xem điều khoản và quyền riêng tư trong ZIP. Không công bố kho mã nguồn phát triển. JavaScript bên trong HTML chạy trên trình duyệt có thể xem được.

Beta đã được thử bằng Chromium/Linux; Bản Free 0.16.2 giải nén từ ZIP đúng mã đã qua hai ca CSV mẫu trên Edge 159/Windows 11 trong phiên tự động: ca sai phát hiện một thay đổi bị bỏ sót và hai thay đổi ngoài kế hoạch; ca đã sửa khớp. Chưa thử đường tải GitHub hay checkout.

## Nâng cấp Pro

[Nâng cấp ProofTarget Pro trên Gumroad](https://congphuc.gumroad.com/l/uylgw) · **5,99 USD trả một lần**. Pro hỗ trợ tới 10.000 dòng dữ liệu mỗi tệp, xuất báo cáo và duyệt bằng chứng quy trình JSON tương thích. Bản Free vẫn miễn phí và không cần tài khoản.
