# Báo cáo cá nhân — TranGiaHuy-2A202603049

## 1. Thông tin thành viên

- Họ tên: Trần Gia Huy
- MSSV: 2A202603049
- Email: (làm cá nhân, nộp qua tài khoản LMS cá nhân)
- Bí danh & vai trò trong nhóm: `P1` — Thực hiện cá nhân, kiêm nhiệm toàn bộ vai trò (Trưởng guideline, Người chạy lệnh, Trưởng nhật ký, Trưởng QC, Điều phối)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Đề xuất và khóa toàn bộ 6 ngưỡng trong `ket-qua/thresholds.yaml` tại tag `lock-d27` từ phân bố 41 track trên `track_health_01..04.csv`: `moving_speed_ms: 1.0` (24 xe đỗ `0,36–0,75 m/s` tách xa 16 xe chạy `6,77–13,36 m/s`), `moving_px: 6.0` (camera sạch max `4,48 px` vs lỗi đồng bộ `6,3–13,8 px`), `calib_min_frames: 3` (nhiễu đơn lẻ chỉ 1 frame vs lỗi thật 10–12 frame), `size_cv: 0.05` (38/41 track = `0,0`, 2 track ID-swap = `0,021`, track lỗi drift = `0,1111`), `yaw_jump_deg: 120` (40/41 track = `0°`, track 2 seq03 = `180°`), `v_max_car_ms: 50` (xe bình thường `≤ 14,1 m/s`, ID swap = `84,5 m/s`), `no_support_frames: 3` (xe thật `≥ 336` điểm, box ma `0` điểm suốt 8 frame); giữ nguyên `calib_deg: 0.5`. Bộ ngưỡng đã khóa bắt đúng **3/3 cờ** (0 cờ sai) khi chạy 1 lần trên tập hold-out `sequence_05` (`calib_step` cam01 f12–19 `0,75°` và ID swap track 3 & 8 f14→15 `95/91 m/s`).
- Một cờ đã xem và kiểm chứng (seq / frame / track / camera, đúng hay sai, vì sao): Cờ `size_plausible` ở `sequence_04`, frame 0–19, track 5, `cam01` (báo `l=9,50 m`). Kết luận: **đúng (true positive, `LBL`)** — ban đầu dễ nhầm tưởng đây là xe buýt/xe tải dài nên có thể là cờ giả, nhưng khi đo khoảng phân bố cụm điểm LiDAR bên trong hộp (`local x span = 4,77 m`, 224 điểm) và so chiều rộng box 2D trên `cam01` (`109,4 px` so với hình chiếu cuboid `155,4 px`), xác nhận đây là xe con bị kéo dài hộp gần gấp đôi.
- Một lần đổi ý khi thấy số liệu mới: Khi nhìn `track_health_03.csv`, thấy track 4 (`size_cv = 0,0208`) và track 6 (`size_cv = 0,0210`) có biến thiên kích thước khác 0, ban đầu nghi có thể là `size_drift` nhẹ và cân nhắc hạ `size_cv` xuống `0,01`. Tuy nhiên khi kiểm tra `implied_speed` tại frame 11→12 (`84,5 m/s` và `84,4 m/s`) và vị trí `x` (`23,0 m ↔ 31,5 m`), nhận ra thực chất hai xe đỗ bị **hoán đổi ID (`ID swap`)** khiến kích thước của hai xe (`4,42 m` và `4,48 m`) đổi chỗ cho nhau. Việc giữ nguyên `size_cv = 0,05` tiếp tục phát huy tác dụng trên `sequence_05`: cặp ID swap track 3 & 8 (`size_cv = 0,009`) được bắt gọn bằng `implied_speed` mà không sinh cờ `size_drift` giả.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: So sánh độ lệch hình chiếu (px) giữa **nhóm xe đỗ** và **nhóm xe chạy** trên cùng camera và cùng khoảng frame. Nếu **cả xe đỗ lẫn xe chạy đều lệch xấp xỉ nhau** từ một frame rồi giữ nguyên (như `sequence_01 · cam03` f8–19: xe đỗ `18,7 px`, xe chạy `20,5 px`; và `sequence_05 · cam01` f12–19: xe đỗ `13,4 px`, xe chạy `12,4 px`) thì là **lỗi calibration (`SNS`)**. Nếu **xe đỗ khớp ảnh** còn **chỉ xe chạy lệch mạnh theo tốc độ và cự ly** (như `sequence_03 · cam05` f0–9: xe đỗ `1,9 px`, xe chạy `12,5 px`, track 10 đạt `92,3 px`) thì là **lỗi đồng bộ thời gian (`SNS`/`PRC`)**.

