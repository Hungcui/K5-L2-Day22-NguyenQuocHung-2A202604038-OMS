# Báo cáo cá nhân Day 22 OMS — Nguyễn Quốc Hưng (2A202604038)

## Phần việc phụ trách

- **Vai trò:** Nhóm trưởng · Reviewer/QA (Level L2, Ca chiều `class-b`, gói `class-b-student`).
- **Thiết lập môi trường & quản lý repo:** Fork repo nhóm, khởi tạo `.venv`, cài đặt gói ảnh lớp qua `oms_lab install-pack`, kiểm tra `preflight` (`OFFLINE_READY`), chạy bộ unit test (`pytest -q`: 33 passed), cập nhật [`TEAM.md`](../../TEAM.md) và [`qc/pack_manifest.jsonl`](../../qc/pack_manifest.jsonl).
- **Gán nhãn chính (Primary):**
  - **OMS (5 ảnh, 8 box):** `d22_wb01.jpg`–`d22_wb05.jpg` (3 người lớn, 3 trẻ nhỏ kèm `can_review=true`, 2 `child_seat`).
  - **Pose 17 (4 ảnh, 5 skeleton):** `d22_wb01.jpg`, `d22_wb03.jpg`, `d22_wb04.jpg`, `d22_wb05.jpg`.
- **Review, đối chiếu & tổng hợp bàn giao:** Thu thập XML từ 3 thành viên còn lại, gộp [`exports/before/`](../../exports/before/oms.xml), đối chiếu chéo với bản overlap độc lập của Đàm Trần Minh Quang, rà ảnh tăng sáng để xuất [`exports/after/`](../../exports/after/oms.xml), hoàn thiện [`qc/qc_form.csv`](../../qc/qc_form.csv), [`qc/review_log.csv`](../../qc/review_log.csv), viết [`report/team/group_report.md`](group_report.md) và chịu trách nhiệm chạy `strip-metadata`, `verify-submission`, gắn tag `day22-submission`.

## Đóng góp và kiểm chéo

- **Kiểm chéo bài của Nguyễn Hoàng Nhân (`wb06–wb10` OMS; `wb08, 09, 13, 20` Pose):**
  - Rà soát từng box và từng bộ xương trên ảnh tăng sáng; kiểm tra logic ánh xạ `seat` giữa task OMS và task Pose.
- **Kiểm chéo bài của Nguyễn Thế Anh (`wb11–wb20` OMS sửa từ `work_noisy.xml`):**
  - Đối chiếu lại 10 ảnh prelabel nhiễu để chắc chắn các lỗi `E_SEAT_LAYOUT` (`wb11`), thiếu `belt` (`wb12, wb19`), trùng box `R_DUP_SEAT` (`wb14`) và sót `child`/`child_seat` (`wb13, wb15, wb17, wb18, wb20`) đã được khắc phục hết; tinh chỉnh độ khít box và cờ `occluded=1`.
- **Đối chiếu overlap độc lập với Đàm Trần Minh Quang (`wb08, 11, 13, 15, 17` OMS; `wb08, 13, 20` Pose):**
  - Chạy khớp cặp IoU giữa bản nhóm với bản overlap của Quang (`14/14` box khớp ở vòng `after` với `IoU` từ `0.925–1.000` trên 13 box, riêng trẻ ở `wb13` đạt `0.658`), tổng hợp và phân xử các bất đồng về `S3↔S5`, `can_review`, và `seat` của Pose vào `qc/review_log.csv`.
