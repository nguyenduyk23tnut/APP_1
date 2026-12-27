# BÀI TẬP 1: TÌM HIỂU MIT APP INVENTOR & XÂY DỰNG ỨNG DỤNG 3 MÀN HÌNH

| Thông tin | Chi tiết |
| :--- | :--- |
| **Sinh viên thực hiện** | Nguyễn Duy |
| **Lớp** | K59KTP |
| **MSSV** | K235480106102 |
| **Công cụ phát triển** | MIT App Inventor (`https://ai2a.appinventor.mit.edu`) |
| **Tên ứng dụng** | `BaiTapToan` |
| **Tệp cài đặt APK** | [BaiTapToan.apk](./BaiTapToan.apk) |
| **Môi trường kiểm thử** | Máy ảo Android (LDPlayer) & Điện thoại Android thật |

---

## Mục lục
1. [Tổng quan về MIT App Inventor](#1-tổng-quan-về-mit-app-inventor)
2. [Thiết kế & Xây dựng ứng dụng 3 màn hình](#2-thiết-kế--xây-dựng-ứng-dụng-3-màn-hình)
3. [Đóng gói ứng dụng: Vai trò của File `.apk` và Mã QR](#3-đóng-gói-ứng-dụng-vai-trò-của-file-apk-và-mã-qr)
4. [Triển khai cài đặt trên Máy ảo & Điện thoại thật](#4-triển-khai-cài-đặt-trên-máy-ảo--điện-thoại-thật)
5. [Kết quả chạy thử & Đánh giá](#5-kết-quả-chạy-thử--đánh-giá)
6. [Cấu trúc thư mục](#6-cấu-trúc-thư-mục)

---

## 1. Tổng quan về MIT App Inventor

**MIT App Inventor** là nền tảng lập trình ứng dụng di động Android mã nguồn mở do Viện Công nghệ Massachusetts (MIT) phát triển, hướng tới mục tiêu giúp bất kỳ ai — kể cả người chưa từng viết code — đều có thể tự tạo ứng dụng chạy trên điện thoại một cách trực quan và nhanh chóng.

### Vì sao công cụ này rất dễ sử dụng (Easy)?

| Tiêu chí | Đặc điểm nổi bật |
| :--- | :--- |
| **Môi trường làm việc** | Chạy hoàn toàn trên **trình duyệt web**, không cần cài đặt SDK nặng nề lên máy tính. Chỉ cần đăng nhập bằng tài khoản Google. |
| **Thiết kế giao diện (`Designer`)** | Thao tác **kéo – thả** trực quan các thành phần (`Label`, `Button`, `TextBox`...) lên khung điện thoại mô phỏng và chỉnh thuộc tính ngay ở cột bên phải. |
| **Lập trình hành vi (`Blocks`)** | Ghép các **khối lệnh màu sắc** tương tự trò chơi xếp hình. Các khối chỉ khớp khi đúng kiểu dữ liệu, giúp loại bỏ hoàn toàn lỗi gõ sai cú pháp. |
| **Đóng gói & Chia sẻ (`Build`)** | Tự động biên dịch ra file cài đặt **`.apk`** và tạo **mã QR** chỉ với một cú nhấp chuột, cài đặt được ngay lên máy ảo hoặc điện thoại thật. |

<p align="center">
  <img src="images/01_welcome_mit.jpg" alt="Màn hình khởi động MIT App Inventor" width="85%" /><br />
  <em>Hình 1. Giao diện khởi động của MIT App Inventor trên trình duyệt web.</em>
</p>

---

## 2. Thiết kế & Xây dựng ứng dụng 3 màn hình

### 2.1. Kiến trúc tổng thể

Ứng dụng **`BaiTapToan`** giải bài toán cơ bản **Tính tổng 2 số ($a + b$)**, được tổ chức thành **3 màn hình** độc lập theo đúng yêu cầu:

| Màn hình | Vai trò | Thành phần giao diện chính | Logic xử lý (`Blocks`) |
| :---: | :--- | :--- | :--- |
| **`Screen1`** | Màn hình chính (Giới thiệu bài toán) | `SUM` (`Label`), `btnGiaiToan` (`Button`), `btnTacGia` (`Button`) | Bấm `btnGiaiToan` mở `Screen3`; bấm `btnTacGia` mở `Screen2` |
| **`Screen2`** | Thông tin tác giả | `Label1` (Họ tên, Lớp, MSSV), `btnQuayLai` (`Button`) | Bấm `btnQuayLai` gọi `close screen` để quay về `Screen1` |
| **`Screen3`** | Nhập liệu & Giải bài toán | `txtSoA`, `txtSoB` (`TextBox`), `btnGiai` (`Button`), `lblKetQua` (`Label`), `btnQuayLai` (`Button`) | Bấm `btnGiai` tính `txtSoA.Text + txtSoB.Text` và gán lên `lblKetQua.Text`; bấm `btnQuayLai` gọi `close screen` |

### 2.2. Chi tiết thiết kế (`Designer`) và lập trình (`Blocks`) từng màn hình

#### a) Màn hình 1 (`Screen1`) — Thông báo bài toán & Điều hướng

| Giao diện (`Designer`) | Khối lệnh (`Blocks`) |
| :---: | :---: |
| ![Thiết kế Screen1](images/02_screen1_designer.jpg) | ![Khối lệnh Screen1](images/05_screen1_blocks.png) |

#### b) Màn hình 2 (`Screen2`) — Thông tin tác giả

| Giao diện (`Designer`) | Khối lệnh (`Blocks`) |
| :---: | :---: |
| ![Thiết kế Screen2](images/03_screen2_designer.jpg) | ![Khối lệnh Screen2](images/06_screen2_blocks.png) |

#### c) Màn hình 3 (`Screen3`) — Nhập Input, Nút Giải & Hiển thị Output

| Giao diện (`Designer`) | Khối lệnh (`Blocks`) |
| :---: | :---: |
| ![Thiết kế Screen3](images/04_screen3_designer.jpg) | ![Khối lệnh Screen3](images/07_screen3_blocks.png) |

---

## 3. Đóng gói ứng dụng: Vai trò của File `.apk` và Mã QR

Sau khi hoàn tất thiết kế và ghép khối lệnh, chọn **`Build` $\rightarrow$ `Android App (.apk)`** trên thanh công cụ. Hệ thống biên dịch ứng dụng và trả về hộp thoại chứa **File `.apk`** và **Mã QR**:

<p align="center">
  <img src="images/08_build_apk_qr.jpg" alt="Kết quả Build APK và mã QR" width="85%" /><br />
  <em>Hình 2. Hộp thoại tải file APK và mã QR sau khi đóng gói thành công.</em>
</p>

| Thành phần | Bản chất | Mục đích sử dụng |
| :--- | :--- | :--- |
| **File `.apk`** (*Android Package*) | Tệp đóng gói hoàn chỉnh chứa toàn bộ mã thực thi và tài nguyên của ứng dụng Android. | Dùng để tải về máy tính rồi cài đặt vào **máy ảo Android** (LDPlayer, BlueStacks...) hoặc chuyển sang **điện thoại Android thật** để cài đặt và chạy độc lập không cần trình duyệt. |
| **Mã QR** | Mã vạch 2D mã hóa đường dẫn tải trực tiếp tệp `.apk` từ máy chủ MIT (có hiệu lực trong 2 giờ). | Dùng camera hoặc ứng dụng quét mã trên **điện thoại Android thật** để quét trực tiếp từ màn hình máy tính, tải nhanh file `.apk` và cài đặt ngay mà không cần cáp kết nối. |

---

## 4. Triển khai cài đặt trên Máy ảo & Điện thoại thật

### 4.1. Cài đặt trên máy ảo Android (LDPlayer)
1. Tải và cài đặt phần mềm giả lập **LDPlayer** trên máy tính Windows.
2. Kéo thả trực tiếp tệp [`BaiTapToan.apk`](./BaiTapToan.apk) vào cửa sổ LDPlayer (hoặc dùng nút **Cài đặt APK** trên thanh công cụ bên phải của giả lập).
3. Chờ quá trình cài đặt hoàn tất và mở biểu tượng **BaiTapToan** trên màn hình chính.

### 4.2. Cài đặt trên điện thoại Android thật
1. Dùng điện thoại Android quét **mã QR** ở bước Build (hoặc gửi file `BaiTapToan.apk` qua Zalo / Google Drive / cáp USB sang điện thoại).
2. Mở tệp `.apk` vừa tải, cấp quyền *"Cho phép cài đặt ứng dụng từ nguồn này / nguồn không xác định"* khi hệ thống yêu cầu.
3. Nhấn **Cài đặt (Install)** và mở ứng dụng trực tiếp trên điện thoại để thao tác cảm ứng.

---

## 5. Kết quả chạy thử & Đánh giá

### 5.1. Kiểm thử tương tác thực tế trên máy ảo LDPlayer

| Kịch bản kiểm thử | Thao tác thực hiện | Kết quả quan sát | Minh chứng |
| :--- | :--- | :--- | :---: |
| **TC01 – Màn hình chính** | Mở ứng dụng `BaiTapToan` | Hiển thị đúng tiêu đề bài toán và 2 nút bấm điều hướng. | ![LDPlayer Screen1](images/09_ldplayer_screen1.png) |
| **TC02 – Xem tác giả** | Bấm nút `Xem thông tin tác giả` | Chuyển sang `Screen2`, hiển thị đúng thông tin `Nguyễn Duy - K59KTP - K235480106102`. Bấm `Quay Lại` quay về `Screen1`. | ![LDPlayer Screen2](images/10_ldplayer_screen2.png) |
| **TC03 – Giải bài toán** | Bấm `Vào giải toán`, nhập `a = 2`, `b = 3`, bấm `Giải` | Chuyển sang `Screen3`, tính toán chính xác và hiển thị `Kết Quả5`. | ![LDPlayer Screen3](images/11_ldplayer_screen3.png) |

### 5.2. Đánh giá kết quả
- **Ưu điểm:**
  - Ứng dụng hoạt động ổn định, phản hồi nhanh, chuyển đổi qua lại giữa 3 màn hình mượt mà.
  - Phép tính cộng hai số cho kết quả chính xác; quá trình từ thiết kế đến đóng gói APK/QR và chạy giả lập hoàn chỉnh, dễ thực hiện.
- **Điểm cần cải thiện:**
  - Chuỗi kết quả ở `Screen3` hiện đang nối trực tiếp `"Kết Quả"` với giá trị tổng (tạo thành `Kết Quả5`); nên chỉnh thành `"Kết Quả: "` để hiển thị đẹp và rõ ràng hơn (`Kết Quả: 5`).
  - Có thể căn giữa các thành phần (`AlignHorizontal = Center`) và tăng kích thước chữ (`FontSize`) để bố cục cân đối hơn trên màn hình lớn.

---

## 6. Cấu trúc thư mục

```text
BAITAP1/
├── BaiTapToan.apk          # File cài đặt ứng dụng Android đã đóng gói
├── README.md               # Báo cáo chi tiết bài tập 1
└── images/                 # Thư mục chứa ảnh minh họa đã chọn lọc (11 ảnh)
    ├── 01_welcome_mit.jpg
    ├── 02_screen1_designer.jpg
    ├── 03_screen2_designer.jpg
    ├── 04_screen3_designer.jpg
    ├── 05_screen1_blocks.png
    ├── 06_screen2_blocks.png
    ├── 07_screen3_blocks.png
    ├── 08_build_apk_qr.jpg
    ├── 09_ldplayer_screen1.png
    ├── 10_ldplayer_screen2.png
    └── 11_ldplayer_screen3.png
```
