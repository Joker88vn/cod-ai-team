# Kế hoạch sản xuất video — Bến Xuân (Văn Cao)

> Lập ngày 2026-12-03. Kênh: COD Rock Ballad (em giả định — anh Đạo sửa nếu là kênh khác).
> Trạng thái: **chờ anh Đạo gửi file**. Chưa có hạn chót.

## Đầu vào cần từ anh Đạo
- Bản master (và stems vocal/beat nếu làm karaoke)
- Lời bài hát `.txt` đúng bản đã thu
- Ảnh/clip có sẵn (nếu có), hoặc ý tưởng hình ảnh

## Các bước
| # | Việc | Người làm | Xong khi |
|---|---|---|---|
| B1 | Gửi file đầu vào | anh Đạo | Có đủ master + lời trong thư mục bài |
| B2 | Kịch bản hình ảnh theo từng đoạn nhạc + prompt Flow (mẫu Subject / Outfit / Position & Props / Background / Lighting / Style / Camera; nhân vật giữ mặt nhất quán; test 1 clip trước rồi mới tạo tiếp) | Trưởng phòng soạn, anh Đạo chạy Flow | Có kịch bản + bộ prompt anh duyệt |
| B3 | Căn thời gian từng dòng lời khớp giọng hát | Lập trình viên | File thời gian lời, soát từng dòng không lệch |
| B4a | Dựng video bài hát: lời chữ nhỏ, 1 dòng/lần, tan biến kiểu Thanos | Lập trình viên | File MP4 1080p chạy hết bài |
| B4b | Dựng bản karaoke: lời to rõ ở dưới, font UTM HelvetIns, chữ "KARAOKE" ở góc, không ghi "no vocal" | Lập trình viên | File MP4 karaoke chạy hết bài |
| B5 | Soát: lời đúng chính tả, khớp nhạc, hình không lỗi; kiểm bài có nằm trong phạm vi cấp phép VCPMC/MeTub của kênh | Kiểm duyệt | Biên bản soát đạt |
| B6 | Tiêu đề, mô tả, tag, thumbnail theo chuẩn SEO kênh; gửi anh duyệt rồi mới đăng bằng COD Uploader | Trưởng phòng | Anh Đạo OK → video lên kênh |

## Thứ tự
B1 → (B2 ‖ B3 song song) → B4 → B5 → B6
