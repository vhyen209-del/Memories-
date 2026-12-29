# HƯỚNG DẪN & GIỚI THIỆU CHI TIẾT TRANG WEB
**Chủ đề:** Cẩm nang học tập & Góc kỷ niệm 12A2 – THPT Lê Duẩn, Tây Ninh
**Môn học:** Tin học 12 (Sản phẩm TX1 – Học kỳ 2)
**Giáo viên hướng dẫn:** Thầy Minh Thiện

---

## 1. Cấu trúc thư mục sản phẩm
- `index.html`: File giao diện và nội dung chính của trang web.
- `style.css`: File định dạng giao diện, màu sắc, bố cục (CSS) tách riêng, tương thích cả máy tính và điện thoại.
- `HUONG_DAN_GIOI_THIEU.md`: Tài liệu mô tả và hướng dẫn sử dụng chi tiết về trang web.

## 2. Danh sách các yêu cầu đã đáp ứng đầy đủ
1. **Định dạng chữ:** Sử dụng các thẻ `<h1>`, `<h2>`, `<h3>`, `<strong>`, `<em>`, `<u>`, `<mark>`, `<code>`.
2. **Danh sách:** Có cả danh sách không thứ tự (`<ul>`) và danh sách có thứ tự (`<ol>`).
3. **Bảng:** Bảng kế hoạch ôn tập tuần (`<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`).
4. **Form (Biểu mẫu):** Form góp ý & đăng ký nhận tài liệu (`<form>`, `<input>`, `<select>`, `<textarea>`, `<button>`).
5. **Iframe:** Nhúng bản đồ khu vực Tây Ninh bằng thẻ `<iframe>`.
6. **CSS:** Liên kết file ngoài `style.css`, dùng tông màu xanh lá dịu mắt, bố cục dạng thẻ (card) rõ ràng và responsive.
7. **Liên kết trường:** Đã gắn link chính thức đến `http://thptleduan.giaoductayninh.vn/`.
8. **Đa phương tiện:**
   - **Hình ảnh:** 2 hình ảnh minh họa trong mục thư viện ảnh (`<figure>`, `<img>`, `<figcaption>`).
   - **Nhạc (Audio):** Trình phát nhạc nền (`<audio controls>`).
   - **Video:** Trình phát video HTML5 (`<video controls>`).
9. **Thông tin tác giả:** Có mục riêng ghi rõ tên học sinh, lớp, giáo viên và liên kết nhà trường.

## 3. Hướng dẫn cách đăng lên GitHub Pages để nộp bài
1. Đăng nhập tài khoản GitHub của nhóm.
2. Tạo một Repository mới (hoặc dùng repo cũ), chọn chế độ **Public**.
3. Chọn **Add file → Upload files**, kéo thả cả 3 file (`index.html`, `style.css`, `HUONG_DAN_GIOI_THIEU.md`) vào rồi bấm **Commit changes**.
4. Vào mục **Settings → Pages → Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `/ (root)` → bấm **Save**.
5. Chờ 1–2 phút, copy đường link `https://ten-cua-ban.github.io/ten-repo/` dán vào Google Sheet `web 12a2` của thầy.

## 4. Lưu ý trước khi nộp
- Mở file `index.html` bằng Notepad (hoặc VS Code), tìm dòng `[Điền tên bạn cùng nhóm tại đây]` và thay bằng tên bạn làm chung nhóm.
