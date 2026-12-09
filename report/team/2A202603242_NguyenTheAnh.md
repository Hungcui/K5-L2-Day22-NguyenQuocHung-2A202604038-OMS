# Báo cáo cá nhân Day 22 OMS — Nguyễn Thế Anh (2A202603242)

## Phần việc phụ trách

- **Vai trò:** Annotator chính sửa prelabel OMS (`work_noisy.xml`), sửa lỗi vòng `after` và đối chiếu `before`/`after` (`compare`) — Nhóm `Nhom_NguyenQuocHung`, Level L2, Ca chiều `class-b` (gói `class-b-student`).
- **Phạm vi ảnh:** 10 ảnh bài làm có prelabel nhiễu `d22_wb11.jpg`–`d22_wb20.jpg` (`prelabel=noisy` trong [`qc/pack_manifest.jsonl`](../../qc/pack_manifest.jsonl); kích thước `960×640`). Trong đó `d22_wb13.jpg` và `d22_wb20.jpg` thuộc tập 8 ảnh `pose_required=true`, cần đảm bảo `seat` của box `person` khớp với skeleton bên task Pose.
- **Loại nhãn & quy ước áp dụng:**
  - Gán và chuẩn hóa 3 lớp `person` (`seat`, `age`, `belt`, `can_review`), `child_seat` (kể cả ghế trẻ trống) và `item` (cạnh ngắn ≥ 20 px; loại trừ vệt nắng và bộ phận xe).
  - Tuân thủ seat map `zoe_rear_v1` ([`config/seat_maps/zoe_rear.json`](../../config/seat_maps/zoe_rear.json)): chỉ dùng các ghế quan sát được `S3` (trái ảnh), `S4` (giữa), `S5` (phải ảnh); loại bỏ hoàn toàn `S1`/`S2` từ prelabel.
- **Kết quả đạt được trên 10 ảnh phụ trách ([`exports/after/oms.xml`](../../exports/after/oms.xml)):** Tổng **24 box** (tăng từ 19 box nhiễu trong `work_noisy.xml`), gồm **11 `person`** (6 `adult`, 5 `child` đều bật `can_review=true`), **9 `child_seat`** (5 ghế có trẻ ngồi và 4 ghế trẻ trống tại `wb16 S5`, `wb17 S5`, `wb18 S5`, `wb20 S3`) và **4 `item`** (`wb12 S5`, `wb13 S5`, `wb16 S3`, `wb19 S3`), đạt **0 `ERROR`** và **0 `R_CHILD_REVIEW_FLAG`**.

## Đóng góp và kiểm chéo

- **Làm sạch prelabel nhiễu (`work_noisy.xml` → [`exports/before/oms.xml`](../../exports/before/oms.xml)):**
  - Khắc phục toàn bộ 3 `ERROR` và 1 `REVIEW` sẵn có trong `work_noisy.xml` cùng các lỗi bỏ sót: sửa lỗi layout `E_SEAT_LAYOUT` (`S1` → `S3`) và bổ sung `person` `S5` tại `d22_wb11.jpg`; bổ sung thuộc tính `belt` bị thiếu tại `d22_wb12.jpg` và `d22_wb19.jpg`; chuyển các box hành lý bị gán nhầm `person` sang `item` tại `wb12, wb16, wb19`; xóa 1 box trùng ghế `R_DUP_SEAT` trên `S3` tại `d22_wb14.jpg`; sửa nhãn tuổi `adult` → `child` kèm bổ sung `child_seat` `S5` tại `d22_wb15.jpg`; bổ sung 4 box `person` (`age=child`, `can_review=true`) bị bỏ sót tại `wb13, wb17, wb18, wb20`.
