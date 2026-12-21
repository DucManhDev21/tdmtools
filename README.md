# Kho Công Cụ

Web chia sẻ công cụ, toàn bộ giao diện nằm trong một file `index.html`. Dữ liệu lưu trên Firebase project `tdmtools-d9e62`.

## Cấu trúc thư mục

- `index.html`: HTML, CSS và JavaScript của web. Có sẵn favicon và logo nhúng trực tiếp.
- `firestore.rules`: Security Rules để dán vào Firebase Console.
- `favicon.svg`, `favicon.ico`, `favicon-32.png`, `favicon-192.png`: favicon cho các trình duyệt.
- `apple-touch-icon.png`: icon khi thêm vào màn hình chính iPhone.
- `icon-512.png`: icon lớn cho PWA hoặc ảnh chia sẻ.
- `logo.svg`, `logo.png`: logo ngang có chữ, dùng trên nền tối.

## Quản lý admin

Danh sách admin nằm trong collection `admins` của Firestore. Mỗi document có ID là UID của một admin. Không cần sửa code hay deploy lại khi thêm hoặc gỡ admin.

Cách thêm admin:
1. Admin mới đăng ký tài khoản trên web, vào trang **Tài khoản** và bấm **Sao chép UID**.
2. Đăng nhập bằng tài khoản admin hiện có, vào `#/admin` và dán UID vào mục **Quản lý admin**.

Admin đầu tiên phải thêm trực tiếp trong Firebase Console, vì chưa có admin nào để thêm người khác:
1. Firestore Database → Data → **Start collection**, đặt tên `admins`.
2. Document ID: dán UID của bạn. Thêm field `email` (kiểu string) nếu muốn ghi chú.

Trang admin nằm ở `#/admin`, ví dụ `https://tên-miền-của-bạn/#/admin`.

## Triển khai

1. Làm bước "Admin đầu tiên" ở trên.
2. Trong Firebase Console, bật Authentication với Email/Password và Google. Thêm domain hosting vào mục Authorized domains.
3. Dán nội dung `firestore.rules` vào tab Rules của Firestore rồi publish.
4. Upload thư mục lên Vercel hoặc Netlify. Không cần biến môi trường.

Kho công cụ ban đầu trống. Thêm công cụ đầu tiên ở trang `#/admin`.

## Lưu ý bảo mật

Bước vượt Link4M chỉ là lớp kiểm tra phía trình duyệt, không chặn tuyệt đối được. Lớp bảo vệ thật là Firestore Rules: khách chưa đăng nhập không đọc được collection `tools`, và chỉ admin (người có document trong `admins`) mới được thêm, sửa, xóa công cụ và xem phản hồi.
