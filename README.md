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

## 6. Nguồn thư viện, hình ảnh, biểu tượng và mã nguồn tham khảo

### Thư viện & Font chữ
- **Bootstrap 4.5.2** (hệ thống lưới, Navbar, Card, Modal): https://getbootstrap.com/docs/4.5/
- **jQuery 3.5.1** (xử lý sự kiện và hiệu ứng giao diện): https://jquery.com/
- **Popper.js 1.16.1** (hỗ trợ vị trí thành phần của Bootstrap): https://popper.js.org/
- **Google Fonts** (`Nunito`, `Playfair Display`): https://fonts.google.com/

### Biểu tượng (Icons)
- **Font Awesome 5.15.1 Free** (các icon đồng hồ, điện thoại, giỏ hàng, tìm kiếm, tài khoản, cam kết dịch vụ, mạng xã hội): https://fontawesome.com/

### Hình ảnh
- **Logo và Banner khuyến mãi (`logo 4.png`, `banner-dai.jpg`, `popopp.png`):** Tự thiết kế trên Canva (https://www.canva.com/) *[sửa lại nếu nhóm bạn dùng công cụ khác]*
- **Ảnh sản phẩm hoa và chủ đề (`sp1.jpg` – `sp9.jpg`, `cat1.jpg` – `cat3.jpg`):** `[Điền nguồn ảnh cụ thể, ví dụ: Pinterest / Unsplash / tên trang web lấy ảnh]`
- **Ảnh bài viết tin tức (`news1.jpg` – `news3.jpg`):** `[Điền nguồn ảnh cụ thể]`

### Đoạn mã & Tài liệu tham khảo
- **Cấu trúc Navbar, Modal Đăng nhập/Đăng ký và Pop-up:** Tham khảo từ tài liệu chính thức của Bootstrap 4 (https://getbootstrap.com/docs/4.5/components/modal/ và https://getbootstrap.com/docs/4.5/components/navbar/).
- **Lưu trữ dữ liệu bằng `localStorage` và đọc tham số URL (`URLSearchParams`):** Tham khảo cú pháp từ MDN Web Docs (https://developer.mozilla.org/) và W3Schools (https://www.w3schools.com/).
- **Công cụ hỗ trợ debug và tối ưu giao diện:** Gemini AI (hỗ trợ xử lý lỗi xung đột bộ lọc `localStorage`, cố định thanh Top Bar `sticky-top`, giả lập luồng đăng nhập và kiểm tra lỗi thẻ HTML).
