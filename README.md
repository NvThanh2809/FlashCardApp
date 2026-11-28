# FlashCard Pro — Ứng dụng học từ vựng thông minh (Android Kotlin)

Ứng dụng di động hỗ trợ tạo, quản lý và ôn tập từ vựng theo phương pháp Flashcard, tích hợp **phát âm thanh cho từng thẻ**, **nhập hàng loạt từ file Excel**, **gắn tag phân loại** và **thống kê tiến độ học tập**.

---

## 1. Overview (Tổng quan)

### Mục tiêu ứng dụng

- Giúp người học tự tạo bộ thẻ từ vựng cá nhân hoặc nhập nhanh từ file Excel (`.xlsx`, `.xls`, `.csv`).
- Hỗ trợ ghi nhớ hiệu quả qua giao diện lật thẻ trực quan (Mặt trước: từ vựng + phiên âm IPA + phát âm; Mặt sau: nghĩa + câu ví dụ + phát âm câu).
- Theo dõi tiến độ học tập theo từng bộ thẻ, chuỗi ngày học liên tục (streak) và biểu đồ ôn tập trong tuần.

### Thiết kế giao diện (Figma)

- **Link Figma:** [Flashcard-App (Figma)](https://www.figma.com/design/2dWZuMgIfLaiI7zAJDBLM6/Flashcard-App?node-id=0-1)
- **Danh sách các màn hình chính:**
  1. **Welcome / Onboarding:** Giới thiệu ứng dụng và các tính năng chính.
  2. **Đăng nhập & Đăng ký:** Xác thực tài khoản cục bộ (kèm validation lỗi).
  3. **Trang chủ (Danh sách bộ thẻ):** Lời chào cá nhân, tìm kiếm bộ thẻ, thống kê nhanh (_Tổng thẻ_, _Đã thuộc_, _Đang học_), tiến độ từng bộ thẻ, nút `+` tạo mới.
  4. **Chi tiết bộ thẻ:** Thống kê tổng quan bộ thẻ, nút _Bắt đầu học_, tìm kiếm thẻ, danh sách thẻ kèm nút phát âm 🔊, phiên âm IPA, tag và trạng thái thuộc/chưa thuộc.
  5. **Thêm / Sửa thẻ:** Nhập Mặt trước, Mặt sau, Phiên âm IPA, **Âm thanh phát âm** (ghi âm/chọn file `.mp3` hoặc dùng TTS), ảnh minh họa và gắn Tag.
  6. **Nhập bộ thẻ từ Excel:** Nhập tên/mô tả bộ thẻ, tải file Excel (`.xlsx`, `.xls`, `.csv`), tải file mẫu, xem trước danh sách thẻ hợp lệ trước khi tạo bộ thẻ.
  7. **Học thẻ (Mặt trước & Mặt sau):** Thanh tiến độ buổi học, thẻ lật 2 mặt, nút phát âm thanh kèm chọn tốc độ (`1.0x`), ví dụ minh họa và 2 nút đánh giá (_Chưa thuộc_ / _Đã thuộc_).
  8. **Quản lý Tag:** Tìm kiếm, tạo tag phân màu và xem số lượng thẻ theo từng tag.
  9. **Thống kê học tập:** Banner chuỗi ngày học (_Streak_), biểu đồ cột số thẻ đã ôn trong tuần, thanh phân tích mức độ ghi nhớ.
  10. **Tài khoản & Cài đặt:** Thông tin cá nhân, **Tự động phát âm thanh**, **Tốc độ đọc mặc định**, **Nhắc nhở học hằng ngày**, đổi mật khẩu và đăng xuất.

---

## 2. Công nghệ sử dụng

| Thành phần             | Công nghệ / Thư viện                                    | Mục đích sử dụng                                                                                                                        |
| ---------------------- | ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Ngôn ngữ**           | **Kotlin**                                              | Null Safety (`?.`/`?:`), `data class`, `sealed class`, `enum class`, Scope/Extension functions, Coroutines (`suspend` & `Flow`).        |
| **Kiến trúc**          | **MVVM** (Model – View – ViewModel)                     | Tách biệt rõ ràng giữa giao diện (UI), logic trạng thái và tầng dữ liệu.                                                                |
| **Quản lý trạng thái** | **ViewModel** & **LiveData**                            | Lưu giữ trạng thái màn hình khi xoay/đổi cấu hình và tự động cập nhật UI theo vòng đời.                                                 |
| **Giao diện (UI)**     | **XML Layouts** & **ViewBinding**                       | Xây dựng bố cục (`ConstraintLayout`, `LinearLayout`, `FrameLayout`) và truy cập View an toàn, tránh lỗi `null`.                         |
| **Điều hướng**         | **Jetpack Navigation** & **BottomNavigationView**       | Mô hình Single Activity + Multiple Fragments, truyền dữ liệu an toàn với Safe Args.                                                     |
| **Hiển thị danh sách** | **RecyclerView** (`ListAdapter` + `DiffUtil`)           | Tối ưu hiệu năng hiển thị danh sách bộ thẻ, thẻ, tag và bảng xem trước Excel.                                                           |
| **Hiển thị ảnh**       | **Glide**                                               | Tải, cache và bo góc ảnh minh họa cho thẻ từ URL hoặc bộ nhớ máy.                                                                       |
| **CSDL cục bộ**        | **Room Database** (SQLite)                              | Lưu trữ có cấu trúc (`@Entity`, `@Dao`, `@Database`, `@Relation`, `Junction` cho quan hệ n-n).                                          |
| **Lưu cài đặt nhẹ**    | **SharedPreferences**                                   | Lưu phiên đăng nhập, bật/tắt tự động phát âm, tốc độ đọc mặc định và giờ nhắc nhở.                                                      |
| **Lưu trữ file Cloud** | **Firebase Storage**                                    | Lưu ảnh minh họa thẻ, file âm thanh `.mp3`/`.m4a` và file Excel mẫu trên cloud, trả về URL để Glide / `MediaPlayer` sử dụng.            |
| **Âm thanh thẻ**       | **TextToSpeech** & **MediaPlayer / MediaRecorder**      | `TextToSpeech` đọc tự động từ vựng/câu ví dụ theo tốc độ tùy chỉnh; `MediaPlayer` / `MediaRecorder` ghi âm và phát file âm thanh riêng. |
| **Nhập file Excel**    | **Apache POI / OpenCSV** & **Storage Access Framework** | Chọn file `.xlsx`/`.xls`/`.csv` từ máy, đọc và kiểm tra dữ liệu hợp lệ trước khi lưu hàng loạt vào Room.                                |
| **Hiệu ứng lật thẻ**   | **ObjectAnimator / AnimatorInflater**                   | Tạo hiệu ứng lật thẻ 3D mượt mà giữa Mặt trước và Mặt sau.                                                                              |
| **Nhắc nhở hằng ngày** | **WorkManager** & **NotificationManager**               | Lên lịch chạy nền mỗi ngày theo giờ cài đặt để gửi thông báo nhắc ôn tập.                                                               |
| **Biểu đồ thống kê**   | **MPAndroidChart** (hoặc Custom View)                   | Vẽ biểu đồ cột số thẻ đã ôn theo từng ngày trong tuần (`T2` – `CN`).                                                                    |
| **Chọn ảnh từ máy**    | **Activity Result API (`PickVisualMedia`)**             | Cho phép người dùng chọn ảnh minh họa từ thư viện thiết bị.                                                                             |
| **Bảo mật mật khẩu**   | **SHA-256 / BCrypt**                                    | Băm mật khẩu trước khi lưu vào Room Database.                                                                                           |

---

## 3. Cấu trúc thư mục ban đầu của dự án (MVVM)

```text
FlashCardPro/
├── README.md                                 # Tài liệu tổng quan dự án
└── app/
    └── src/main/
        ├── java/com/example/flashcardpro/
        │   ├── data/                         # Tầng dữ liệu (Model)
        │   │   ├── local/                    # Chứa cấu hình Room Database, DAO, Entity và SharedPreferences
        │   │   ├── remote/                   # Chứa xử lý upload/download file với Firebase Storage
        │   │   └── repository/               # Trung gian tổng hợp dữ liệu từ local và remote cho ViewModel
        │   ├── ui/                           # Tầng giao diện: Activity, các Fragment màn hình và Adapter
        │   ├── viewmodel/                    # Tầng ViewModel: giữ trạng thái LiveData và xử lý logic nghiệp vụ
        │   └── utils/                        # Các lớp tiện ích dùng chung (phát âm thanh, đọc Excel, nhắc nhở nền)
        └── res/                              # Tầng tài nguyên giao diện Android
            ├── anim/                         # Chứa hiệu ứng chuyển cảnh và lật thẻ
            ├── drawable/                     # Chứa icon vector, hình nền bo góc và badge
            ├── layout/                       # Chứa các file XML giao diện màn hình và item danh sách
            ├── menu/                         # Chứa cấu hình menu cho thanh điều hướng dưới (BottomNavigation)
            ├── navigation/                   # Chứa đồ thị điều hướng giữa các màn hình (Navigation Graph)
            └── values/                       # Chứa bảng màu, chuỗi chữ (strings) và theme của ứng dụng
```
