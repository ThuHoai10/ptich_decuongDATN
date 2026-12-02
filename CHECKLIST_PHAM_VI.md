# 📋 Checklist Phạm Vi & Triển Khai ĐATN (v1.0)

> **Đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter  
> **Đơn vị:** Trường Đại học Thủy Lợi – Khoa Công nghệ Thông tin  
> **Giáo viên hướng dẫn:** TS. Đỗ Oanh Cương  
> **Trạng thái tài liệu:** Tổng hợp từ *Bản tóm tắt đề cương ĐATN* (kèm các hạng mục cần nhóm thống nhất chi tiết khi triển khai)

---

## 1. Tóm Tắt Mục Tiêu Cốt Lõi

| Hạng mục | Nội dung từ đề cương |
| :--- | :--- |
| **Bài toán cần giải quyết** | Xây dựng một nền tảng thương mại điện tử B2C chuyên cung cấp sản phẩm công nghệ (điện thoại thông minh, máy tính, thiết bị gia dụng thông minh, phụ kiện). Hệ thống giải quyết việc thiết kế giao diện trực quan đa thiết bị/trình duyệt; lưu trữ và hiển thị dữ liệu sản phẩm, người dùng, tồn kho; tích hợp tìm kiếm, giỏ hàng, thanh toán, đánh giá sản phẩm, đăng ký/đăng nhập và quản lý đơn hàng. |
| **Đối tượng sử dụng** | 1. **Khách hàng (B2C End-user):** Người tiêu dùng tìm kiếm, xem thông tin/thông số kỹ thuật và mua sắm thiết bị công nghệ trực tuyến.<br>2. **Quản trị viên / Doanh nghiệp (Admin/Seller):** Bộ phận quản lý danh mục, sản phẩm, giá cả, hàng tồn kho, xử lý đơn hàng và hỗ trợ khách hàng. |
| **Giá trị chính** | - **Với khách hàng:** Trải nghiệm mua sắm trực tuyến thuận tiện, trực quan, đáng tin cậy; dễ tra cứu thông số kỹ thuật và nhận hỗ trợ.<br>- **Với doanh nghiệp/nhà bán hàng:** Tận dụng xu hướng mua sắm trực tuyến để trưng bày, bán sản phẩm công nghệ hiệu quả; quản lý tập trung sản phẩm, tồn kho và đơn hàng. |

---

## 2. Checklist 3 Trụ Cột Kỹ Thuật

> **Lưu ý:** Những mục gắn nhãn *(Đề cương chưa chỉ định chi tiết)* là các quyết định kỹ thuật cần nhóm họp chốt sớm để đồng bộ repo trên GitHub.

### 2.1. Công nghệ (Tech Stack)

| Nhóm công nghệ | Công nghệ / Công cụ | Nguồn / Ghi chú | Tiến độ |
| :--- | :--- | :--- | :--- |
| **Frontend Language** | Dart | Theo đề cương | - [ ] Chốt phiên bản Dart SDK cho cả nhóm |
| **Frontend Framework** | Flutter (trọng tâm Flutter Web) | Theo đề cương & tài liệu tham khảo | - [ ] Khởi tạo project Flutter & bật cấu hình Web |
| **Backend Language** | PHP | Theo đề cương | - [ ] Chốt phiên bản PHP (khuyến nghị PHP 8.x) & chuẩn API (Pure PHP hoặc Laravel/Slim) *(Đề cương chưa chỉ định chi tiết)* |
| **Cơ sở dữ liệu** | MySQL / MariaDB (quản trị qua **phpMyAdmin**) | Đề cương ghi dùng *phpMyAdmin* để lưu trữ | - [ ] Thiết kế ERD & khởi tạo database trên phpMyAdmin |
| **Thư viện Flutter bổ trợ** | State Management (`Provider`/`Riverpod`/`BLoC`), HTTP (`dio`/`http`), Routing (`go_router`), Local Storage (`shared_preferences`) | *(Đề cương chưa chỉ định chi tiết)* | - [ ] Thống nhất danh sách packages trong `pubspec.yaml` |
| **Thư viện/Công cụ PHP bổ trợ** | `PDO`/`MySQLi`, xác thực (`JWT` hoặc Session), CORS middleware, Composer | *(Đề cương chưa chỉ định chi tiết)* | - [ ] Cấu hình kết nối DB (`PDO`) & xử lý JSON response/CORS |
| **Môi trường Dev & Test** | VS Code / Android Studio, XAMPP / Laragon / Docker, Postman, Git/GitHub | *(Đề cương chưa chỉ định chi tiết)* | - [ ] Thiết lập môi trường chạy local đồng nhất cho các thành viên |