- **Phối hợp sửa lỗi vòng `after` và kiểm chéo với thành viên khác:**
  - **Với Reviewer/QA Nguyễn Quốc Hưng (`2A202604038`):** Rà soát từng box trên dải `wb11`–`wb20` giữa `before` và `after`, đối chiếu kết quả `compare`: đổi `belt=unknown` → `not_fastened` cho `adult` `S5` tại `d22_wb11.jpg` (`faf3e914a3845084-b1`), siết gọn bbox tại `d22_wb17.jpg` và `d22_wb18.jpg`, đồng thời bật cờ `occluded=1` cho các box bị cắt mép khung hình (`wb11, wb12, wb13, wb14, wb15, wb17, wb18, wb19, wb20`).
  - **Với Annotator độc lập (Overlap) Đàm Trần Minh Quang (`2A202603336`):** Đối chiếu chéo trên 4 ảnh giao nhau trong phạm vi `wb11`–`wb20` (`d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg`). Kết quả làm rõ hai điểm: giữ vững quy ước `S3` = trái ảnh, `S5` = phải ảnh và `can_review=true` cho trẻ (khắc phục lỗi đảo `S3↔S5` và tắt `can_review` bên overlap), giữ box ôm trọn đầu bé trong vùng tối ở `d22_wb13.jpg` (`ybr=597.37` thay vì cắt mất đầu ở `ybr=561.80`), đồng thời tiếp thu độ khít đỉnh đầu ở `d22_wb17.jpg` (`IoU=1.000` sau khi chỉnh `after`).
  - **Với Annotator Pose Nguyễn Hoàng Nhân (`2A202603246`):** Đối chiếu `seat` giữa OMS và Pose trên `d22_wb13.jpg` (`S3`) và `d22_wb20.jpg` (`S5`), xác nhận box `child` `899305b791615060-b1` nằm ở ghế phải `S5` làm căn cứ sửa skeleton `899305b791615060-p1` từ `S3` → `S5` ở bản `after`.
- **Các ca cụ thể đã xử lý:**
  1. **`d22_wb11.jpg` (`faf3e914a3845084-b1`, `b2`) — Sửa `E_SEAT_LAYOUT` từ prelabel & chốt `belt`/`occluded`:** Prelabel gán sai ghế `S1` (không quan sát được trên `zoe_rear_v1`) và bỏ sót người ở `S5`. Đã đưa về `S3`, bổ sung `person` `S5`, giữ đúng trục `S3/S5` khi đối chiếu bản overlap bị đảo ghế, rồi cập nhật `belt=not_fastened` cho `b1` và `occluded=1` cho cả 2 box ở `after`.
  2. **`d22_wb15.jpg` (`1d68e48fb28ae4c4-b1`, `b2`, `b3`) — Sửa nhầm tuổi `adult` → `child` và bổ sung `child_seat`:** Prelabel gán nhầm trẻ ngồi ghế phải `S5` thành `adult` và thiếu box `child_seat`. Đã sửa `age=child`, bật `can_review=true` (`0 R_CHILD_REVIEW_FLAG`), vẽ thêm `child_seat` `S5` (`b3`), và giữ đúng cặp `S3` (`adult`, `occluded=1`) / `S5` (`child`) trước bất đồng đảo ghế của bản overlap.
  3. **`d22_wb17.jpg` (`6ff1d6acf6ed5832-b1`) & `d22_wb18.jpg` (`7056a4b8651142f5-b1`, `b2`, `b3`) — Bổ sung trẻ thiếu & siết khung đạt chuẩn IoU:** Bổ sung 2 box `child` bị thiếu trong `work_noisy.xml`; ở vòng `after` đã thu gọn box `child` `S3` trên `d22_wb17.jpg` từ `[73.86, 224.56, 320.91, 607.49]` → `[73.30, 288.60, 326.00, 607.20]` (loại 64 px phần tựa đầu trống phía trên tóc bé, khớp `IoU=1.000` với overlap) và thu gọn `child_seat` `S5` trên `d22_wb18.jpg` từ `xbr=940.70` → `915.00` kèm bật `occluded=1` cho các box chạm mép dưới.

## Bằng chứng

Bảng tổng hợp 10 ảnh phụ trách trong [`exports/after/oms.xml`](../../exports/after/oms.xml):

