# FinAI Mobile — Ứng dụng Phân tích & Dự báo Dữ liệu Tài chính Doanh nghiệp

> **Khóa luận tốt nghiệp ngành Công nghệ Thông tin — Mã đề tài: CNTT-327**  
> Nền tảng: **Flutter / Dart** kết nối hệ sinh thái **FinAI Backend (FastAPI, PostgreSQL, AI Agent)**.

---

## 1. Giới thiệu tổng quan

**FinAI Mobile** là ứng dụng di động hỗ trợ doanh nghiệp và chuyên viên tài chính phân tích, trực quan hóa và dự báo các chỉ số kinh doanh dựa trên trí tuệ nhân tạo (AI). Ứng dụng hoạt động đồng bộ với hệ thống **FinAI Web**, dùng chung cơ sở dữ liệu, quyền truy cập và các dịch vụ xử lý dữ liệu lớn.

### Công nghệ sử dụng
- **Framework**: Flutter (Dart 3.x), Material Design 3 (Teal/Slate Theme).
- **State Management**: Flutter Riverpod.
- **Điều hướng (Routing)**: GoRouter (hỗ trợ nested shell navigation, session guard, deep links).
- **Bảo mật & Lưu trữ**: `flutter_secure_storage` (Android Keystore / iOS Keychain), bảo vệ token và thông tin phiên đăng nhập.
- **Kết nối Backend**: RESTful API & Multipart HTTP client giao tiếp với FastAPI qua Bearer Authentication.

---

## 2. Các phân hệ chức năng chính

### 💬 1. Trợ lý phân tích hội thoại (`lib/features/analysis`)
- Đặt câu hỏi bằng ngôn ngữ tự nhiên tiếng Việt về bất kỳ tập dữ liệu nào trong kho.
- Gửi yêu cầu phân tích trực tiếp qua API conversational mà không cần tải lại file.
- Trình bày kết quả Markdown, bảng dữ liệu, và biểu đồ trực quan có hỗ trợ phóng to đa điểm.
- Theo dõi các bước suy luận của AI Agent (`agent_steps`), kiểm tra mã Python thực thi an toàn và tải file dữ liệu xuất khẩu (`export_file`).

### 📁 2. Kho dữ liệu & Nhập tương tác (`lib/features/datasets`)
- Quản lý danh sách tập dữ liệu tài chính (CSV, XLSX, XLS).
- **Interactive Workbook Import**: Kiểm tra trước file Excel nhiều sheet (`inspect-workbook`), phát hiện ô thiếu, dòng trống, gợi ý gộp bảng hoặc nhập từng sheet riêng biệt (`upload-interactive`).
- Xem trước dữ liệu mẫu, phân tích cấu trúc schema (`schema-analysis`), xuất báo cáo kiểm tra chất lượng dữ liệu (`quality-report`).
- Thực thi tác vụ làm sạch tự động trên máy chủ (`clean`) và xóa hàng loạt tập dữ liệu (`bulk-delete`).

### 📈 3. Mô hình Dự báo & Khoa học dữ liệu (`lib/features/forecast`)
- **Gợi ý thuật toán thông minh**: Tự động phát hiện cấu trúc cột để khuyến nghị bài toán phù hợp (chuỗi thời gian, phân loại, phân cụm).
- **Dự báo chuỗi thời gian**: Hỗ trợ 5 phương pháp phân tích xu hướng:
  - Hồi quy tuyến tính (*Linear Regression*)
  - Hồi quy phi tuyến đa thức (*Polynomial Trend*)
  - San bằng số mũ (*Exponential Smoothing*)
  - Mô hình chuỗi thời gian tự hồi quy (*ARIMA*)
  - Mạng nơ-ron học sâu (*LSTM Neural Trend*)
- **Phân cụm khách hàng / dữ liệu (*Clustering*)**: Gom nhóm dữ liệu K-Means, đo lường hệ số Silhouette và thống kê đặc trưng từng cụm.
- **Phân loại rủi ro (*Classification*)**: Mô hình hồi quy Logistic, tính toán ma trận nhầm lẫn (*Confusion Matrix*), tỷ số odds (*Odds Ratios*) và ROC-AUC.

