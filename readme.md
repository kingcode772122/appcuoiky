Họ và tên:
Trần Tiến Đạt-23810310322
Lê Tuấn Anh-23810310327
Nguyễn Văn An-23810310355


# Ứng dụng Quản lý Thư viện

Dự án cuối kỳ môn Lập trình thiết bị di động: xây dựng hệ thống thư viện gồm ứng dụng mobile cho người đọc, API backend, cơ sở dữ liệu MySQL kết hợp với firebase quản lý tài khoản cùng quên mật khẩu và plugin quản trị thư viện trên WordPress.
// phần phân công công việc bọn em để trong báo cáo ạ 
## Thành phần dự án

| Thư mục / file | Mô tả |
| --- | --- |
| `appcuoiky/` | Ứng dụng mobile React Native / Expo Router |
| `apithuvien/` | Backend ASP.NET Core Web API (.NET 8) |
| `puluginquanlythuvien/` | Plugin WordPress quản lý thư viện |
| `library_db.sql` | File cơ sở dữ liệu MySQL mẫu |(sử dụng bằng xamp)
| `imagedemo/` | Ảnh minh họa các màn hình và chức năng |
| `videodemo.mp4` | Video demo quá trình sử dụng ứng dụng |
| `BAO CAO CUOI KY LAP TRINH THIET BI DI DONG.pdf` | Báo cáo cuối kỳ |

## Công nghệ sử dụng

- Mobile: React Native, Expo, Expo Router, TypeScript, Firebase Auth, AsyncStorage.
- Backend: ASP.NET Core Web API .NET 8, Entity Framework Core, Pomelo MySQL, Firebase Admin SDK, JWT Bearer, MailKit, Swagger.
- Tìm kiếm: Elasticsearch / NEST.
- Database: MySQL.
- Quản trị: WordPress Plugin, PHP, AJAX, CSS/JS admin.



## Chức năng chính

### Ứng dụng mobile

