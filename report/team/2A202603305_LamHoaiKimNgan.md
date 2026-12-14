# Báo cáo cá nhân — LamHoaiKimNgan-2A202603305

## 1. Thông tin thành viên

- Họ tên: Lâm Hoài Kim Ngân
- MSSV: 2A202603305
- Email: 26ai.nganlhk@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P2 — Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp & mốc `lock-d27`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Hỗ trợ chạy xuất `ket-qua/track_health_01..04.csv` cho thấy `calib_min_frames: 3` và `moving_px: 5.5` tách gọn `sequence_02` (max gap `4.5 px` chỉ trong 2 frame) khỏi `sequence_03 cam05` (gap `9.7 px` suốt frame 0–9).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_02 / frame 2 / track 7 / cam03` (kiểm chéo sequence sạch tại frame có chênh lệch moving-static `3.7 px`, **không có lỗi**): tất cả cuboid ID `2, 4, 6, 7, 9, 10` đều ôm khít thân xe trên ảnh; xác nhận `flags_02.csv = 0` cờ là chính xác.
- Một lần đổi ý khi thấy số liệu mới: Trước khi chạy `track_health` dự đoán `sequence_02` có thể cũng có cờ nhẹ do frame 1–2 của `cam03` nhích `4.5 px`; sau khi đối chiếu chuỗi frame liên tiếp thấy chỉ kéo dài 2 frame (`< 3`) và góc lệch `<= 0.24°`, đã xác nhận `sequence_02` là sequence sạch chuẩn.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Cặp số liệu trung vị `static_med` vs `moving_med` theo từng frame của một camera: khi cả hai cùng nhảy bậc lên `18.7 px` / `20.5 px` (`sequence_01 cam03`) là calibration; khi `static_med = 1.9 px` còn `moving_med = 12.5 px` (`sequence_03 cam05`) là đồng bộ.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: `ket-qua/track_health_01..04.csv`, `ket-qua/flags_01..04.csv`, `ket-qua/check_report.md`, kiểm mốc `python -m labkit --checkpoint team` và `thresholds`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi đồng bộ thời gian (`moving_only`), vì xe đỗ có vận tốc bằng 0 nên không bị ảnh hưởng bởi độ trễ timestamp giữa camera và LiDAR, còn xe chạy bị dịch chuyển vị trí theo vận tốc. Mã nguyên nhân: `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Khóa ngưỡng bằng tag `lock-d27` giúp tập `sequence_05` giữ đúng vai trò hold-out độc lập, không bị điều chỉnh ngưỡng theo kết quả tập kiểm tra, phản ánh trung thực độ chính xác của bộ kiểm tra nhóm.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Có thể do `ID swap` (tráo ID giữa 2 xe khác vị trí) hoặc `bad box` (cuboid bị vẽ/nhảy sai tọa độ ở 1 frame). Mở 1 lượt ảnh tại frame xảy ra bước nhảy để kiểm tra xem `track_id` có đang gắn lên một chiếc xe khác vị trí trước đó không.