| Ảnh | `annotation_uid` | Nhãn & thuộc tính bản cuối (`after`) | Xử lý chính từ `work_noisy.xml` / `before` → `after` |
|---|---|---|---|
| `d22_wb11.jpg` | `faf3e914a3845084-b1`, `b2` | `b1`: `person` `S5` (`adult`, `not_fastened`, `occ=1`); `b2`: `person` `S3` (`adult`, `not_fastened`, `occ=1`) | Sửa `S1` → `S3` (`E_SEAT_LAYOUT`), thêm `b1`, sửa `b1` `belt=unknown` → `not_fastened`, bật `occ=1`, phân xử bất đồng `S3↔S5` |
| `d22_wb12.jpg` | `801fe140ddf0bf3d-b1`, `b2` | `b1`: `item` `S5` (`occ=0`); `b2`: `person` `S3` (`adult`, `not_fastened`, `occ=1`) | Sửa `person` → `item` cho hành lý `S5`, bổ sung `belt` cho `b2`, bật `occ=1` (`after`) |
| `d22_wb13.jpg` | `b3c031e8f6ed0651-b1`–`b3` | `b1`: `item` `S5`; `b2`: `person` `S3` (`child`, `not_fastened`, `can_review=true`); `b3`: `child_seat` `S3` (`occ=1`) | Bổ sung `child` `S3` (`b2`, ôm trọn đầu trong vùng tối `ybr=597.37`), bật `occ=1` cho `b3`, khớp `seat=S3` với Pose `p1` |
| `d22_wb14.jpg` | `1bb3518b4f0903b3-b1` | `b1`: `person` `S3` (`adult`, `not_fastened`, `occ=1`) | Xóa 1 box dư trùng ghế `R_DUP_SEAT` trên `S3` từ prelabel, bật `occ=1` (`after`) |
| `d22_wb15.jpg` | `1d68e48fb28ae4c4-b1`–`b3` | `b1`: `person` `S5` (`child`, `not_fastened`, `can_review=true`); `b2`: `person` `S3` (`adult`, `occ=1`); `b3`: `child_seat` `S5` | Sửa `adult` → `child` (`b1`), thêm `child_seat` `S5` (`b3`), bật `occ=1` cho `b2`, giữ `can_review=true` trước overlap |
| `d22_wb16.jpg` | `94d19fd3b2438a36-b1`, `b2` | `b1`: `item` `S3`; `b2`: `child_seat` `S5` (ghế trống) | Sửa hành lý `S3` bị gán nhầm `person` thành `item`, giữ `child_seat` trống `S5` |
| `d22_wb17.jpg` | `6ff1d6acf6ed5832-b1`–`b3` | `b1`: `person` `S3` (`child`, `can_review=true`); `b2`: `child_seat` `S5` (trống); `b3`: `child_seat` `S3` (`occ=1`) | Bổ sung `child` `S3` (`b1`), thu gọn `ytl` `224.56` → `288.60` (`IoU=1.000` với overlap), bật `occ=1` cho `b3` |
| `d22_wb18.jpg` | `7056a4b8651142f5-b1`–`b3` | `b1`: `child_seat` `S5` (trống, `occ=1`); `b2`: `person` `S3` (`child`, `can_review=true`, `occ=1`); `b3`: `child_seat` `S3` (`occ=1`) | Bổ sung `child` `S3` (`b2`), thu gọn `xbr` `b1` (`940.70` → `915.00`), bật `occ=1` cho cả 3 box chạm mép dưới |
| `d22_wb19.jpg` | `f8fdc113c81e915b-b1`, `b2` | `b1`: `person` `S5` (`adult`, `not_fastened`, `occ=1`); `b2`: `item` `S3` | Bổ sung `belt` cho `b1`, sửa hành lý `S3` từ `person` → `item`, bật `occ=1` cho `b1` |
| `d22_wb20.jpg` | `899305b791615060-b1`–`b3` | `b1`: `person` `S5` (`child`, `can_review=true`); `b2`: `child_seat` `S3` (trống, `occ=1`); `b3`: `child_seat` `S5` | Bổ sung `child` `S5` (`b1`), bật `occ=1` cho `b2`, đối chiếu khớp `seat=S5` giúp sửa Pose `899305b791615060-p1` |

- **Tài liệu & log liên quan:** [`TEAM.md`](../../TEAM.md), [`qc/pack_manifest.jsonl`](../../qc/pack_manifest.jsonl), [`exports/before/oms.xml`](../../exports/before/oms.xml), [`exports/after/oms.xml`](../../exports/after/oms.xml), [`qc/review_log.csv`](../../qc/review_log.csv) (các mục `d22_wb11`, `wb13`, `wb15`, `wb17`, `wb18`, `wb20`), [`qc/qc_form.csv`](../../qc/qc_form.csv) (mục 1–8) và [`report/team/group_report.md`](group_report.md).
