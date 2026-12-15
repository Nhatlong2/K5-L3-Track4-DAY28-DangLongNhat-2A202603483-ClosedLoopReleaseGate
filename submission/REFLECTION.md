# Phản tư và khai báo sử dụng AI · Lab Day 28 (Buổi 13)

## 1. Khai báo sử dụng công cụ AI

- Công cụ đã dùng: Codex.
- Mục đích sử dụng: đọc đề, chuẩn bị môi trường, ghi năm dự đoán trước lần chạy số liệu, viết bản tham khảo CP1–CP5 và thử thách mở, chạy kiểm thử, đối chiếu kết quả và soạn báo cáo.

## 2. Kiểm chứng độc lập

Codex đếm trực tiếp từng phần tử `latencies_v2_ms` vượt 33,3 ms trong gói MSHV. Có 51/300 khung, tương ứng 17,0%, trùng `results/cp1_replay.json`. Mức 17,0% vượt ngưỡng 2,0%, khớp trạng thái R2 của hai ứng viên dùng nhận thức v2 chưa vá. Test B2 kiểm một lượt va chạm ở tiến độ 95% và xác nhận điểm 0.

Codex chạy đủ 26 bài pytest công khai và kiểm checksum của các tệp `FROZEN`. Người học tự chạy lại phép kiểm để xác nhận phần kiểm chứng cá nhân trước khi dùng bản tham khảo cho bài nộp.
