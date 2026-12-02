# Chính sách quyền riêng tư của Mjudio Remix cho Android

Cập nhật lần cuối: 03/12/2026

Mjudio Remix là ứng dụng DJ cho điện thoại, máy tính bảng và máy gập Android, do SSG Team phát triển. Chính sách này giải
thích ứng dụng Android làm gì với thông tin của bạn. Tóm tắt: **SSG Team không thu thập bất kỳ dữ liệu nào của bạn.** Ứng
dụng không có tài khoản, không đăng nhập, không có máy chủ của chúng tôi, không quảng cáo, không có công cụ phân tích dữ liệu (analytics) và không theo
dõi. Tệp nhạc và bản ghi âm của bạn ở lại trên thiết bị, trừ khi chính bạn chia sẻ chúng.

## 1. Chúng tôi là ai

Mjudio Remix do SSG Team phát hành.

- Email: sang89vh@icloud.com
- Điện thoại: +84356054323

## 2. Chúng tôi thu thập gì

Không gì cả. SSG Team không vận hành máy chủ nào cho ứng dụng này, và ứng dụng không gửi thông tin của bạn cho chúng tôi
hay cho bất kỳ công ty phân tích dữ liệu, quảng cáo hoặc theo dõi nào. Chúng tôi không bán, cho thuê hay chia sẻ thông tin của
bạn, vì chúng tôi không bao giờ nhận được thông tin đó.

Phần duy nhất của ứng dụng dùng Internet là Google Play Billing, thư viện của Google dùng để bán PRO (mục 7). Đó là lý
do ứng dụng có quyền "Internet" và "trạng thái mạng"; mã của chính ứng dụng không tạo kết nối mạng nào.

## 3. Những gì ở lại trên thiết bị

Để hoạt động, ứng dụng lưu những thứ sau trong bộ nhớ riêng của nó trên thiết bị. Ứng dụng khác không đọc được, và chúng
không được gửi cho chúng tôi.

- **Thư viện của bạn**: các bài bạn thêm (tên bài, nghệ sĩ, album, thể loại, năm, thời lượng, dung lượng, ảnh bìa), vị
  trí từng tệp, hot cue, vòng lặp đã lưu, lưới nhịp và hàng đợi automix.
- **Kết quả phân tích**: nhịp độ (BPM), lưới nhịp, tông, độ to và dữ liệu dạng sóng của từng bài, lưu theo dấu vân tay
  nội dung tệp để mỗi bài chỉ phải phân tích một lần.
- **Bản ghi**: các bản mix bạn ghi (WAV, và tệp AAC bạn xuất), nằm trong thư mục riêng của ứng dụng.
- **Bản sao tệp**: khi một nguồn tệp không cho ứng dụng giữ quyền mở tệp bạn đã chọn, ứng dụng giữ một bản sao trong thư
  mục riêng để bài vẫn phát được.
- **Mục gán MIDI**: các mục gán bộ điều khiển của bạn, lưu theo tên bộ điều khiển.
- **Gói âm thanh**: âm thanh của sampler do ứng dụng tạo ra trên thiết bị và giữ trong bộ nhớ đệm.
- **Cài đặt và trạng thái mua**: tùy chọn mixer, deck, sampler và đầu ra âm thanh, việc bạn đã xem phần giới thiệu hay
  chưa, và một bản sao trạng thái PRO để PRO dùng được khi không có mạng.

Ứng dụng tắt tính năng sao lưu dữ liệu ứng dụng của Android (`allowBackup="false"`), nên ứng dụng không sao chép các dữ
liệu này lên bản sao lưu đám mây.

## 4. Tệp nhạc của bạn

Bạn chọn những gì ứng dụng được dùng:

- **Tệp và thư mục** bạn chọn bằng trình chọn tệp của Android. Ứng dụng giữ quyền truy cập do Android cấp để mở lại đúng những tệp
  đó lần sau. Ứng dụng không thấy được tệp khác.