- Đăng ký, đăng nhập bằng Firebase Authentication.(do đẩy lên git nên em xin phép tắt firebase trên trang chủ ạ )
- Quên mật khẩu và reset mật khẩu qua email(tính năng của firebase).
- Lưu phiên đăng nhập bằng AsyncStorage.
- Xem danh sách sách, sách mới phát hành, tất cả sách, sách yêu thích.
- Tìm kiếm sách theo từ khóa, lọc theo thể loại.(tìm kiếm thông minh với elasticsearch )
- Xem chi tiết sách: ảnh bìa, mô tả, năm xuất bản, số trang, ngôn ngữ, vị trí kệ, số lượng còn lại, sách liên quan.
- Thêm / xóa sách yêu thích.
- Gửi đánh giá và bình luận sách.
- Gửi yêu cầu mượn sách.(đợi admin duyệt)
- Xem trạng thái các yêu cầu mượn.
- Gia hạn sách đang mượn.
- Xem thông báo cá nhân.
- Xem và cập nhật hồ sơ cá nhân.
- Xác thực tài khoản bằng mã gửi qua email.(trực tiếp với thư viện mailkit trong c# bằng tài khoản email, apppassword của em nên em xin phép đổi ạ thầy xem demo qua ảnh , )
- Xem thông tin và quy định thư viện.

### Backend API

- Quản lý sách, chi tiết sách, sách liên quan, review sách.
- Đồng bộ dữ liệu sách sang Elasticsearch.
- Tìm kiếm sách bằng Elasticsearch.
- Quản lý thành viên, đăng ký tài khoản, đăng nhập, hồ sơ cá nhân.
- Quản lý mượn / trả / gia hạn sách.
- Quản lý yêu cầu đặt mượn sách.
- Quản lý thông báo của người dùng.
- Kiểm tra số lượng đánh giá của người dùng.
- Lấy thông tin thư viện từ bảng cài đặt.
- Gửi và xác nhận mã xác thực email.

Một số endpoint chính:

| Method | Endpoint | Chức năng |
| --- | --- | --- |
| `GET` | `/api/Books` | Lấy danh sách sách đang hoạt động |
| `GET` | `/api/Books/search?keyword=...&categoryId=...` | Tìm kiếm sách |
| `GET` | `/api/Books/detail/{id}` | Lấy chi tiết sách |
| `GET` | `/api/Books/related/{id}` | Lấy sách liên quan |
| `GET` | `/api/Books/reviews/{id}` | Lấy đánh giá của sách |
| `POST` | `/api/Books/reviews` | Thêm đánh giá sách |
| `POST` | `/api/Books/sync` | Đồng bộ sách sang Elasticsearch |
| `POST` | `/api/Members/register` | Đăng ký thành viên |
| `POST` | `/api/Members/login` | Đăng nhập |
| `GET` | `/api/Members/profile` | Lấy hồ sơ cá nhân |
| `PUT` | `/api/Members/update` | Cập nhật hồ sơ |
| `GET` | `/api/Loans/my` | Lấy sách / phiếu mượn của người dùng |
| `PUT` | `/api/Loans/renew/{id}` | Gia hạn phiếu mượn |
| `POST` | `/api/Reservations` | Tạo yêu cầu mượn sách |
| `GET` | `/api/Reservations/my` | Lấy yêu cầu mượn của người dùng |
| `DELETE` | `/api/Reservations/{id}` | Hủy yêu cầu mượn |
| `GET` | `/api/Notifications/my` | Lấy thông báo cá nhân |
| `GET` | `/api/Settings/library` | Lấy thông tin thư viện |
| `POST` | `/api/Verify/send` | Gửi mã xác thực email |
| `POST` | `/api/Verify/confirm` | Xác nhận mã xác thực |
| `GET` | `/api/Verify/status` | Kiểm tra trạng thái xác thực |

### Plugin quản trị WordPress

Plugin `Library Manager Pro` hỗ trợ quản trị thư viện trực tiếp trong WordPress Admin:

- Tổng quan thống kê: tổng sách, thành viên, phiếu mượn, quá hạn, tiền phạt.
- Quản lý sách, thêm sách mới, tác giả, thể loại, nhà xuất bản.
- Quản lý thành viên thư viện.
- Quản lý mượn / trả, gia hạn, phạt quá hạn.
- Quản lý yêu cầu mượn sách.
- Quản lý thông báo.
- Báo cáo và cài đặt thông số thư viện.
- Tự động gửi nhắc hạn trả sách theo lịch hằng ngày.

## Cơ sở dữ liệu

File `library_db.sql` chứa cấu trúc và dữ liệu mẫu cho hệ thống thư viện.

Các bảng chính:

- `wp_lib_books`: thông tin sách.
- `wp_lib_book_copies`: bản sao / mã vạch từng quyển sách.
- `wp_lib_authors`: tác giả.
- `wp_lib_book_authors`: liên kết sách và tác giả.
- `wp_lib_categories`: thể loại.
- `wp_lib_publishers`: nhà xuất bản.
- `wp_lib_members`: thành viên thư viện.
- `wp_lib_loans`: phiếu mượn / trả.
- `wp_lib_reservations`: yêu cầu mượn sách.
- `wp_lib_notifications`: thông báo.
- `wp_lib_reviews`: đánh giá sách.
- `wp_lib_fines`: tiền phạt.
- `wp_lib_settings`: cấu hình thư viện.

Database cũng có view và trigger phục vụ thống kê sách, phiếu mượn đang hoạt động, phiếu quá hạn và tự động cập nhật điểm đánh giá trung bình.

## Hướng dẫn cài đặt và chạy

### 1. Chuẩn bị database

1. Mở MySQL / phpMyAdmin.
2. Tạo database mới, ví dụ `library_db`.
3. Import file `library_db.sql`.
4. Kiểm tra các bảng `wp_lib_books`, `wp_lib_members`, `wp_lib_loans`, `wp_lib_reservations`.

### 2. Chạy backend API

Vào thư mục API:

```bash
cd apithuvien/apithuvien
dotnet restore
dotnet run
```

API mặc định chạy tại:

```text
http://localhost:5002
```

Nếu chạy trên điện thoại thật qua Expo Go, cần đổi IP trong `appcuoiky/services/urlapi.js` thành IP máy đang chạy backend:

```js
export const API_URL = "http://<IP_MAY_TINH>:5002";
```

Các cấu hình cần kiểm tra trước khi chạy:

- Connection string MySQL trong `appsettings.json`.
- File Firebase Admin SDK: `firebase-adminsdk.json`.( em xin phép hủy  project khi đẩy lên github ạ )
- Cấu hình email SMTP trong `EmailSettings`.(tương tự )
- Elasticsearch chạy tại `http://localhost:9200` nếu dùng chức năng tìm kiếm.

### 3. Chạy ứng dụng mobile

Vào thư mục mobile:

```bash
cd appcuoiky
npm install ( để tải file module)
npm start
```

Sau đó:

- Dùng Expo Go trên điện thoại để quét QR code.
- Hoặc chạy Android emulator:

```bash
npm run android
```

### 4. Cài plugin WordPress

1. Copy thư mục `puluginquanlythuvien` vào thư mục plugin của WordPress:

```text
wp-content/plugins/puluginquanlythuvien
```

2. Vào WordPress Admin > Plugins.
3. Kích hoạt plugin `Library Manager Pro`.
4. Import database `library_db.sql` nếu chưa có dữ liệu.
5. Vào menu `Thư Viện` trong WordPress Admin để quản lý sách, thành viên, mượn trả và báo cáo.

## Cấu trúc thư mục

```text
.
├── apithuvien/
│   └── apithuvien/
│       ├── Controllers/
│       ├── Data/
│       ├── Models/
│       ├── Services/
│       └── Program.cs
├── appcuoiky/
│   ├── app/
│   ├── assets/
│   ├── components/
│   ├── configfirebase/
│   ├── services/
│   └── package.json
├── puluginquanlythuvien/
│   ├── assets/
│   ├── templates/
│   └── library-manager-pro.php
├── imagedemo/
├── library_db.sql
├── videodemo.mp4
└── readme.md
```

## Ảnh demo

### Đăng nhập, đăng ký, tài khoản

![Đăng nhập](imagedemo/dangnhap.jpg)

![Đăng ký](imagedemo/dangky.jpg)

![Quên mật khẩu](imagedemo/quenmk.jpg)

![Reset password](imagedemo/resetpassword.jpg)

![Tài khoản](imagedemo/taikhoan.jpg)

![Hồ sơ](imagedemo/hoso.jpg)

### Trang chủ và danh sách sách

![Trang chủ](imagedemo/home.jpg)

![Tất cả sách](imagedemo/tatcasach.jpg)

![Sách mới phát hành](imagedemo/sachmoiphathanh.jpg)

![Thể loại sách](imagedemo/theloaisach.jpg)

![Tìm kiếm](imagedemo/timkiem.jpg)

![Thông tin sách](imagedemo/thongtinsach.jpg)

### Yêu thích, bình luận, mượn sách

![Sách yêu thích](imagedemo/sachyeuthich.jpg)

![Sách yêu thích SQL](imagedemo/sachyeuthichsql.jpg)

![Bình luận](imagedemo/binhluan.jpg)

![Mượn sách](imagedemo/muonsach.jpg)

![Trang chủ mượn sách](imagedemo/trangchumuonsach.jpg)

### Thông báo và xác thực

![Thông báo](imagedemo/thongbao.jpg)

![Notification email](imagedemo/notificationemail.jpg)

![Xác thực](imagedemo/xacthuc.jpg)

![Gửi mã xác thực](imagedemo/guimaxacthuc.jpg)

![Nhập mã xác thực](imagedemo/nhapmaxacthuc.jpg)

![Xác thực tài khoản](imagedemo/xacthuctk.jpg)

![Xác thực thành công](imagedemo/xacthuctkthanhcong.jpg)

### Hệ thống và quản trị

![Thông tin thư viện](imagedemo/thongtinthuvien.jpg)

![Lưu tài khoản trên Firebase](imagedemo/luutktrenfirebase.jpg)

![Elasticsearch](imagedemo/elasticsearch.jpg)

![Admin quản lý](imagedemo/aminquanly.jpg)

## Video và báo cáo

- Video demo: [videodemo.mp4](videodemo.mp4)
- Báo cáo PDF: [BAO CAO CUOI KY LAP TRINH THIET BI DI DONG.pdf](BAO%20CAO%20CUOI%20KY%20LAP%20TRINH%20THIET%20BI%20DI%20DONG.pdf)

## Ghi chú

- Không nên đưa file cấu hình chứa mật khẩu thật, SMTP password hoặc Firebase Admin SDK lên repository công khai.
- Nếu app mobile không gọi được API, kiểm tra lại IP trong `appcuoiky/services/urlapi.js`, firewall Windows và việc backend đã chạy ở port `5002`.
- Nếu tìm kiếm không có kết quả, chạy Elasticsearch trước rồi gọi endpoint `/api/Books/sync` để đồng bộ dữ liệu sách.
## link figma giao diện 
(https://www.figma.com/design/ExKOHh1bg0i7jxw2z8W96W/Untitled?node-id=1-49&t=Y1vpaGVw5QlOgK9D-0)


