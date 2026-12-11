# ttlive

Xem TikTok LIVE **sát live nhất** trên máy Mac: video phát bằng mpv (độ trễ thường dưới nửa giây, tự đuổi kịp khi bị chậm), còn comment thì bạn gõ ngay trên trang live của TikTok, trong Google Chrome của chính bạn.

- Lưu danh sách kênh, báo kênh nào đang live (có thông báo khi kênh vừa lên live).
- Bấm vào kênh: trang live mở trong Chrome để chat, video mpv nằm đè đúng lên khung video của TikTok.
- ttlive **không** chèn gì vào trang TikTok và không tự gửi comment. Comment do bạn tự gõ, tự gửi như bình thường.

## Tải về

| Máy Mac | Tải file |
| --- | --- |
| Apple Silicon (M1, M2, M3, M4…) | [ttlive_macos_apple-silicon.dmg](https://github.com/Vinh5905/ttlive-releases/releases/latest/download/ttlive_macos_apple-silicon.dmg) |
| Intel | [ttlive_macos_intel.dmg](https://github.com/Vinh5905/ttlive-releases/releases/latest/download/ttlive_macos_intel.dmg) |

Không biết máy loại nào: bấm  → Giới thiệu về máy Mac này. Dòng "Chip" ghi Apple M… là Apple Silicon, ghi Intel là Intel.

Các bản cũ và ghi chú thay đổi: [Releases](https://github.com/Vinh5905/ttlive-releases/releases).

## Cần có

- macOS 15 (Sequoia) trở lên.
- [Google Chrome](https://www.google.com/chrome/), đã đăng nhập TikTok trong một profile nào đó.

Không cần cài gì thêm: mpv đã có sẵn bên trong ttlive.

## Cài đặt

1. Mở file `.dmg` vừa tải, kéo **ttlive** vào thư mục **Applications**.
   Nhớ kéo vào Applications rồi mới mở: chạy thẳng từ cửa sổ dmg hay từ thư mục Tải về thì ttlive không tự cập nhật được.
2. Mở ttlive trong Applications. Lần đầu macOS sẽ chặn với thông báo kiểu *"Apple không thể xác minh ttlive…"*. Bấm **Xong** (đừng bấm Chuyển vào Thùng rác).
   ttlive được ký bằng chứng chỉ riêng của tác giả chứ không qua Apple (không có tài khoản Apple Developer trả phí), nên macOS hỏi một lần.
3. Mở **Cài đặt hệ thống → Quyền riêng tư & Bảo mật**, kéo xuống phần **Bảo mật**, thấy dòng *"ttlive đã bị chặn…"* thì bấm **Vẫn mở** (Open Anyway), nhập mật khẩu máy, rồi bấm **Vẫn mở** lần nữa.
   Trên macOS 15 và 26 cách chuột phải → Mở không còn bỏ qua được bước này; phải làm trong Cài đặt hệ thống như trên.
4. Xong. Từ lần sau mở bình thường, và các bản cập nhật cài tự động, không phải làm lại.

## Quyền ttlive sẽ hỏi

Chỉ hỏi khi cần, mỗi quyền một lần:

- **Tự động hóa → Google Chrome** (lần đầu mở một kênh): để đặt cửa sổ chat đúng chỗ và đóng nó khi bạn dừng xem. ttlive không đọc hay đổi nội dung trang.
- **Trợ năng** (Cài đặt hệ thống → Quyền riêng tư & Bảo mật → Trợ năng → bật ttlive): để tìm khung video của TikTok và đặt video mpv đè đúng lên đó, và để sau khi bạn gửi comment thì con trỏ quay lại ô chat. Chưa bật thì ttlive vẫn chạy, video được đặt theo vị trí ước lượng.
- **Keychain "Chrome Safe Storage"** (chỉ khi xem live bị giới hạn, ví dụ giới hạn tuổi): để đọc cookie TikTok của Chrome **trên máy bạn** cho riêng luồng đó. Nhập mật khẩu máy rồi bấm **Luôn cho phép** để khỏi bị hỏi lại. Cookie không được ghi ra file hay gửi đi đâu.

Các quyền này vẫn giữ nguyên sau mỗi lần cập nhật.

## Tự cập nhật

- ttlive tự kiểm tra bản mới lúc mở và mỗi 6 giờ. Bản mới được tải ngầm và **kiểm tra chữ ký** trước khi cài; bản không có chữ ký hợp lệ bị bỏ qua.
- Tải xong, ttlive hiện dòng *"Đã tải bản vX.Y.Z — Khởi động lại để cập nhật"*. Bấm **Khởi động lại**, hoặc cứ để đó: bản mới tự cài khi bạn thoát ttlive. ttlive không bao giờ tự khởi động lại khi bạn đang xem.
- Kiểm tra tay hoặc tắt tự cập nhật: **Cài đặt → Cập nhật**. Tắt thì ttlive chỉ báo có bản mới, bạn tự bấm tải.
- Danh sách kênh và cài đặt được giữ nguyên qua mọi bản cập nhật.

## Dữ liệu lưu ở đâu

- Danh sách kênh, cài đặt: `~/Library/Application Support/com.vinh5905.ttlive/`
- Nhật ký (để báo lỗi): `~/Library/Logs/ttlive/ttlive.log`

(Trong Finder: menu Đi → Đi tới Thư mục…, dán đường dẫn trên.)

## Gỡ cài đặt

1. Thoát ttlive, kéo **ttlive** trong Applications vào Thùng rác.
2. Muốn xóa sạch: xóa thêm hai thư mục ở mục trên.
3. Tùy chọn: Cài đặt hệ thống → Quyền riêng tư & Bảo mật → Trợ năng (và Tự động hóa): bỏ ttlive khỏi danh sách.

## Báo lỗi

Gửi kèm file `~/Library/Logs/ttlive/ttlive.log` (file này không chứa nội dung comment hay cookie).

## Phần mềm bên thứ ba

ttlive đi kèm [mpv](https://mpv.io) v0.42.0, bản build chính thức cho macOS từ [mpv-player/mpv](https://github.com/mpv-player/mpv/releases/tag/v0.42.0), không sửa đổi. mpv và các thư viện đi kèm (FFmpeg…) theo giấy phép GPLv2+ / LGPL; mã nguồn ở các trang dự án đó. mpv chạy như một chương trình riêng, ttlive chỉ mở nó.
