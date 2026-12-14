# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | `cam03` f8–19, độ lệch trung vị 1,10° (~19,2 px) ở cả xe đỗ lẫn xe chạy (`SNS`) |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | `cam05` f0–9, `moving - static = 9,7 px` (lỗi đồng bộ còn kéo dài tới f15 trên track 8, `SNS`/`PRC`) |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | Track 5 f0–19 gán `l=9,50 m`, nhưng cụm điểm LiDAR chỉ dài `4,77 m` (`LBL`) |
| size_drift | sequence_01, sequence_03 | 2 | 2 | 2 | 0 | 2/2 | Gồm 1 cờ `size_drift` (`sequence_01` track 3 f10–19, +25% chiều dài) và 1 cờ `yaw_flip` (`sequence_03` track 2 f6–9, lật 180°) (`LBL`) |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | Cặp track 4 & track 6 nhảy 84,4–84,5 m/s tại f11→12 do hoán đổi ID (`LBL`) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | Track 90 f4–11 có 0 điểm LiDAR và không có detection 2D tương ứng — box ma (`MDL`) |
| **Tổng** | **sequence_01..04** | **8** | **8** | **8** | **0** | **8/8** | Đã xem toàn bộ 8/8 cờ với 16/30 lượt trong `audit_log.csv` (dành 14 lượt cho `sequence_05`) |

## Sequence sạch (`sequence_02`) và kiểm tra độ chặt của ngưỡng

- **`sequence_02` có 0 cờ báo.** Trước khi kết luận sạch, đã rà lại phân bố thô trong `track_health_02.csv`, độ lệch theo từng camera/frame và kiểm mẫu 2 lượt trong `audit_log.csv` (`cam03` f1 track 2 & track 7):
  - Toàn bộ 10/10 track có `size_cv = 0,0`, `max_yaw_jump_deg = 0,0°`, chiều dài `l` trong `4,21–4,63 m`, số điểm LiDAR trong hộp `≥ 336` điểm/frame, tốc độ bước khung hình `≤ 13,6 m/s`.
  - Độ lệch hình chiếu trung vị cả 3 camera đều thấp: `cam01` = 1,91 px (max 0,18°), `cam03` = 2,24 px (max 0,21°), `cam05` = 2,29 px (max 0,24°), đều xa tiêu chí `0,5°` (~9 px).
  - Chênh lệch `moving - static` cực đại trong `sequence_02` chỉ là `4,48 px` tại **1 frame đơn lẻ** (`cam03` f1) và `4,32 px` (`cam05` f1).
- **Điều chỉnh ngưỡng:** Không hạ `moving_px` xuống dưới `4,5 px` và không hạ `calib_min_frames` xuống `1` vì sẽ sinh cờ giả tại `sequence_02` f1. Giữ nguyên bộ ngưỡng đã chốt (`moving_px = 6.0`, `calib_min_frames = 3`, `size_cv = 0.05`, `yaw_jump_deg = 120`, `v_max_car_ms = 50`, `no_support_frames = 3`) vì `sequence_02` thực sự sạch, ngưỡng không bị quá lỏng.

## Phân biệt đồng bộ và calibration (so sánh xe đỗ vs xe chạy)

| Sequence · Camera | Khoảng frame | Xe đỗ (trung vị px) | Xe chạy (trung vị px) | Chênh lệch (`moving - static`) | Kết luận & Mã gốc |
| --- | --- | ---: | ---: | ---: | --- |
| `sequence_01` · `cam03` | f0–7 (trước lỗi) | 1,6 px | 2,7 px | +1,1 px | Bình thường |
| `sequence_01` · `cam03` | f8–19 | **18,7 px** (vd. track 2 f8: 15,8 px) | **20,5 px** (vd. track 7 f8: 23,6 px) | +1,8 px | **Lệch calibration (`calib_step`, `SNS`)** — cả xe đỗ lẫn xe chạy đều nhảy cùng mức ~19–21 px (~1,10° > 0,5°) từ f8 trở đi |
| `sequence_03` · `cam05` | f0–9 | **1,9 px** (vd. track 3 f3: 3,3 px) | **12,5 px** (vd. track 7 f3: 14,7 px; track 10 f3: 92,3 px) | **+10,6 px** (trung vị theo frame: 9,7 px) | **Lệch đồng bộ thời gian (`moving_only`, `SNS`/`PRC`)** — xe đỗ khớp ảnh (~2 px), riêng xe chạy lệch mạnh theo tốc độ và cự ly (track 8 tăng dần lên 118,5 px ở f15) |
| `sequence_02` · `cam01/03/05` | f0–19 | 1,6–2,1 px | 2,3–3,1 px | ≤ 1,5 px | Sạch — không lỗi calib, không lỗi đồng bộ |

- Tóm tắt chuẩn theo mẫu:
  - **Calibration (`sequence_01`):** xe đỗ track 2 lệch **15,8 px** (trung vị nhóm xe đỗ **18,7 px**), xe chạy track 7 lệch **23,6 px** (trung vị nhóm xe chạy **20,5 px**) trên `cam03` frame 8–19 → cả hai nhóm cùng lệch xấp xỉ 1,10° → lỗi **calibration (`SNS`)**.
  - **Đồng bộ (`sequence_03`):** xe đỗ track 3 lệch **3,3 px** (trung vị nhóm xe đỗ **1,9 px**), xe chạy track 7 lệch **14,7 px** và track 10 lệch **92,3 px** (trung vị nhóm xe chạy **12,5 px**) trên `cam05` frame 0–9 → chỉ xe chạy lệch → lỗi **đồng bộ thời gian (`SNS`/`PRC`)**.

## Ghi chú nhánh và cách kiểm chứng

- Thực hiện theo **Nhánh A (Cơ bản)** (giữ nguyên 6 luật có sẵn trong `fusion_checks_l2.py`, không áp dụng chỉ số recall của Nhánh C).
- Ghi chú môi trường CVAT: máy đang cài CVAT v2.81 (chưa chiếu cuboid 3D lên ảnh camera như từ v2.84 trở lên), nên các con số hình chiếu, khoảng LiDAR và đối chiếu box 2D được kiểm chứng đồng thời trực tiếp từ dữ liệu số (`labels.json`, `calib_log.json`, `detections_2d.json`, `lidar/*.pcd`, `day27_geometry.py`) và cần đối chiếu trực quan lại khi nâng cấp CVAT ≥ v2.84.
