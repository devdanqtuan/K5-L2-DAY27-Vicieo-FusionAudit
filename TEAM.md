# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Vicieo
- Lớp / Level: L2
- Nhánh thực hiện: A
- Repo nhóm: `K5-L2-DAY27-Vicieo-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Đặng Gia Tuấn | 2A202603067 | 26ai.tuandg@vinuni.edu.vn | P1 | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Lâm Hoài Kim Ngân | 2A202603305 | 26ai.nganlhk@vinuni.edu.vn | P2 | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
|   3 | Nguyễn Thị Hồng Hạnh | 2A202603272 | 26ai.hanhnth@vinuni.edu.vn | P3 | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt) |
|   4 | Hoàng Minh Hải | 2A202603275 | 26ai.haihm@vinuni.edu.vn | P4 | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) |
|   5 | Tạ Ngọc Huyền Trang | 2A202603251 | 26ai.trangtnh@vinuni.edu.vn | P5 | Điều phối (giữ giờ, 5 slide) |

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: track 1 và track 2 (speed_ms ~0.57 m/s, độ lệch hình chiếu 0.9–1.1 px trên cam01/cam03)
- Xe chạy track: track 7 và track 8 (speed_ms 10.74–13.05 m/s, độ lệch hình chiếu 0.3–3.0 px trên cam01/cam03/cam05)
- Nhân chứng đang bất đồng (nếu có): Không — tại frame 0 cả 3 nhân chứng (điểm LiDAR, cuboid 3D, ảnh camera) đều khớp trong ngưỡng 0.3–3.4 px (lỗi cam03 chỉ bắt đầu từ frame 8)

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
