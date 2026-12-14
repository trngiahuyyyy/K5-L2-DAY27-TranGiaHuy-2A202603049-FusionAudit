# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Cá nhân — TranGiaHuy
- Lớp / Level: K5-L2
- Nhánh thực hiện: A (Cơ bản)
- Repo nhóm: `K5-L2-DAY27-TranGiaHuy-2A202603049-FusionAudit`

## Thành viên

Thực hiện bài lab theo hình thức cá nhân (1 thành viên kiêm toàn bộ vai trò, dùng bí danh `P1` trong cột `reviewer` của `ket-qua/audit_log.csv`).

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Trần Gia Huy | 2A202603049 | (cá nhân) | P1 | Kiêm nhiệm: Trưởng guideline, Người chạy lệnh, Trưởng nhật ký, Trưởng QC, Điều phối |

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: track 1 (`v = 0,58 m/s`, lệch hình chiếu `0,96 px` trên `cam01` và `1,37 px` trên `cam05`), track 2 (`v = 0,57 m/s`, lệch `0,87 px` trên `cam01` và `1,07 px` trên `cam03`), cùng các track 3–6 (`0,36–0,58 m/s`).
- Xe chạy track: track 7 (`v = 13,05 m/s`, lệch `0,78 px` trên `cam01`, `2,95 px` trên `cam03`, `2,27 px` trên `cam05`), track 8 (`v = 10,74 m/s`, lệch `0,34–1,19 px`), cùng các track 9–10.
- Nhân chứng đang bất đồng (nếu có): Không có bất đồng ở frame 0 của `sequence_01`. Cả ba nhân chứng (điểm LiDAR ≥ 345 điểm/xe, cuboid 3D, và hình chiếu lên ảnh 3 camera) đều đồng thuận với độ lệch trung vị toàn cảnh chỉ `1,2 px` (`cam01`), `1,2 px` (`cam03`) và `1,5 px` (`cam05`). *(Ghi chú môi trường: CVAT local hiện ở bản v2.81 chưa hỗ trợ chiếu cuboid lên ảnh như từ v2.84, nên các con số hình chiếu được kiểm chứng trực tiếp bằng `day27_geometry.py` và `detections_2d.json`.)*

## Cá nhân

Báo cáo cá nhân (kèm 3 câu Exit ticket):

```text
report/team/2A202603049_TranGiaHuy.md
```
