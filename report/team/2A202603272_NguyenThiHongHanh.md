# Báo cáo cá nhân — NguyenThiHongHanh-2A202603272

## 1. Thông tin thành viên

- Họ tên: Nguyễn Thị Hồng Hạnh
- MSSV: 2A202603272
- Email: 26ai.hanhnth@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt mở ảnh)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Căn cứ `max_yaw_jump_deg = 180.0°` của track 2 và `v_max` trong `sequence_03` (`84.4–84.5 m/s` ở track 4 và 6 so với tối đa `13.6 m/s` ở xe chạy bình thường), ủng hộ giữ `yaw_jump_deg: 120` và `v_max_car_ms: 50` để phân bổ quỹ mở ảnh tập trung đúng các track lỗi.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_03 / frame 3 & 4 / track 2 & 10 / cam05` (`moving_only 9.7 px`, **đúng**): trên ảnh frame 3 các xe đỗ (ID 1, 2, 3, 5) khớp sát khung, còn ở frame 4 xe chạy ID 10 tụt lại phía sau thân xe hồng; đồng thời đã xem `frame 7 / track 2 / cam01` (`yaw_flip`, **đúng**) và `frame 11→12 / track 4 & 6 / cam01` (`implied_speed 84 m/s`, **đúng**, thấy rõ 2 xe tráo ID).
- Một lần đổi ý khi thấy số liệu mới: Ban đầu thấy `sequence_03` track 4 và 6 có `size_cv` ~`0.021` trong `track_health_03.csv` nghĩ là nhiễu nhẹ bình thường, nhưng khi thấy `implied_speed` báo `84.5 m/s` và `84.4 m/s` tại cùng cặp frame `11 -> 12` mới nhận ra hai xe tráo ID cho nhau (nên kích thước hộp đổi nhẹ từ `4.42 m` sang `4.48 m`).
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Dựa vào xe đỗ: nếu xe đỗ (`speed_ms <= 1.5`) có độ lệch gần 0 (`1.9 px` ở `sequence_03 cam05`) còn xe chạy lệch `12.5 px` thì chắc chắn là đồng bộ; nếu cả xe đỗ cũng lệch lớn (`18.7 px` ở `sequence_01 cam03`) là calibration.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: Quản lý `ket-qua/audit_log.csv` (đủ 11 dòng với tổng quỹ `11/30` lượt cho `sequence_01..04`, mỗi track ≤ 1 lượt, mỗi sequence ≤ 5 lượt, đủ `track_id`, `reason`, `finding`).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi đồng bộ thời gian (`moving_only`), vì sai lệch tăng theo vận tốc trong khi xe đứng yên không bị lệch. Mã nguyên nhân: `SNS` (cảm biến/đồng hồ) hoặc `PRC` (quy trình ghép timestamp dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để tránh chỉnh ngưỡng theo dữ liệu kiểm tra (`sequence_05`), giữ đúng nguyên tắc đánh giá mù (blind hold-out) và chứng minh ngưỡng tìm được từ `sequence_01..04` là khách quan.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân là tráo ID (`ID swap`) giữa hai xe hoặc lỗi gán nhãn tọa độ hộp (`bad box`) bị dịch đột ngột. Mở 1 lượt ảnh tại frame chuyển tiếp để đối chiếu `track_id` trên ảnh xem hộp có nhảy sang một xe hoàn toàn khác không.