- **Thư viện nhạc trên thiết bị** (không bắt buộc). Nếu bạn chọn nguồn này, Android hỏi quyền đọc tệp âm thanh ("Nhạc và
  âm thanh"; trên Android 12 trở xuống là "Tệp và nội dung nghe nhìn"). Ứng dụng liệt kê các bài trên thiết bị và thêm
  những bài không có biện pháp chống sao chép (DRM). Ứng dụng chỉ đọc âm thanh, không đọc ảnh, video hay tài liệu.

Ứng dụng không bao giờ tải nhạc của bạn lên, không sửa và không xóa tệp nhạc của bạn.

## 5. Bản ghi

Tính năng ghi âm ghi lại chính âm thanh đầu ra của ứng dụng (bản mix), **không phải micrô**. Ứng dụng không dùng micrô và
không xin quyền micrô.

Một bản ghi chỉ rời khỏi ứng dụng khi bạn chọn:

- **Chia sẻ** gửi tệp bạn chọn tới ứng dụng bạn chọn trong bảng chia sẻ của Android (một tệp, một lần).
- **Lưu vào Nhạc** sao chép tệp vào thư mục Nhạc của thiết bị (`Music/Mjudio Remix`), nơi các ứng dụng khác thấy được.

## 6. Bộ điều khiển MIDI và Bluetooth

Bộ điều khiển MIDI qua USB và Bluetooth là tùy chọn. Android chỉ hỏi quyền "Thiết bị ở gần" (trên Android 11 trở xuống là
vị trí, vì Android khi đó yêu cầu quyền này để quét Bluetooth) khi bạn nhấn Tìm trong phần cài đặt MIDI. Ứng dụng chỉ dùng
quyền này để tìm và kết nối bộ điều khiển MIDI Bluetooth, và khai báo rằng không dùng việc quét để suy ra vị trí của bạn.
Không có thông tin nào về thiết bị của bạn được gửi đi.

## 7. Mua hàng (Google Play)

Mjudio Remix PRO được bán qua Google Play. Google xử lý thanh toán; chúng tôi không bao giờ thấy thông tin thanh toán, tên,
địa chỉ email hay tài khoản Google của bạn. Trên thiết bị, ứng dụng nhận từ Google Play sản phẩm PRO bạn đã mua, mã thông báo mua hàng (purchase token) và ngày tháng, kiểm tra chữ ký của Google, rồi giữ một bản sao trạng thái PRO để PRO dùng được khi không có mạng.

Để làm việc này, ứng dụng có thư viện Google Play Billing, thư viện này liên lạc với ứng dụng Cửa hàng Google Play trên
thiết bị và với máy chủ của Google. Google có thể thu thập thông tin về giao dịch mua và dữ liệu chẩn đoán của chính thư
viện theo [Chính sách quyền riêng tư của Google](https://policies.google.com/privacy). Giao dịch mua trên App Store
(iPhone, iPad, Mac) không chuyển sang Android, vì ứng dụng không có tài khoản.

Google Play cũng cung cấp cho nhà phát triển báo cáo bán hàng và, nếu bạn cho phép trong cài đặt thiết bị, báo cáo sự cố
và thống kê về ứng dụng. Google cung cấp những dữ liệu này theo chính sách riêng của Google.

## 8. Thông báo và phát nhạc nền

Trên Android 13 trở lên, ứng dụng hỏi quyền hiển thị thông báo một lần, vào lần phát đầu tiên. Thông báo xuất hiện khi
bản mix đang phát hoặc đang ghi lúc tắt màn hình, kèm nút tạm dừng hoặc dừng. Từ chối quyền này không làm ứng dụng ngừng
hoạt động.

## 9. Danh sách quyền

| Quyền | Để làm gì | Khi nào được hỏi |
|---|---|---|
| Nhạc và âm thanh (`READ_MEDIA_AUDIO`; `READ_EXTERNAL_STORAGE` trên Android 12 trở xuống) | Thêm bài từ thư viện nhạc trên thiết bị | Chỉ khi bạn chọn nguồn đó |
| Thiết bị ở gần (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`; vị trí trên Android 11 trở xuống) | Tìm và kết nối bộ điều khiển MIDI Bluetooth | Chỉ khi bạn nhấn Tìm trong cài đặt MIDI |
| Thông báo (`POST_NOTIFICATIONS`) | Thông báo khi phát / ghi âm | Một lần, vào lần phát đầu tiên |
| Dịch vụ nền trước, phát nội dung đa phương tiện | Giữ bản mix tiếp tục phát hoặc ghi khi tắt màn hình | Không hỏi (quyền thông thường) |
| Internet, trạng thái mạng, thanh toán | Chỉ cho Google Play Billing (mục 7) | Không hỏi (quyền thông thường) |

Ứng dụng không dùng vị trí, danh bạ, máy ảnh, micrô, ảnh hay lịch của bạn.

## 10. Lưu giữ và xóa dữ liệu

Dữ liệu của bạn ở lại trên thiết bị cho tới khi bạn xóa:

- **Thư viện**: phiên bản này chưa có nút xóa từng bài khỏi thư viện; xóa bộ nhớ của ứng dụng (bên dưới) sẽ xóa thư viện,
  kết quả phân tích và mọi thứ khác. Ứng dụng không bao giờ xóa tệp nhạc của bạn.
- **Xóa một bản ghi** trong danh sách Bản ghi: tệp WAV và bản AAC đã xuất bị xóa. Bản bạn đã lưu vào thư mục Nhạc hoặc đã
  chia sẻ vẫn ở nơi bạn đặt nó.
- **Xóa bộ nhớ của ứng dụng** (Cài đặt Android › Ứng dụng › Mjudio Remix › Bộ nhớ) hoặc **gỡ cài đặt ứng dụng** để xóa mọi
  thứ ứng dụng đã lưu trên thiết bị. Giao dịch mua PRO vẫn gắn với tài khoản Google của bạn; sau khi cài lại, hãy dùng Khôi
  phục giao dịch mua.

## 11. Trẻ em

Ứng dụng không hướng tới trẻ em và không thu thập thông tin cá nhân của bất kỳ ai, kể cả trẻ em.

## 12. Thay đổi chính sách

Nếu ứng dụng thay đổi cách xử lý thông tin của bạn, chúng tôi sẽ cập nhật chính sách này và ngày ở đầu trang trước khi
phát hành thay đổi, đồng thời cập nhật mục An toàn dữ liệu của ứng dụng trên Google Play.

## 13. Liên hệ

Câu hỏi về quyền riêng tư: sang89vh@icloud.com, hoặc +84356054323.

© 2026 SSG Team
