# Chạm Hoa — Website Bán Hoa Tươi Trực Tuyến

## 1. Mô tả dự án
Chạm Hoa là website bán hoa tươi trực tuyến (Front-end) được xây dựng cho đồ án môn học của Nhóm 4 — Học viện Ngân hàng. Website cho phép người dùng xem các mẫu hoa theo chủ đề (Tình yêu, Tốt nghiệp, Khai trương), tìm kiếm, lọc sản phẩm, xem chi tiết bó hoa, quản lý giỏ hàng và danh sách yêu thích.

- **Link Demo:** `[Điền link GitHub Pages hoặc link demo của nhóm tại đây]`

## 2. Thành viên và phân công công việc

| STT | Họ và tên | Công việc phụ trách |
| :---: | :--- | :--- |
| 1 | Lê Minh Hà | Trang chủ (`index.html`), Header/Footer, Pop-up ưu đãi, Đăng nhập/Đăng ký giả lập, liên kết điều hướng sang trang sản phẩm |
| 2 | Vũ Bảo Hân | `[Điền phần việc phụ trách]` |
| 3 | Nguyễn Kim Chi | `[Điền phần việc phụ trách]` |
| 4 | Ngô Thị Linh Chi | `[Điền phần việc phụ trách]` |

## 3. Các chức năng chính

**Trang chủ (`index.html`)**
- Hiển thị banner, thanh cam kết dịch vụ, khám phá theo chủ đề, top hoa bán chạy, ưu đãi tuần này và bài viết tin tức.
- Điều hướng trực tiếp từ các chủ đề, mục bán chạy hoặc ưu đãi sang đúng danh mục tại trang Cửa hàng thông qua `localStorage`.
- Tích hợp pop-up khuyến mãi và modal Đăng nhập / Đăng ký (lưu tài khoản giả lập bằng `localStorage`).

**Cửa hàng (`products.html`)**
- Lọc sản phẩm theo danh mục (Tất cả, Hoa Tình Yêu, Hoa Tốt Nghiệp, Hoa Khai Trương, Top Bán Chạy, Khuyến Mãi).
- Tìm kiếm theo tên bó hoa, màu sắc và loài hoa.
- Sắp xếp sản phẩm theo giá tăng dần, giảm dần hoặc mặc định.

**Chi tiết sản phẩm (`chi-tiet-sp.html`)**
- Tải thông tin chi tiết bó hoa theo tham số `id` trên URL, tự động tính và hiển thị giá sau giảm.
- Gợi ý sản phẩm tương tự cùng dịp tặng.
- Chọn số lượng, thêm vào giỏ hàng và lưu vào danh sách yêu thích.

**Các trang khác**
- Giỏ hàng (`cart.html`), Danh sách yêu thích (`yeu-thich.html`), Tin tức (`news.html`), Giới thiệu (`about.html`), Liên hệ (`contact.html`), hỗ trợ chat (`chat.js`) và các trang hướng dẫn/chính sách.

## 4. Công nghệ sử dụng
- **Ngôn ngữ:** HTML5, CSS3, JavaScript (ES6)
- **Thư viện & Framework:** Bootstrap 4, jQuery 3.5, Font Awesome 5
- **Font chữ:** Google Fonts (`Nunito`, `Playfair Display`)
- **Lưu trữ phía trình duyệt:** `localStorage` (lưu giỏ hàng, danh sách yêu thích, tài khoản giả lập, danh mục và từ khóa tìm kiếm)

## 5. Hướng dẫn chạy dự án
1. Tải mã nguồn về máy hoặc clone repository:
   ```bash
   git clone [Điền link repository GitHub của nhóm tại đây]
   ```
2. Mở thư mục dự án bằng Visual Studio Code.
3. Mở file `index.html` trực tiếp trên trình duyệt hoặc chạy bằng tiện ích **Live Server** trong VS Code.

## 6. Nguồn thư viện, hình ảnh và tài nguyên tham khảo
- **Bootstrap 4.5.2:** https://getbootstrap.com/
- **jQuery 3.5.1:** https://jquery.com/
- **Popper.js 1.16.1:** https://popper.js.org/
- **Font Awesome 5.15.1 (Biểu tượng):** https://fontawesome.com/
- **Google Fonts (`Nunito`, `Playfair Display`):** https://fonts.google.com/
- **Hình ảnh sản phẩm & banner:** `[Điền nguồn ảnh nhóm bạn đã lấy, ví dụ: Pinterest, Unsplash, Canva...]`
- **Tài liệu tham khảo kỹ thuật:** MDN Web Docs (https://developer.mozilla.org/), W3Schools (https://www.w3schools.com/)
