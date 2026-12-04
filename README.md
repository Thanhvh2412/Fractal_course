# LIVING FRACTAL — Sách sống Hình học Fractal

Ứng dụng web tĩnh gồm hai không gian liên kết trong cùng một website:

- **Độc giả:** `https://thanhvh2412.github.io/Fractal_course/`
- **Tác giả (đường dẫn chính):** `https://thanhvh2412.github.io/Fractal_course/#tac-gia`
- **Tác giả (đường dẫn tiện dụng):** `https://thanhvh2412.github.io/Fractal_course/tac-gia.html`

Hai không gian đọc và biên tập dùng chung ứng dụng. `tac-gia.html` chuyển người dùng đến vùng biên tập trong `index.html`.

> Các URL trên là URL dự kiến. Chúng chỉ hoạt động sau khi tải mã nguồn lên đúng repository và bật GitHub Pages.

## Cách đưa lên GitHub bằng giao diện web

1. Tải ZIP và giải nén trên máy tính.
2. Mở repository `https://github.com/Thanhvh2412/Fractal_course`.
3. Chọn nhánh `main` (hoặc nhánh mặc định đang dùng).
4. Chọn **Add file → Upload files**.
5. Mở thư mục vừa giải nén, chọn và kéo **toàn bộ tệp bên trong** lên GitHub. Không tải nguyên tệp ZIP lên repository.
6. Đảm bảo `index.html`, `styles.css`, `app.js`, `.nojekyll` nằm ngay ở thư mục gốc của repository (cùng cấp với README, không nằm sâu trong một thư mục con).
7. Nhập thông điệp commit, ví dụ `Add Living Fractal book`, rồi chọn **Commit changes**.
8. Vào **Settings → Pages**.
9. Ở **Build and deployment**, chọn **Deploy from a branch**; chọn branch `main` và folder `/(root)`, sau đó **Save**.
10. Chờ GitHub Pages triển khai xong rồi mở URL độc giả hoặc tác giả ở đầu tài liệu.

Tài liệu chính thức: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Chạy thử

Mở `index.html` bằng Chrome, Edge, Firefox hoặc Safari.

## Chức năng hiện có

- Giao diện đọc sách responsive, mục lục, tìm kiếm bài, tăng/giảm cỡ chữ, nền sáng/tối.
- Hiệu ứng lật trang và tiếng giấy sột soạt tổng hợp bằng Web Audio.
- Bàn biên tập: thêm/sửa/xóa bài, trạng thái bản nháp/xuất bản, hồ sơ tác giả.
- Nhúng âm thanh từ URL audio/MP3 và video YouTube.
- Lưu dữ liệu trong `localStorage`; xuất/nhập JSON để sao lưu và chuyển nội dung.

## Lưu ý quan trọng về quyền tác giả và đồng bộ

Đây là **bản MVP thử nghiệm**, chưa có xác thực tài khoản hoặc cơ sở dữ liệu dùng chung:

1. `#tac-gia` và `tac-gia.html` chỉ mở vùng biên tập, **không phải cơ chế bảo vệ bằng mật khẩu**. Ai biết đường dẫn đều có thể mở bàn biên tập; không nên coi đây là khu vực riêng tư.
2. Dữ liệu lưu trong `localStorage` chỉ nằm trên trình duyệt/thiết bị đã nhập. Bài viết tác giả thêm tại máy cá nhân **không tự động đồng bộ** sang thiết bị độc giả khác.
3. Muốn cập nhật nội dung cho mọi độc giả, cần xuất bản nội dung đã biên tập thành mã nguồn/dữ liệu và tải cập nhật lên GitHub, hoặc phát triển thêm xác thực tác giả và cơ sở dữ liệu trực tuyến.
4. Không nhập thông tin nhạy cảm hoặc tài liệu chưa công bố vào bản công khai này.

## Cấu trúc tệp

- `index.html` — trang đọc sách và vùng biên tập tác giả.
- `tac-gia.html` — đường dẫn riêng tiện dụng, chuyển tới `index.html#tac-gia`.
- `styles.css` — giao diện, hiệu ứng và responsive.
- `app.js` — nội dung mẫu, biên tập, lưu trữ, âm thanh và video.
- `.nojekyll` — tắt xử lý Jekyll mặc định của GitHub Pages.
