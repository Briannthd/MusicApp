# WaveApp 🎵

Ứng dụng nghe nhạc Android với giao diện dark mode hiện đại, hỗ trợ phát nhạc nền, quản lý playlist cá nhân và hệ thống quản trị đầy đủ.

---

## Tính năng

### Người dùng
- Đăng ký / Đăng nhập / Quên mật khẩu với xác thực OTP qua email
- Phát nhạc, tua bài, chuyển bài, phát nhạc nền
- Tìm kiếm bài hát, nghệ sĩ, album theo từ khóa
- Duyệt nhạc theo thể loại
- Yêu thích bài hát, album
- Theo dõi nghệ sĩ
- Tạo và quản lý playlist cá nhân
- Xem lời bài hát
- Bảng xếp hạng theo lượt nghe
- Hẹn giờ tắt nhạc (Sleep Timer)

### Quản trị viên
- Quản lý bài hát, nghệ sĩ, album, thể loại
- Quản lý tài khoản người dùng
- Xem thống kê tổng quan hệ thống

---

## Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Ngôn ngữ | Java |
| Nền tảng | Android (minSdk 27, targetSdk 36) |
| Cơ sở dữ liệu | SQLite (DatabaseHelper) |
| Lưu trữ file | Firebase Storage |
| Giao diện | Material Design 3, ConstraintLayout |
| Tải ảnh | Glide |
| Gửi email OTP | JavaMail (android-mail) |
| Xác thực Google | Google Sign-In |
| Kiến trúc | Layered Architecture (UI → Service → Repository → Database) |

---

## Kiến trúc

```
UI Layer          →  Activity / Fragment / Adapter
Service Layer     →  AuthService / HomeService / PlaylistService / ...
Repository Layer  →  SongRepository / UserRepository / ArtistRepository / ...
Database Layer    →  SQLite – DatabaseHelper
```

---

## Cài đặt & Chạy dự án

### Yêu cầu
- Android Studio Hedgehog trở lên
- JDK 17+
- Android SDK API 27+

### Các bước
1. Clone repository:
   ```bash
   git clone https://github.com/your-username/WaveApp.git
   ```
2. Mở project bằng **Android Studio**
3. Thêm file `google-services.json` vào thư mục `app/` (lấy từ Firebase Console)
4. Sync Gradle và Build project
5. Chạy trên thiết bị thật hoặc emulator (API 27+)

---

## Cấu trúc thư mục

```
app/src/main/java/com/ptithcm/waveapp/
├── auth/              # Đăng nhập, đăng ký, OTP, quên mật khẩu
├── adapter/           # RecyclerView Adapters
├── database/          # DatabaseHelper (SQLite)
├── model/             # Entity: Song, Artist, Album, User, Playlist...
├── repository/        # Truy vấn dữ liệu
├── service/           # Business logic (Auth, Home, Playlist...)
├── util/              # TokenManager, EmailHelper, SearchNormalizer...
└── MusicPlayerService # Background service phát nhạc
```

---

## Thành viên nhóm

| Họ tên | MSSV | Vai trò |
|---|---|---|
|  |  |  |
|  |  |  |

---

## Giấy phép

Dự án được phát triển phục vụ mục đích học tập tại **PTIT HCM**.