---

### 2.2. Hạ tầng & API

#### Kiến trúc hệ thống & Triển khai
- [ ] **Kiến trúc tổng thể (Client–Server):** Tách biệt **Flutter Web (Frontend)** giao tiếp qua HTTP/REST API với **PHP Backend** và **MySQL/MariaDB (phpMyAdmin)** *(suy ra trực tiếp từ 3 thành phần công nghệ trong đề cương)*.
- [ ] **Thiết kế CSDL:** Hoàn thiện các bảng cốt lõi (`users`, `categories`, `products`, `carts`/`cart_items`, `orders`, `order_items`, `reviews`, `support_tickets`...).
- [ ] **Bảo mật cơ bản:** Mã hóa mật khẩu (`password_hash`), chống SQL Injection (Prepared Statements), cấu hình CORS cho Flutter Web gọi PHP API.
- [ ] **Dịch vụ bên thứ ba *(Đề cương chưa chỉ định)*:**
  - [ ] Chốt phương án lưu trữ ảnh sản phẩm (lưu trên server PHP hay dịch vụ ngoài như Cloudinary/Firebase Storage).
  - [ ] Chốt phương án thanh toán (chỉ COD cho v1.0 hay tích hợp Sandbox VNPay/MoMo).
  - [ ] Chốt kênh gửi Email / Live Chat (SMTP Gmail/Mailtrap, widget chat bên thứ 3 hoặc form liên hệ nội bộ).
- [ ] **Phương án triển khai (Deployment) *(Đề cương chỉ nêu mục tiêu "Website hoạt động, đã được triển khai và có thể truy cập")*:**
  - [ ] Build production Flutter Web (`flutter build web`).
  - [ ] Chốt hạ tầng hosting cho PHP + MySQL + Flutter Web (VPS / Shared Hosting / Cloud) và tên miền/HTTPS.
  - [ ] Kiểm thử tương thích trên các trình duyệt phổ biến (Chrome, Edge, Safari/Mobile browser).

#### Danh sách các nhóm API chính cần xây dựng (PHP Backend)

| Nhóm API | Các Endpoint / Nghiệp vụ chính | Tiến độ |
| :--- | :--- | :--- |
| **1. Auth & Account** | Đăng ký (`POST /register`), Đăng nhập (`POST /login`), Lấy/cập nhật thông tin tài khoản (`GET/PUT /profile`) | - [ ] Hoàn thành & test Postman |
| **2. Categories & Products** | Lấy danh sách danh mục; CRUD danh mục (Admin); Lấy danh sách sản phẩm (phân trang, tìm kiếm, lọc theo danh mục); Xem chi tiết sản phẩm (ảnh, mô tả, thông số kỹ thuật, tồn kho); CRUD sản phẩm (Admin) | - [ ] Hoàn thành & test Postman |
| **3. Cart (Giỏ hàng)** | Lấy giỏ hàng hiện tại, Thêm sản phẩm vào giỏ, Cập nhật số lượng, Xóa sản phẩm khỏi giỏ | - [ ] Hoàn thành & test Postman |
| **4. Order & Checkout** | Tạo đơn hàng (kiểm tra & trừ tồn kho), Xem lịch sử đơn hàng của khách, Xem & cập nhật trạng thái đơn hàng (Admin) | - [ ] Hoàn thành & test Postman |
| **5. Reviews (Đánh giá)** | Lấy danh sách đánh giá theo sản phẩm, Gửi đánh giá/nhận xét mới | - [ ] Hoàn thành & test Postman |
| **6. Support / Contact** | Gửi yêu cầu hỗ trợ / liên hệ (hoặc API tin nhắn chat nếu triển khai chat trực tuyến) | - [ ] Hoàn thành & test Postman |

