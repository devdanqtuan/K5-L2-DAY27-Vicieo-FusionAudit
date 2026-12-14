# Bảng đúng/sai của bộ kiểm tra · Day 27

> Đã xác nhận trực quan toàn bộ **8/8 cờ** trên ảnh chiếu cuboid 3D (chi tiết 11 lượt trong `ket-qua/audit_log.csv`, ngân sách `11/30` lượt).

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | cam03 frame 8–19, 1.10 deg (~18.7–20.5 px); xe đỗ & chạy cùng lệch trái |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | cam05 frame 0–9, moving-static 9.7 px; xe đỗ khớp, xe chạy tụt lại |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 5 frame 0–19, l=9.50 m kéo dài quá thân xe vàng |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | track 3 frame 10–19, lệch 25% (4.35 -> 5.44 m), box dài vượt thân xe |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | track 2 frame 6–9, mặt trước cuboid đảo ngược 180 deg |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | track 4 & 6 frame 11–12, 84 m/s (tráo ID giữa 2 xe ở cam01) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 90 frame 4–11, 0 điểm LiDAR; trên ảnh là mặt đường trống (box ma) |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó: `sequence_02` sạch hoàn toàn (`0` cờ; đã kiểm chứng ảnh frame 2 `cam03` các cuboid khớp sát xe, độ lệch tối đa trên cả 3 cam `<= 0.24°`, chênh lệch moving-static tối đa chỉ `4.5 px` ở `frame 1-2` của `cam03`). Nhờ giữ `calib_min_frames: 3` và đặt `moving_px: 5.5`, bộ kiểm tra lọc sạch nhiễu lẻ 1–2 frame ở `sequence_02` và `sequence_04` mà vẫn bắt trọn `sequence_03 cam05` (`0..9`).

Phân biệt đồng bộ và calibration: xe đỗ track `1` (`sequence_01 cam03`, f8–19) lệch trung vị `18.7 px`, xe chạy track `8` lệch trung vị `20.5 px` trên `cam03` frame `8–19` (cùng lệch trái → calibration `SNS`); ngược lại xe đỗ track `2` (`sequence_03 cam05`, f0–9) khớp ở `1.9 px`, xe chạy track `10` lệch `12.5 px` trên `cam05` frame `0–9` (→ đồng bộ `PRC`/`SNS`).
