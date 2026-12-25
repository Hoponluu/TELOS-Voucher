# Landing voucher TELOS Academy: bàn giao cho Claude Code

Việc cần làm: đưa trang này lên một địa chỉ https công khai. Khách quét QR ở nơi công cộng bằng điện thoại, chọn voucher rồi nhắn Zalo. Trang đã chạy được, chỉ cần deploy, không cần viết lại.

## Cấu trúc
- `index.html`: toàn bộ HTML, CSS, JS. Trang tĩnh, không build, không thư viện, không backend, không lưu dữ liệu khách.
- `assets/fonts/`: Be Vietnam Pro (giấy phép OFL), tự host. `assets/mascot.webp`, `assets/og.png`, `favicon.svg`.
- Đường dẫn asset là tương đối, đặt ở thư mục con vẫn chạy (URL phải kết thúc bằng `/`).

## Hỏi founder trước khi deploy
1. Tên miền hoặc đường dẫn, và nơi host (Cloudflare Pages, Vercel, hosting của academy.telos.vn…). Không tự chọn tên miền.
2. Ba điểm nội dung còn treo. Không tự viết điều khoản, chỉ thêm khi founder trả lời:
   - Voucher Combo 3 khóa có cộng dồn với mức giảm 15% khi đăng ký 3 khóa không?
   - Có cặp voucher nào không được dùng chung không? Hiện khách chọn được hai voucher bất kỳ.
   - Hạn dùng của voucher.

## Các bước deploy
1. Chạy thử: `python3 -m http.server 8080`, mở `http://localhost:8080`.
2. Thay mọi `__SITE_URL__` trong `index.html` bằng địa chỉ thật, không có dấu `/` ở cuối. Kiểm tra lại: `grep -c __SITE_URL__ index.html` phải ra 0.
3. Đưa cả thư mục lên host như trang tĩnh: không có lệnh build, thư mục output là thư mục này. Không cần đưa `CLAUDE.md` lên.
4. Cache: `assets/*` để lâu, `index.html` để `no-cache` để sửa voucher là có hiệu lực ngay.
5. Chạy danh sách kiểm tra bên dưới trên địa chỉ thật, xong mới tạo QR.

## Ràng buộc kỹ thuật
- **Bắt buộc https.** Chép mã bằng Clipboard API và nghiêng máy đều cần ngữ cảnh bảo mật.
- **Không nhúng bằng iframe** (widget Elementor chẳng hạn): iframe chặn chép mã và cảm biến nghiêng. Nếu đăng trên WordPress, đặt thành thư mục tĩnh riêng.
- Nếu host có CSP: cho phép script và style nội tuyến. Nếu có Permissions-Policy: không chặn `clipboard-write`, `accelerometer`, `gyroscope`.
- `<script id="frag" type="x-shader">` là shader GLSL. Dòng `#version 300 es` phải là dòng đầu tiên, vì vậy không minify HTML (tắt cả Auto Minify của host).

## Sửa nội dung
Sửa trong khối `CONFIG` của `index.html`:
- `ZALO`: https://zalo.me/0949165064 (founder chốt)
- `MAX`: số voucher tối đa, hiện là 2. Đổi số này thì sửa cả câu mở đầu và `<legend>`.
- `VOUCHERS`: mã, mức ưu đãi, mô tả, màu nền (`ground`), hoa văn (`art`: combo, one, pair, rose), mực (`ink`: 0 sắc TELOS, 1 nhũ vàng).

Nút "Tìm hiểu các khóa học" ở footer dẫn tới https://academy.telos.vn.

## Hành vi phải giữ nguyên
- Chạm voucher = chọn và chép mã. Chọn 2 thì chép `MÃ_1, MÃ_2`. Chạm voucher thứ 3 thì báo đã đủ, không tự thay voucher cũ.
- Bấm Zalo khi chưa chọn: không mở Zalo, cuộn về voucher đầu tiên. Đã chọn: chép lại mã rồi mở Zalo trong cùng tab.
- Lựa chọn lưu trong sessionStorage, quay lại từ Zalo vẫn còn.
- Không tự chép được: hiện mã để chạm giữ. Không có WebGL: gradient tĩnh. Bật giảm chuyển động: tắt animation.

## Kiểm tra trên máy thật (sau khi lên https)
- [ ] iPhone: quét bằng Camera, và quét bằng Zalo (trình duyệt bên trong Zalo)
- [ ] Android: quét bằng Camera, và quét bằng Zalo
- [ ] Chọn 1 rồi 2 voucher, dán vào Zalo ra đúng mã
- [ ] Nút Zalo mở đúng người nhận 0949 165 064
- [ ] iPhone: bấm "Nghiêng điện thoại để đổi màu mực", cho phép, màu đổi khi nghiêng
- [ ] Không tràn ngang ở màn hình rộng 320px
- [ ] Gửi link vào một khung chat Zalo, ảnh xem trước hiện đúng

## QR
Chỉ tạo sau khi địa chỉ đã cố định, vì QR in ra không sửa được. Xuất SVG, mức sửa lỗi M trở lên, chừa lề trắng 4 ô, in tối thiểu 3 × 3 cm. Muốn đếm lượt quét theo địa điểm thì thêm `?dd=ten-dia-diem` vào link từng QR (trang bỏ qua tham số này) và xem ở thống kê của host.