---

### 2.3. UI/UX (Màn hình & Luồng giao diện theo vai trò)

#### Vai trò 1: Khách hàng (Customer / Guest)
- [ ] **Trang chủ (Home):** Banner, danh mục thiết bị công nghệ (Điện thoại, Máy tính, Gia dụng thông minh, Phụ kiện), danh sách sản phẩm nổi bật.
- [ ] **Tìm kiếm & Danh sách sản phẩm:** Thanh tìm kiếm từ khóa, lọc theo danh mục, hiển thị thẻ sản phẩm (ảnh, tên, giá, trạng thái còn hàng).
- [ ] **Chi tiết sản phẩm:** Gallery hình ảnh, mô tả, bảng thông số kỹ thuật, giá, số lượng tồn kho, nút *Thêm vào giỏ hàng*, khu vực xem & viết đánh giá.
- [ ] **Đăng ký / Đăng nhập:** Form đăng ký tài khoản mới, form đăng nhập, validation dữ liệu đầu vào.
- [ ] **Quản lý tài khoản:** Xem/cập nhật thông tin cá nhân, xem danh sách & trạng thái đơn hàng đã đặt.
- [ ] **Giỏ hàng (Cart):** Danh sách sản phẩm đã chọn, tăng/giảm số lượng, xóa item, tạm tính tổng tiền, nút tiến hành thanh toán.
- [ ] **Thanh toán / Đặt hàng (Checkout):** Nhập địa chỉ/SĐT nhận hàng, chọn phương thức thanh toán, tóm tắt đơn hàng, màn hình xác nhận đặt hàng thành công.
- [ ] **Hỗ trợ khách hàng:** Kênh tương tác/hỗ trợ (chat trực tuyến, thông tin email/điện thoại hoặc form gửi yêu cầu).

#### Vai trò 2: Quản trị viên / Nhà bán hàng (Admin / Seller)
- [ ] **Đăng nhập quản trị:** Màn hình/luồng phân quyền truy cập trang quản trị.
- [ ] **Quản lý danh mục:** Danh sách, thêm, sửa, xóa danh mục sản phẩm.
- [ ] **Quản lý sản phẩm & Tồn kho:** Danh sách sản phẩm, form thêm/sửa thông tin (tên, danh mục, giá, số lượng tồn kho, mô tả, thông số kỹ thuật, upload ảnh), xóa/ẩn sản phẩm.
- [ ] **Quản lý đơn hàng:** Danh sách đơn hàng, xem chi tiết đơn, cập nhật trạng thái xử lý (Chờ xác nhận → Đang giao → Hoàn thành / Đã hủy).
- [ ] **Quản lý hỗ trợ / đánh giá *(tùy tiến độ)*:** Xem phản hồi/yêu cầu hỗ trợ từ khách hàng.

---

## 3. Phân Loại Phạm Vi Phiên Bản v1.0 (Quy Tắc MoSCoW)

### 🔴 Must-have (Bắt buộc có để chạy được MVP v1.0)
*Nhóm tính năng cốt lõi để hệ thống hoạt động trọn vẹn luồng mua – bán B2C và đáp ứng yêu cầu tối thiểu của đề cương.*

