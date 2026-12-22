# Kho Công Cụ

Web chia sẻ công cụ, giao diện nằm trong `index.html`. Dữ liệu trên Firebase project `tdmtools-d9e62`. Phần lấy key chạy trên Google Apps Script (`Code.gs`).

## Cấu trúc thư mục

- `index.html`: giao diện, toàn bộ HTML, CSS, JavaScript.
- `Code.gs`: Apps Script, tạo link Link4M, cấp key, đổi key lấy link file.
- `firestore.rules`: Security Rules cho Firestore.
- Các file icon và logo.

## Dữ liệu

- `tools`: thông tin hiển thị (tên, danh mục, ảnh, mô tả, `gated`). Không chứa link file.
- `files`: link file gốc, mỗi document có ID là ID công cụ. Chỉ admin và Apps Script đọc được, trừ công cụ không gated.
- `admins`: danh sách admin, mỗi document có ID là UID.
- `feedback`: tin nhắn từ trang Liên hệ.

`gated = true`: người dùng phải vượt Link4M và nhập key. `gated = false`: bấm là tải trực tiếp.

## Cấu hình Apps Script

1. Vào script.google.com, tạo project mới, dán nội dung `Code.gs`.
2. Project Settings → **Script properties**, thêm ba thuộc tính:
   - `LINK4M_API_KEY`: API key Link4M.
   - `SA_EMAIL`: `client_email` trong file JSON của service account (bước dưới).
   - `SA_KEY`: `private_key` trong cùng file JSON, giữ nguyên các ký tự `\n`.
3. Lấy service account: Firebase Console → Project settings → **Service accounts** → **Generate new private key**. Mở file JSON vừa tải, lấy hai trường trên. Không gửi file này cho ai hoặc đưa vào code.
4. Deploy → New deployment → loại **Web app**. Execute as: **Me**. Who has access: **Anyone**. Bấm Deploy, rồi copy URL có dạng `https://script.google.com/macros/s/.../exec`.
5. Dán URL đó vào `GAS_URL` trong `index.html`.

Mỗi lần sửa `Code.gs`, phải Deploy lại (Manage deployments → Edit → New version), URL không đổi.

## Cấu hình Firebase

1. Authentication → Sign-in method: bật Email/Password và Google.
2. Authentication → Settings → Authorized domains: thêm domain Vercel của bạn.
3. Firestore → Rules: dán nội dung `firestore.rules`, Publish.
4. Admin đầu tiên: Firestore → Data → tạo collection `admins`, Document ID là UID của bạn.

## Chuyển dữ liệu cũ

Các công cụ tạo trước đây có `fileLink` và `link4m` trong `tools`. Vào `#/admin`, bấm **Sửa** rồi **Lưu công cụ** cho từng công cụ. Khi đó link được chuyển sang `files`, và các trường cũ bị xóa. Rules mới không cho đọc các trường cũ nên nên làm bước này ngay.

## Luồng lấy key

1. Người dùng bấm **Vượt link lấy key**. Web gọi `start`, Apps Script tạo link Link4M và mở ở tab mới.
2. Người dùng vượt quảng cáo và captcha của Link4M. Link4M chuyển về `unlock` của Apps Script, trang này hiện key.
3. Người dùng quay lại trang chủ, dán key vào ô nhập key, bấm **Lấy link tải**. Web gọi `redeem`, Apps Script trả về link file.

Key dùng một lần và hết hạn sau 1 giờ. Mỗi phiên chỉ cấp một key. Phiên không lưu lâu dài: nếu Apps Script xóa cache, người dùng đang chờ key phải bắt đầu lại.

## Lưu ý

- Kiểm tra đăng nhập ở web chỉ là lớp giao diện. Apps Script không biết ai đang đăng nhập Firebase, nên ai có URL GAS vẫn gọi được `start` và `redeem`. Lớp bảo vệ thực sự cho link file là Firestore Rules và việc Apps Script chỉ trả link sau khi key hợp lệ.
- Key và phiên lưu trong CacheService của Apps Script, không phải database. Khi cache bị xóa, key cũ mất hiệu lực.
- Apps Script có giới hạn số lần gọi UrlFetchApp mỗi ngày. Nếu lượng truy cập lớn, cần xem lại quota.
- Không đưa API key Link4M, file JSON service account hay URL `files` vào chat hoặc code.
