# Báo cáo cá nhân — HoangMinhHai-2A202603275

## 1. Thông tin thành viên

- Họ tên: Hoàng Minh Hải
- MSSV: 2A202603275
- Email: 26ai.haihm@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P4 — Trưởng QC (`qc6.csv`, `decision.md`, kiểm mỗi nhận định có một con số)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Căn cứ `no_support_frames: 3` và `min_points: 10` (mọi xe thật trong `sequence_01..04` đều >= 15 điểm LiDAR mỗi frame, riêng track 90 `sequence_04` có `0` điểm suốt 8 frame `4..11`), kết hợp `car_size_range.l: [3.0, 6.0]` tách riêng track 5 `sequence_04` (`l = 9.50 m`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_04 / frame 6 / track 90 / cam01` (`no_support 0 pts`, **đúng**): khi chiếu cuboid ID 90 lên ảnh chỉ thấy mặt đường xám trống không hề có xe (box ma / ghost); ngoài ra đã xem `frame 5 / track 5 / cam01` (`size_plausible l=9.50 m`, **đúng**): khung cuboid kéo dài vượt xa thân xe vàng.
- Một lần đổi ý khi thấy số liệu mới: Ban đầu thấy `sequence_04` không có lỗi camera nào nên định gán `Release` cả sequence; nhưng khi kiểm tra bảng `track_health_04.csv` và `flags_04.csv` phát hiện track 5 dài `9.50 m` và track 90 không có điểm LiDAR, nên tách rõ: cảm biến `cam01/03/05` sạch nhưng nhãn cần `Rework` ở track 5 và track 90 (`Hold` đóng gói cuối).
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch theo từng nhóm vận tốc trên cùng camera và theo chuỗi frame: calibration gây bước nhảy đồng loạt cả xe đỗ lẫn xe chạy (`18.7 px` và `20.5 px` từ frame 8 ở `sequence_01 cam03`), còn đồng bộ giữ xe đỗ gần `1.9 px` trong khi xe chạy lệch `12.5 px` (`sequence_03 cam05`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: `ket-qua/qc6.csv` (12 dòng `sequence_01..04 × cam01/03/05`), `ket-qua/decision.md` (quyết định theo đơn vị nhỏ nhất đúng kèm số đo và điều kiện).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi đồng bộ thời gian (`moving_only`). Xe đỗ đứng yên nên lệch thời gian không làm thay đổi vị trí chiếu; xe chạy di chuyển nhanh nên tạo độ lệch tỷ lệ vận tốc. Mã nguyên nhân: `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để ngăn việc tối ưu ngược ngưỡng theo kết quả tập kiểm tra (hold-out leakage), bảo đảm đánh giá công bằng khả năng phát hiện lỗi của bộ ngưỡng trên dữ liệu chưa từng thấy.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân: (1) `ID swap` giữa 2 track khác vị trí qua 2 frame liên tiếp, hoặc (2) nhảy tọa độ hộp (`bad box`) do người gán nhãn kéo nhầm. Mở 1 lượt ảnh tại frame chuyển tiếp để xác định hộp có đang bám lên một chiếc xe khác vị trí trước đó hay không.
