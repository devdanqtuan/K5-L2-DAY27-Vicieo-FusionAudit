# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: Vicieo (Lớp/Level: L2)
- Nhánh thực hiện: A
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã chọn và lý do từ `track_health_01..04.csv`: xem `ket-qua/thresholds.yaml` (`calib_deg: 0.5`, `calib_min_frames: 3`, `moving_px: 5.5`, `moving_speed_ms: 1.5`, `size_cv: 0.05`, `yaw_jump_deg: 120`, `v_max_car_ms: 50`, `no_support_frames: 3`).
- Bảng kết quả kiểm tra & tách calibration vs đồng bộ: xem `ket-qua/check_report.md` (tổng cộng **8/8 cờ đúng** trên `sequence_01..04`: `sequence_01` có `calib_step` cam03 f8–19 và `size_drift` track 3; `sequence_02` sạch với 0 cờ; `sequence_03` có `moving_only` cam05 f0–9, `yaw_flip` track 2 f6–9, và `implied_speed` ID swap track 4–6 f11–12; `sequence_04` có `size_plausible` track 5 và `no_support` box ma track 90 f4–11).
- Quỹ lượt mở ảnh đã dùng: `11 / 30` lượt (chi tiết trong `ket-qua/audit_log.csv`, mỗi lượt đủ `track_id`, `reason`, `finding`; còn dự phòng `19` lượt cho `sequence_05` hold-out).

## 3. Kết quả sequence kiểm tra (sequence 05)

Chưa có gói `day27_holdout_seq05.zip` từ coach (chạy đúng 1 lần vào `ket-qua/flags_holdout.csv` ngay sau khi đẩy tag `lock-d27`).

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):
- **Release:** `sequence_02` (toàn bộ `cam01`, `cam03`, `cam05` đều sạch, 0 cờ); phần cảm biến `cam01`, `cam05` của `sequence_01` và `cam01`, `cam03` của `sequence_03`.
- **Rework:** `sequence_01` (`cam03` từ frame 8 lỗi calibration `1.10 deg` — `SNS`; `track 3` từ frame 10–19 lỗi `size_drift` 25% — `LBL`); `sequence_03` (`cam05` frame 0–9 lỗi đồng bộ `moving-static 9.7 px` — `PRC`/`SNS`; `track 2` `yaw_flip` 180° — `LBL`; `track 4 & 6` ID swap `84 m/s` — `LBL`); `sequence_04` (`track 5` `l=9.50 m` — `LBL`; `track 90` box ma 0 điểm LiDAR — `LBL`/`MDL`).
- **Hold:** Nhãn 3D của `sequence_03` (`cam01`, `cam03`) và `sequence_04` chờ mở ảnh CVAT xác nhận và sửa xong các track lỗi mới Release.

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md` (5 thành viên).
- Nhóm tập trung hoàn thiện phần chính (nhánh A), không nộp phần cộng điểm Xưởng tính năng CVAT.
