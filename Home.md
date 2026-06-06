Welcome to the TinderApp wiki!

# Software Requirements Specification (SRS) - Dự án Tinder Clone

Dự án phát triển ứng dụng hẹn hò Tinder Clone áp dụng mô hình Full-stack Monorepo kết hợp phương pháp lập trình Vibecoding (Codex AI).

---

## 1. Tổng quan hệ thống (System Overview)
Hệ thống là một ứng dụng di động/web cho phép người dùng đăng ký tài khoản, thiết lập hồ sơ cá nhân (vị trí, ảnh, sở thích), thực hiện tìm kiếm người dùng xung quanh dựa trên định vị GPS, quẹt thẻ (Swipe) để thể hiện độ tương thích và nhắn tin thời gian thực (Real-time Chat) khi có kết quả tương hợp (Match).

### 👥 Thành phần người dùng (User Profiles)
* **Khách (Guest):** Người dùng chưa đăng nhập, chỉ có thể xem màn hình giới thiệu và đăng ký/đăng nhập.
* **Thành viên (Authenticated User):** Người dùng đã xác thực, có quyền quẹt thẻ, nhắn tin và chỉnh sửa hồ sơ.
* **Quản trị viên (Admin):** Kiểm duyệt hình ảnh nhạy cảm, quản lý báo cáo (Report) người dùng vi phạm.

---

## 2. Yêu cầu chức năng (Functional Requirements)

Hệ thống được chia thành 4 phân hệ cốt lõi tương ứng với lộ trình phát triển của nhóm:

### 2.1. Phân hệ Xác thực & Hồ sơ (Auth & Profile)
| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Đối tượng |
| :---: | --- | --- | :---: |
| **FR-01** | Đăng ký & Đăng nhập | Đăng nhập bằng Email/Mật khẩu. Sử dụng JWT để duy trì phiên đăng nhập bảo mật. | Guest |
| **FR-02** | Khởi tạo hồ sơ | Người dùng bắt buộc phải tải lên từ 1 đến 6 bức ảnh, chọn Giới tính, Sở thích và Viết tiểu sử (Bio). | User |
| **FR-03** | Cập nhật vị trí | Tự động lấy tọa độ GPS (Kinh độ/Vĩ độ) từ thiết bị của người dùng khi mở ứng dụng để cập nhật vào Database. | User |

### 2.2. Phân hệ Định vị & Quẹt thẻ (Discovery & Swipe Logic)
| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Đối tượng |
| :---: | --- | --- | :---: |
| **FR-04** | Tìm kiếm xung quanh | Sử dụng MongoDB Geospatial Query để tìm các User khác nằm trong bán kính cài đặt (ví dụ: 10km) và khớp bộ lọc giới tính/sở thích. | User |
| **FR-05** | Logic Quẹt thẻ | Thao tác vuốt thẻ: **Quẹt phải (Like)** hoặc **Quẹt trái (Pass)**. Hệ thống lưu ID người đã quẹt vào Redis Cache để không hiển thị lại họ trong ngày. | User |
| **FR-06** | Xử lý Tương hợp | Nếu User X quẹt Like User Y, và User Y cũng đã quẹt Like User X trước đó, hệ thống lập tức kích hoạt trạng thái **"It's a Match!"**. | System |

### 2.3. Phân hệ Nhắn tin Real-time (Chat & Communication)
| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Đối tượng |
| :---: | --- | --- | :---: |
| **FR-07** | Danh sách Match | Hiển thị danh sách các tài khoản đã tương hợp thành công với người dùng hiện tại. | User |
| **FR-08** | Nhắn tin tức thời | Cho phép 2 user đã match nhắn tin với nhau qua cổng kết nối Socket.io. Tin nhắn hiển thị tức thời mà không cần tải lại trang. | User |

### 2.4. Phân hệ AI & Bảo mật (AI Security - Member C & D)
| Mã yêu cầu | Tên chức năng | Mô tả chi tiết | Đối tượng |
| :---: | --- | --- | :---: |
| **FR-09** | Quét ảnh nhạy cảm | Khi user tải ảnh lên Cloudinary, hệ thống tự động gọi Hugging Face API để kiểm tra xem ảnh có chứa nội dung nhạy cảm hay không. Nếu có, từ chối ảnh. | System |

---

## 3. Yêu cầu phi chức năng (Non-Functional Requirements)

### 3.1. Hiệu năng & Tải hệ thống (Performance)
* **NFR-01 (Thời gian phản hồi):** Các API lấy danh sách người dùng xung quanh phải có thời gian phản hồi dưới `200ms` nhờ vào việc lập chỉ mục `2dsphere` trong MongoDB.
* **NFR-02 (Xử lý đồng thời):** Hệ thống thông qua bộ nhớ đệm Redis phải chịu được tải tối thiểu `1000 request quẹt thẻ/giây` mà không làm nghẽn Database chính.

### 3.2. Độ bảo mật (Security)
* **NFR-03 (Mật khẩu):** Toàn bộ mật khẩu của người dùng phải được băm bằng thuật toán `bcryptjs` với salt round là 10 trước khi lưu vào MongoDB.
* **NFR-04 (API Protection):** Toàn bộ các API (trừ Đăng ký/Đăng nhập) phải được gác cổng bởi Middleware kiểm tra Token JWT hợp lệ ở phần Header request.

### 3.3. Trải nghiệm người dùng (UI/UX)
* **NFR-05 (Hiệu ứng):** Hiệu ứng vuốt thẻ trên Frontend phải đạt tốc độ khung hình ổn định, mượt mà (không giật lag) nhờ ứng dụng thư viện `React Native Reanimated`.

---

## 4. Tiêu chuẩn nghiệm thu kỹ thuật (Definition of Done - DoD)
Mọi chức năng (FR) chỉ được coi là hoàn thành khi:
1. Đã qua bộ lọc tự động `GitHub Actions (CI)` chạy thành công (không lỗi build).
2. Được Member D kiểm thử thủ công và xác nhận không có lỗi crash hệ thống.
3. Code sạch, không chứa các lệnh `console.log` dư thừa và các biến môi trường nhạy cảm đều đã giấu trong file `.env`.
