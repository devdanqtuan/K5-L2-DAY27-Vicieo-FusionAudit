# Báo cáo cá nhân — DangGiaTuan-2A202603067

## 1. Thông tin thành viên

- Họ tên: Đặng Gia Tuấn
- MSSV: 2A202603067
- Email: 26ai.tuandg@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P1 — Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) & Chủ repo

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đề xuất và chốt bộ ngưỡng trong `ket-qua/thresholds.yaml`: `moving_speed_ms: 1.5` (vì 25/41 xe đỗ <= 0.75 m/s, 16/41 xe chạy >= 6.77 m/s), `moving_px: 5.5` (tách `sequence_02` max 4.5 px khỏi `sequence_03 cam05` 4.1–13.8 px), `size_cv: 0.05` (38/41 track = 0.0, tách track 3 `sequence_01` = 0.1111), `yaw_jump_deg: 120` (chỉ track 2 `sequence_03` = 180°), `v_max_car_ms: 50` (xe thật <= 14.1 m/s, tách ID swap 84.5 m/s), `calib_min_frames: 3`, `no_support_frames: 3`, giữ nguyên `calib_deg: 0.5`.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_01 / frame 12 & 14 / track 1 & 8 / cam03` (`calib_step 1.10 deg`, **đúng**): khi chiếu cuboid 3D lên ảnh thấy cả xe đỗ (ID 1) lẫn xe chạy (ID 8) đều bị dời sang trái khoảng 19 px so với thân xe trên ảnh; ngoài ra đã xem `frame 15 / track 3 / cam01` (`size_drift +25%`, **đúng**): khung cuboid ID 3 dài vượt hẳn thân xe vàng.
- Một lần đổi ý khi thấy số liệu mới: Ban đầu định đặt `moving_px: 4.0`, nhưng khi kiểm tra `sequence_02` thấy `cam03` frame 1–2 có chênh lệch moving-static tới `4.5 px` (nhiễu lẻ 2 frame); nâng `moving_px: 5.5` kết hợp `calib_min_frames: 3` giúp `sequence_02` sạch hoàn toàn `0` cờ.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu giữa xe đỗ (`speed_ms <= 1.5`) và xe chạy (`speed_ms > 1.5`) trên cùng camera: ở `sequence_01 cam03` (f8–19) xe đỗ lệch `18.7 px` và xe chạy lệch `20.5 px` (cùng ~`1.10°` → calibration); ở `sequence_03 cam05` (f0–9) xe đỗ chỉ lệch `1.9 px` trong khi xe chạy lệch `12.5 px` (→ đồng bộ thời gian).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: `TEAM.md` (bảng 5 thành viên & ghi nhận T1), `ket-qua/thresholds.yaml` (6 ngưỡng kèm `# lý do:` từ `track_health_01..04.csv`).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng là lỗi đồng bộ thời gian giữa camera và LiDAR/nhãn (`moving_only`). Khi xe đứng yên độ lệch không đổi theo thời gian nên vẫn khớp ảnh; khi xe chạy ở tốc độ cao sẽ đi thêm quãng đường trong khoảng trễ `Δt` nên box lệch tỷ lệ theo tốc độ. Mã nguyên nhân gốc: `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để đảm bảo tính khách quan của tập kiểm tra độc lập (hold-out), tránh hiện tượng nhìn lỗi trên `sequence_05` rồi tinh chỉnh ngưỡng ngược lại (data leakage / overfitting). Tag `lock-d27` cố định bộ ngưỡng đã biện luận từ `sequence_01..04` để đo đúng năng lực tổng quát hóa.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là (1) tráo ID (`ID swap`) khiến cùng một `track_id` nhảy từ xe này sang xe khác ở frame kế tiếp, hoặc (2) lỗi gắn nhãn vị trí/tâm cuboid bị văng sai bất thường trên 1 frame (`bad box`). Dùng 1 lượt mở ảnh CVAT tại cặp frame chuyển tiếp để xem `track_id` đó có chuyển sang một chiếc xe vật lý khác hay vẫn nằm trên cùng một xe nhưng hộp bị kéo văng khỏi đám điểm LiDAR.