- [ ] **M1.** Hệ thống CSDL MySQL (quản trị qua phpMyAdmin) cho người dùng, danh mục, sản phẩm, giỏ hàng, đơn hàng.
- [ ] **M2.** Đăng ký, đăng nhập và phân quyền cơ bản (Khách hàng / Admin).
- [ ] **M3.** Trang chủ & Danh sách sản phẩm theo danh mục sản phẩm công nghệ.
- [ ] **M4.** Tìm kiếm sản phẩm theo tên/từ khóa.
- [ ] **M5.** Trang chi tiết sản phẩm (hình ảnh, mô tả, thông số kỹ thuật, giá, tình trạng tồn kho).
- [ ] **M6.** Quản lý giỏ hàng (thêm, cập nhật số lượng, xóa sản phẩm).
- [ ] **M7.** Luồng đặt hàng & thanh toán cơ bản (tạo đơn, kiểm tra/trừ tồn kho, thanh toán COD) + Lịch sử đơn hàng của khách.
- [ ] **M8.** Giao diện & API quản trị cho Admin: CRUD danh mục, CRUD sản phẩm/tồn kho, xem & cập nhật trạng thái đơn hàng.
- [ ] **M9.** Triển khai website (Flutter Web + PHP API + MySQL) hoạt động ổn định, truy cập được qua trình duyệt.

### 🟡 Should-have (Nên có nếu kịp tiến độ)
*Các tính năng đã được đề cập trong đề cương giúp tăng trải nghiệm và hoàn thiện đồ án, ưu tiên làm ngay sau khi xong Must-have.*

- [ ] **S1.** Tính năng đánh giá sản phẩm (hiển thị danh sách đánh giá, cho phép khách hàng gửi đánh giá/số sao).
- [ ] **S2.** Trang quản lý hồ sơ tài khoản người dùng (cập nhật thông tin cá nhân, đổi mật khẩu).
- [ ] **S3.** Bộ lọc và sắp xếp nâng cao (lọc theo khoảng giá, danh mục con/hãng, sắp xếp giá tăng/giảm).
- [ ] **S4.** Tối ưu Responsive UI cho cả màn hình Desktop và Mobile browser.
- [ ] **S5.** Kênh hỗ trợ khách hàng cơ bản (trang/form gửi yêu cầu hỗ trợ qua email + hiển thị thông tin liên hệ).

### 🟢 Could-have (Tính năng mở rộng làm đẹp / tối ưu thêm)
*Chỉ thực hiện khi toàn bộ Must-have và Should-have đã ổn định và test kỹ.*

- [ ] **C1.** Chat trực tuyến (Live Chat) hỗ trợ khách hàng theo thời gian thực.
- [ ] **C2.** Tích hợp cổng thanh toán trực tuyến môi trường Sandbox (VD: VNPay / MoMo).
- [ ] **C3.** Trang Dashboard thống kê cho Admin (tổng doanh thu, số lượng đơn hàng, sản phẩm sắp hết hàng).
- [ ] **C4.** Danh sách sản phẩm yêu thích (Wishlist) và mã giảm giá/khuyến mãi.

### ⚪ Won't-have (Chưa làm trong phạm vi v1.0)
*Nằm ngoài phạm vi bản v1.0 để tránh quá tải tiến độ đồ án (có thể đưa vào mục "Hướng phát triển" trong báo cáo).*

- [ ] **W1.** Mô hình sàn đa nhà bán hàng (Multi-vendor Marketplace — nhiều shop cùng đăng ký bán).
- [ ] **W2.** Đóng gói và phát hành ứng dụng Native lên App Store / Google Play (v1.0 tập trung bản Web hoạt động theo *Kết quả dự kiến*).
- [ ] **W3.** Tích hợp tự động với API đơn vị vận chuyển bên thứ 3 (GHN, GHTK, Viettel Post...).
- [ ] **W4.** Hệ thống gợi ý sản phẩm bằng AI / Chatbot AI tự động.