### 📜 4. Lịch sử truy vấn & Báo cáo (`lib/features/history`)
- Lưu trữ lịch sử toàn bộ các truy vấn phân tích đã thực hiện.
- Thẻ thống kê tổng quan: tổng số truy vấn, tỷ lệ thành công, thời gian xử lý và dung lượng bộ nhớ trung bình.
- Hỗ trợ lọc theo trạng thái (`success`, `error`), tìm kiếm theo câu hỏi, sao chép kết quả / mã Python và dọn dẹp lịch sử.

### 🔐 5. Xác thực & Tài khoản (`lib/features/auth`)
- Đăng nhập chuẩn OAuth2 Password Request qua FastAPI.
- Khôi phục mật khẩu, đăng ký tài khoản mới, cập nhật hồ sơ cá nhân và đổi mật khẩu an toàn.
- Cơ chế Session Guard tự động điều hướng người dùng chưa đăng nhập về cổng xác thực.

---

## 3. Cấu trúc thư mục mã nguồn

```text
lib/
├── app.dart                          # Khởi tạo ShadApp/Theme/Locale toàn cục
├── main.dart                         # Entry point ứng dụng
├── core/                             # Tầng hạ tầng cốt lõi
│   ├── auth/                         # Quản lý phiên đăng nhập & TokenStore bảo mật
│   ├── l10n/                         # Đa ngôn ngữ (Localization)
│   ├── network/                      # ApiClient, ApiFailure & interceptor
│   ├── router/                       # Cấu hình GoRouter, SessionGuard
│   └── theme/                        # Quản lý Light/Dark mode
├── features/                         # 5 phân hệ nghiệp vụ chính
│   ├── analysis/                     # Trợ lý phân tích dữ liệu AI
│   ├── auth/                         # Đăng nhập, đăng ký, đổi mật khẩu
│   ├── datasets/                     # Quản lý kho tệp & nhập workbook
│   ├── forecast/                     # Dự báo, phân cụm, phân loại
│   └── history/                      # Lịch sử truy vấn & báo cáo
└── shared/                           # Giao diện dùng chung
    ├── layout/                       # FinaiShell, Navigation Bar
    └── widgets/                      # Design system (FinaiColors, DataFields, v.v.)
test/                                 # Bộ kiểm thử Unit test, Widget test & Contract test
docs/                                 # Tài liệu kỹ thuật, hướng dẫn cài đặt & hợp đồng API
packages/
└── kite_ui/                          # Thư viện UI component cơ sở (MIT License)
```

---

## 4. Hướng dẫn cài đặt & Khởi chạy

### Yêu cầu môi trường
- **Flutter SDK**: `>= 3.47.0` / **Dart**: `^3.13.1`
- **Android Studio / Android SDK** (nếu chạy trên thiết bị Android hoặc Emulator)
- **Backend FinAI (FastAPI)**: Đang khởi chạy tại cổng 8000 (qua Docker hoặc môi trường máy chủ).

### Các bước thực hiện

1. **Cài đặt thư viện phụ thuộc:**
   ```powershell
   flutter pub get
   ```

2. **Kiểm tra phân tích mã nguồn tĩnh (Static Analysis):**
   ```powershell
   flutter analyze
   ```

3. **Chạy bộ kiểm thử tự động:**
   ```powershell
   flutter test --concurrency=1
   ```

4. **Khởi chạy ứng dụng:**
   - **Chạy trên Android Emulator** (mặc định kết nối máy chủ host qua `10.0.2.2`):
     ```powershell
     flutter run -d emulator-5554 --dart-define=API_BASE_URL=http://10.0.2.2:8000
     ```
   - **Chạy trên thiết bị Android thật** (dùng IP mạng LAN của máy chạy backend):
     ```powershell
     flutter run -d <DEVICE_ID> --dart-define=API_BASE_URL=http://<IP_LAN>:8000
     ```
   - **Chạy trên Windows Desktop / Web:**
     ```powershell
     flutter run -d windows --dart-define=API_BASE_URL=http://localhost:8000
     ```

---

## 5. Bản quyền & Ghi nhận nguồn

- Phần giao diện nền tảng kế thừa các component giao diện cơ sở từ Kite UI ([Colorlib](https://colorlib.com), giấy phép MIT).
- Toàn bộ tầng nghiệp vụ FinAI Mobile, phân tích AI, kho dữ liệu, dự báo thống kê, hợp đồng API và kiểm thử do nhóm thực hiện trong khuôn khổ Khóa luận tốt nghiệp CNTT-327.