## 3. Bằng chứng

- Toàn bộ hồ sơ kỹ thuật trong `ket-qua/`: `track_health_01..04.csv`, `thresholds.yaml` (khóa tại tag `lock-d27`), `flags_01..04.csv` (8/8 cờ đúng), `flags_holdout.csv` (3/3 cờ đúng trên `sequence_05`), `audit_log.csv` (21/30 lượt, reviewer `P1`), `check_report.md`, `qc6.csv` (15 dòng `seq × cam`), `decision.md`, `present.pdf` (5 slide), cùng `TEAM.md` và `report/team/group_report.md`.
- Ghi chú môi trường: CVAT local hiện ở v2.81 (chưa chiếu cuboid lên ảnh như từ v2.84), nên toàn bộ kiểm chứng hình chiếu và đối chiếu 2D/LiDAR được xác minh trực tiếp qua `day27_geometry.py`, `detections_2d.json` và point cloud `lidar/*.pcd`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng là **lệch đồng bộ thời gian (time-sync offset)** giữa camera và LiDAR/nhãn. Vì xe đỗ không thay đổi vị trí theo thời gian nên vẫn khớp trên ảnh, còn xe đang chạy đã di chuyển một quãng đường $\Delta s = v \cdot \Delta t$ trong khoảng lệch thời gian khiến cuboid chiếu lệch khỏi thân xe. Mã nguyên nhân gốc là **`SNS`** (lỗi đồng bộ cảm biến) hoặc **`PRC`** (lỗi quy trình/ghép timestamp xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: `sequence_05` đóng vai trò **tập kiểm tra giữ lại (hold-out)** để đánh giá khả năng tổng quát hóa của bộ ngưỡng trên dữ liệu chưa từng thấy. Nếu chỉnh ngưỡng sau khi đã xem kết quả `sequence_05`, bộ kiểm tra sẽ bị **rò dữ liệu / quá khớp (data leakage / overfitting)** vào tập kiểm tra, làm con số đánh giá mất tính khách quan và không còn phản ánh hiệu năng thật khi áp dụng lên các lô thu thập mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời:
     - **Hai nguyên nhân có thể:** (1) **Hoán đổi ID (ID swap)** — hai xe khác nhau đổi `track_id` cho nhau giữa frame $t$ và $t+1$ (hoặc 1 ID nhảy sang gán cho một xe khác cách đó ~8 m); (2) **Dịch chuyển/lỗi tọa độ cuboid đột ngột (position jump / outlier)** — cùng một chiếc xe nhưng người gán nhãn hoặc bộ theo dõi đặt sai vị trí cuboid ở một frame rồi bật lại.
     - **Một lượt mở ảnh để phân biệt:** Mở frame $t+1$ (frame ngay sau cú nhảy) với track bị cờ để xem vị trí mới của cuboid: nếu cuboid đang ôm khít một **chiếc xe khác** (và ID của xe cũ cũng đổi sang xe này hoặc mất dấu) thì là **ID swap**; nếu cuboid nằm trơ trọi ở vị trí lệch hẳn khỏi chiếc xe cũ (không khớp xe nào hoặc bật lại ở frame $t+2$) thì là **lỗi đặt vị trí cuboid đơn lẻ**.
