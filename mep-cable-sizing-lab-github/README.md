# Electrical Cable Sizing Lab (22kV & 0.4kV) — TCVN & IEC

Ứng dụng web tĩnh (HTML5 + CSS3 + Vanilla JavaScript) phục vụ đào tạo nội bộ và tính toán lựa chọn dây dẫn trung thế **22kV** và hạ thế **0.4kV (380V/400V/220V)** theo hệ thống quy chuẩn Việt Nam (**QCVN 25:2025/BCT**, **QCVN 26:2025/BCT**, **TCVN 7447-5-52**, **TCVN 9207:2012**, **TCVN 5935-2**) hài hòa với **IEC 60364-5-52** và **IEC 60502-2**.

## Tính năng chính
1. **Tính toán Cáp Hạ thế (LV 0.4kV):** Kiểm tra đồng thời 4 điều kiện (Phát nóng dài hạn, Sụt áp xác lập, Ổn định nhiệt ngắn mạch đoạn nhiệt và Giảm tải do Sóng hài bậc 3 theo IEC 60364-5-52 Annex E). Hỗ trợ tính mạch đi nhiều sợi song song (`1–4 sợi/pha`).
2. **Tính toán Cáp Trung thế (MV 22kV):** Kiểm tra phát nóng trong đất (`30°C`) / không khí (`40°C`), sụt áp lưới `22kV`, ổn định nhiệt ngắn mạch và tự động đề xuất bán kính uốn cong tối thiểu ($R_{\min} \ge 15 \times D$), cỡ ống luồn `HDPE` và kích thước hố ga kéo cáp.
3. **Minh bạch Công thức (`Show the working`):** Hiển thị nguyên công thức và từng bước thế số trực tiếp trên giao diện.
4. **Thư viện Cáp Tùy chỉnh (`Local Storage`):** Cho phép kỹ sư chỉnh sửa thông số catalogue (Cadivi, LS Vina, Nexans) và lưu cục bộ trên trình duyệt.
5. **Bài tập Tình huống Đào tạo (`Training Mode`):** Tích hợp sẵn 4 tình huống thực tế dễ mắc sai lầm khi thiết kế.

## Hướng dẫn Host miễn phí lên GitHub Pages trong 1 phút
1. Đăng nhập tài khoản **GitHub** và tạo một Repository mới (ví dụ: `mep-cable-sizing-lab`, để chế độ **Public**).
2. Tải tệp `index.html` (và `README.md`) lên thư mục gốc của Repository.
3. Vào mục **Settings** → **Pages** (thanh menu bên trái).
4. Tại mục **Build and deployment** → **Source**, chọn **Deploy from a branch** → chọn nhánh **`main`** và thư mục **`/ (root)`** → nhấn **Save**.
5. Chờ khoảng 30–60 giây, GitHub sẽ cung cấp đường link trang web công khai dạng `https://<ten-tai-khoan>.github.io/mep-cable-sizing-lab/`.