- **Ba ca khó tiêu biểu đã trực tiếp phát hiện và giải quyết:**
  1. **`d22_wb08.jpg` — Phát hiện và bổ sung box trẻ bị sót:** Khi kiểm chéo OMS `before` của Hoàng Nhân với Pose (`845c2db7baf30990-p2`) và overlap của Minh Quang, phát hiện thiếu box `person` cho bé gái trên ghế trẻ `S3`. Đã bổ sung box `845c2db7baf30990-b3` (`age=child`, `belt=not_fastened`, `can_review=true`) và sửa `belt` người lớn `S5` từ `unknown` → `not_fastened` (tránh lỗi bỏ sót trẻ gây Rework).
  2. **`d22_wb13.jpg` — Tăng sáng ảnh tối và sửa ngược chiều Pose 17:** Em bé sơ sinh nằm đầu hướng xuống góc dưới trái trong vùng bóng tối nên bản `before` (`b3c031e8f6ed0651-p1`) đánh nhầm 5 điểm đầu `1–5` là `outside=1` và đảo ngược thứ tự chẵn/lẻ của cơ thể. Đã tăng sáng kiểm chứng vị trí đầu bé nằm trong khung, đảo lại đúng 8 cặp ID (`chẵn=phải ảnh`, `lẻ=trái ảnh`) và đặt 5 điểm đầu sang `occluded`.
  3. **`d22_wb17.jpg` — Siết khung box trẻ theo ngưỡng IoU ≥ 0,85:** Box `6ff1d6acf6ed5832-b1` ở bản `before` lấy thừa 64 px phần tựa đầu ghế trống phía trên tóc bé (`ytl=224.56`). Sau khi đối chiếu ảnh tăng sáng và overlap, đã chỉnh lại `ytl=288.60` (`[73.30, 288.60, 326.00, 607.20]`, khớp `IoU=1.000` với overlap).

## Bằng chứng

- **Phần gán chính (`d22_wb01`–`d22_wb05` trong `exports/after/`):**
  - `d22_wb01.jpg`: `e8e680bd647e83b3-b1` (`person` `S3`, `adult`, `belt=unknown` do tay che hông, `occluded=1`) & Pose `e8e680bd647e83b3-p1` (`9 visible, 6 occluded, 2 outside`).
  - `d22_wb02.jpg`: `ec4606aa0b22007a-b1` (`person` `S5`, `adult`, `not_fastened`), loại trừ vệt nắng trên sàn khỏi lớp `item`.
  - `d22_wb03.jpg`: `736df97a23bc2eb4-b1` (`adult` `S5`), `736df97a23bc2eb4-b2` (`child` `S3`, `can_review=true`, `R_PENDING`) & 2 Pose `p1, p2`.
  - `d22_wb04.jpg`: `92258c17549c4aac-b1` (`child` `S3`, `can_review=true`), `92258c17549c4aac-b2` (`child_seat` `S3`) & Pose `p1` (`16 visible, 1 occluded`).
  - `d22_wb05.jpg`: `34a27eb5dca8b327-b1` (`child` `S3`, `can_review=true`), `34a27eb5dca8b327-b2` (`child_seat` `S3`) & Pose `p1` (`11 visible, 6 occluded`).
- **Phần review và sửa lỗi (`exports/after/`, `qc/review_log.csv`):**
  - `d22_wb07.jpg` (`88a2c15bb15e9de9-b1`), `d22_wb08.jpg` (`845c2db7baf30990-b2, b3, p1, p2`), `d22_wb09.jpg` (`5adaf6423f2118eb-b1, b2, p1`), `d22_wb11.jpg` (`faf3e914a3845084-b1, b2`), `d22_wb13.jpg` (`b3c031e8f6ed0651-b2, b3, p1`), `d22_wb15.jpg` (`1d68e48fb28ae4c4-b1`), `d22_wb17.jpg` (`6ff1d6acf6ed5832-b1, b3`), `d22_wb18.jpg` (`7056a4b8651142f5-b1, b2, b3`), `d22_wb20.jpg` (`899305b791615060-b2, p1`).
- **Hồ sơ kiểm tra:** [`qc/qc_form.csv`](../../qc/qc_form.csv), [`qc/review_log.csv`](../../qc/review_log.csv), [`reports/compare/compare.json`](../../reports/compare/compare.json) và [`report/team/group_report.md`](group_report.md).
