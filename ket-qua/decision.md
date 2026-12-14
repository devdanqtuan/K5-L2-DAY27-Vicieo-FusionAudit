# Quyết định bàn giao · Day 27 (Nhóm Vicieo)

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số & Bằng chứng xác nhận trên ảnh | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | cam03 (frame 8–19) | Rework (`SNS`) | `calib_step = 1.10 deg` (`1/1`); xe đỗ ID 1 lệch `18.7 px`, xe chạy ID 8 lệch `20.5 px` sang trái trên ảnh | Hiệu chỉnh lại calibration `cam03` từ frame 8 về `<= 0.5 deg` (~9 px) rồi kiểm lại |
| sequence_01 | track 3 (frame 10–19) | Rework (`LBL`) | `size_drift +25%` (`1/1`); chiều dài `l: 4.35 -> 5.44 m`, trên ảnh `cam01` box dài vượt thân xe vàng | Sửa kích thước cuboid track 3 về `4.35 m` |
| sequence_01 | cam01, cam05 (cảm biến) | Release | `static_med = 2.4 px`, `moving_med = 2.0–2.2 px` | Cảm biến đạt ngưỡng; chỉ Hold gói nhãn track 3 |
| sequence_02 | Toàn bộ (cam01, cam03, cam05) | Release | `0` cờ; kiểm ảnh `cam03` frame 2 các cuboid khớp sát (`static 1.6–2.1 px`, `moving 2.3–3.1 px`) | Đạt chuẩn (sequence sạch) |
| sequence_03 | cam05 (frame 0–9) | Rework (`PRC`/`SNS`) | `moving_only` (`1/1`); xe đỗ ID 2 khớp (`1.9 px`), xe chạy ID 10 tụt sau thân xe (`12.5 px`, gap `9.7 px`) | Đồng bộ lại timestamp `cam05` frame 0–9 rồi kiểm tra lại |
| sequence_03 | track 2 (frame 6–9) | Rework (`LBL`) | `yaw_flip 180.0°` (`1/1`); mặt trước cuboid đảo ngược trên ảnh `cam01` frame 7 | Sửa hướng `yaw` track 2 về `-180°` |
| sequence_03 | track 4 & track 6 (frame 11→12) | Rework (`LBL`) | `implied_speed = 84 m/s` (`2/2`); ảnh `cam01` f11→f12 thấy rõ ID 4 và ID 6 tráo giữa 2 xe | Gán lại đúng `track_id` cho 2 xe từ frame 12–19 |
| sequence_04 | track 5 (frame 0–19) | Rework (`LBL`) | `size_plausible l=9.50 m` (`1/1`); ảnh `cam01` thấy box đỏ kéo dài quá thân xe vàng | Sửa kích thước cuboid track 5 về kích thước xe thật |
| sequence_04 | track 90 (frame 4–11) | Rework (`LBL`/`MDL`) | `no_support 0 pts` (`1/1`); ảnh `cam01` frame 6 là mặt đường trống hoàn toàn không có xe | Xóa box ma (ghost) track 90 |
| sequence_04 | cam01, cam03, cam05 (cảm biến) | Release (cảm biến) / Hold (nhãn) | `static_med = 1.8–3.1 px`, `moving_med = 2.1–2.9 px` | Cảm biến sạch; Hold đóng gói cuối cho tới khi sửa xong track 5 và track 90 |

> Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu). Toàn bộ 8/8 cờ đã được xác nhận bằng 11/30 lượt mở ảnh trong `ket-qua/audit_log.csv`.
