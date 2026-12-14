# Báo cáo cá nhân — TaNgocHuyenTrang-2A202603251

## 1. Thông tin thành viên

- Họ tên: Tạ Ngọc Huyền Trang
- MSSV: 2A202603251
- Email: 26ai.trangtnh@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P5 — Điều phối (giữ giờ, `group_report.md`, 5 slide `present.pdf`, phụ trách hold-out `sequence_05`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Theo dõi thảo luận chốt bộ ngưỡng `ket-qua/thresholds.yaml` dựa trên phân bố 41 track trong `track_health_01..04.csv` (giữ `calib_deg: 0.5`, đặt `moving_px: 5.5` và `calib_min_frames: 3` để tránh báo giả trên `sequence_02`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): Tổng hợp kết quả xác nhận ảnh toàn bộ 8/8 cờ của nhóm (`11/30` lượt trong `audit_log.csv`, precision `1/1` và `2/2` cho các luật), đặc biệt cặp lỗi tương phản `sequence_01 cam03 calib_step` vs `sequence_03 cam05 moving_only`, đưa vào `group_report.md` và `present.pdf`.
- Một lần đổi ý khi thấy số liệu mới: Ban đầu dự kiến chỉ kết luận theo mức `sequence`, nhưng khi xem số liệu `sequence_01` thấy `cam01` và `cam05` sạch (`2.0–2.4 px`), chỉ riêng `cam03` hỏng từ frame 8 (`18.7–20.5 px`), nên thống nhất chuyển toàn bộ quyết định về đơn vị nhỏ nhất (`camXX từ frame k` hoặc từng `track_id`).
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Độ lệch của xe đỗ (`speed_ms <= 1.5`) so với xe chạy (`speed_ms > 1.5`): calibration làm xe đỗ lệch gần bằng xe chạy (`18.7 px` vs `20.5 px`), còn đồng bộ làm xe đỗ khớp (`1.9 px`) và chỉ xe chạy lệch (`12.5 px`).

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: `report/team/group_report.md` (báo cáo tổng hợp nhóm) và `ket-qua/present.pdf` (5 slide số liệu, bảng biểu và sơ đồ không chứa ảnh dữ liệu).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi đồng bộ thời gian (`moving_only`), vì sai số chỉ xuất hiện trên vật thể đang di chuyển. Mã nguyên nhân gốc: `SNS` (cảm biến) hoặc `PRC` (quy trình xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để bảo toàn tính độc lập của tập hold-out `sequence_05`, tránh việc điều chỉnh ngưỡng dựa trên lỗi đã thấy ở tập kiểm tra làm sai lệch đánh giá năng lực tổng quát hóa.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là `ID swap` (tráo ID giữa hai xe ở gần nhau) hoặc lỗi đặt sai vị trí cuboid ở một frame (`bad box`). Dùng 1 lượt mở ảnh tại frame chuyển tiếp để kiểm tra xem cùng một `track_id` có đang nhảy sang một chiếc xe khác hay chỉ bị lệch box.
