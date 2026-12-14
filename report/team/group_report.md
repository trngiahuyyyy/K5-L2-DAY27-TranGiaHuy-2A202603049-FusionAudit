# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: Cá nhân — Trần Gia Huy (`2A202603049`)
- Nhánh thực hiện: **Nhánh A (Cơ bản)**
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- **Bảng ngưỡng đã chốt (chờ gắn tag `lock-d27`):** xem [ket-qua/thresholds.yaml](../../ket-qua/thresholds.yaml). Toàn bộ 6 ngưỡng cấu hình (`calib_min_frames=3`, `moving_px=6.0`, `moving_speed_ms=1.0`, `size_cv=0.05`, `yaw_jump_deg=120`, `v_max_car_ms=50`, `no_support_frames=3`) đều được chọn từ phân bố 41 track trong `ket-qua/track_health_01..04.csv`; tiêu chí lô `calib_deg: 0.5` được giữ nguyên.
- **Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ:** xem [ket-qua/check_report.md](../../ket-qua/check_report.md). Bộ kiểm tra báo **8 cờ** trên `sequence_01..04`, đã xác nhận **8/8 cờ đúng** (Precision: `calib_step 1/1`, `moving_only 1/1`, `size_plausible 1/1`, `size_drift+yaw_flip 2/2`, `implied_speed 2/2`, `no_support 1/1`).
- **Tách calibration vs đồng bộ thời gian:**
  - `sequence_01 · cam03` (f8–19): cả xe đỗ (`18,7 px`) và xe chạy (`20,5 px`) đều lệch cùng mức (~1,10°) → **lỗi calibration (`SNS`)**.
  - `sequence_03 · cam05` (f0–9, kéo dài f0–19): xe đỗ khớp (`1,9 px`) còn xe chạy lệch mạnh (`12,5 px`, chênh lệch trung vị `9,7 px`, track 10 lên `92,3 px`) → **lỗi đồng bộ thời gian (`SNS`/`PRC`)**.
- **Sequence sạch:** `sequence_02` có `0` cờ; kiểm tra phân bố thô và 2 lượt kiểm mẫu (`cam03` f1) xác nhận sạch hoàn toàn, không hạ ngưỡng gây cờ giả.
- **Quỹ lượt mở ảnh đã dùng:** `16 / 30` lượt (chi tiết trong [ket-qua/audit_log.csv](../../ket-qua/audit_log.csv); tối đa 2 lượt/track, tối đa 7 lượt/sequence; còn lại **14 lượt** dự trữ cho `sequence_05`).

## 3. Kết quả sequence kiểm tra (sequence 05)

Chưa nhận gói dữ liệu hold-out `day27_holdout_seq05.zip` (coach phát sau mốc khóa `lock-d27`). Trạng thái hiện tại cho `sequence_05` là **`Hold` (`sync_signature=chua_kiem`)** trong `ket-qua/qc6.csv` và `ket-qua/decision.md`. Sau khi push tag `lock-d27` và giải nén `sequence_05` vào `data/`, sẽ chạy đúng 1 lần `fusion_checks_l2.py` bằng `ket-qua/thresholds.yaml` đã khóa để tạo `ket-qua/flags_holdout.csv` và dùng tối đa 14 lượt còn lại để xác nhận.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong [ket-qua/qc6.csv](../../ket-qua/qc6.csv) và [ket-qua/decision.md](../../ket-qua/decision.md)):

- **Release:** Toàn bộ `sequence_02` (3 camera, 10 track); phần cảm biến/calib của `sequence_01` (`cam01`, `cam05`, `cam03` f0–7), `sequence_03` (`cam01`, `cam03`), và `sequence_04` (`cam01`, `cam03`, `cam05`).
- **Rework (`SNS`):** `sequence_01 · cam03` (f8–19, hiệu chỉnh lại ngoại tham số ≤ 0,5°).
- **Rework (`SNS`/`PRC`):** `sequence_03 · cam05` (f0–19, đồng bộ lại timestamp để `moving - static ≤ 6,0 px`).
- **Rework (`LBL`):** `sequence_01 · track 3` f10–19 (size drift +25%), `sequence_03 · track 2` f6–9 (yaw flip 180°), `sequence_03 · track 4 & 6` f12–19 (ID swap 84 m/s), `sequence_04 · track 5` f0–19 (`l=9,50 m` vs LiDAR `4,77 m`).
- **Rework (`MDL`):** `sequence_04 · track 90` f4–11 (box ma 0 điểm LiDAR).
- **Hold (`chua_kiem`):** `sequence_05` (chờ gói hold-out và chạy bộ kiểm tra 1 lần sau `lock-d27`).

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và 3 câu Exit ticket nằm trong [report/team/2A202603049_TranGiaHuy.md](2A202603049_TranGiaHuy.md).
- Slide trình bày 5 trang (chỉ dùng bảng và biểu đồ từ số liệu, không dán ảnh dữ liệu): [ket-qua/present.pdf](../../ket-qua/present.pdf).
- Ghi chú sử dụng AI & kiểm chứng: chỉ dùng phân tích số liệu/mã nguồn (không đưa ảnh camera vào); toàn bộ kết quả được kiểm chéo lại trực tiếp bằng `labkit`, `fusion_checks_l2.py` và khoảng phân bố điểm LiDAR/detection 2D trong `data/sequence_01..04`.
