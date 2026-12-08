# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- **Level và ca học:** Level L2 — Ca chiều (`class-b`).
- **Mã gói bài làm:** `class-b-student` (gồm 20 ảnh bài làm `d22_wb01.jpg`–`d22_wb20.jpg`, kích thước chuẩn `960×640`), đối chiếu toàn vẹn SHA-256 trong [`qc/pack_manifest.jsonl`](../../qc/pack_manifest.jsonl). Trong 20 ảnh có **8 ảnh yêu cầu Pose 17** (`pose_required=true`: `d22_wb01.jpg`, `d22_wb03.jpg`, `d22_wb04.jpg`, `d22_wb05.jpg`, `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg`) và **10 ảnh có prelabel nhiễu** `work_noisy.xml` (`d22_wb11.jpg`–`d22_wb20.jpg`).
- **Seat map áp dụng:** `zoe_rear_v1` ([`config/seat_maps/zoe_rear.json`](../../config/seat_maps/zoe_rear.json)), camera nhìn hàng ghế sau xe Renault Zoe (`sviro_zoe_rear`):
  - `S1`, `S2` (hàng ghế trước): `not_present` — không nhìn thấy, gán vào sẽ bị checker báo lỗi `E_SEAT_LAYOUT`.
  - `S3` (ghế bên trái ảnh, dải x `0.0–0.35`): `observable`.
  - `S4` (ghế giữa băng sau, dải x `0.35–0.65`): `observable` (thường trống trong 20 ảnh của ca nhưng vẫn hợp lệ khi hông đặt ở giữa).
  - `S5` (ghế bên phải ảnh, dải x `0.65–1.0`): `observable`.
- **Giấy phép và quyền dữ liệu SVIRO:** Toàn bộ ảnh là cảnh **tổng hợp** (synthetic render, không phải hành khách thật) từ bộ dữ liệu **SVIRO / DFKI** (Dias da Cruz, Wasenmüller, Beise, Stifter, Stricker — *SVIRO: Synthetic Vehicle Interior Rear Seat Occupancy Dataset and Benchmark*, WACV 2020, https://sviro.kl.dfki.de/), phát hành theo giấy phép **CC BY-NC-SA 4.0** (ghi công DFKI/SVIRO, không dùng cho mục đích thương mại, giữ nguyên giấy phép khi chia sẻ lại; xem [`data/licenses/SVIRO.md`](../../data/licenses/SVIRO.md) và [`docs/DATA_USAGE.md`](../../docs/DATA_USAGE.md)). Nhóm giữ toàn bộ ảnh JPEG bài làm và `work_noisy.xml` trên máy lab (bị `.gitignore` loại trừ khỏi Git), đồng thời chạy `python -m oms_lab strip-metadata` để xóa khối `<meta>` khỏi 4 XML trước khi commit.

## Before/after và ca khó

### Tổng hợp số liệu trước và sau review

Từ kết quả `oms_lab normalize`, `oms_lab check` và `oms_lab compare` ([`reports/compare/compare.json`](../../reports/compare/compare.json)):

| Phiên bản | Ảnh OMS | Tổng box | Ảnh Pose | Skeleton | `ERROR` | `REVIEW` (`R_PENDING`) | Ghi chú |
|---|---:|---:|---:|---:|---:|---:|---|
| [`exports/before/`](../../exports/before/oms.xml) | 20 | 40 | 8 | 10 | 0 | 8 | Sót 1 box `child` ở `d22_wb08.jpg`, một số `belt=unknown`, `pose` lệch `seat`/hướng ở `wb09, wb13, wb20` |
| [`exports/after/`](../../exports/after/oms.xml) | 20 | **41** (`20 person` = 11 adult + 9 child, `15 child_seat`, `6 item`) | 8 | **10** | **0** | **9** | 9/9 box `age=child` đều bật `can_review=true`; 0 `R_CHILD_REVIEW_FLAG`; 10/10 skeleton khớp OMS `(image_uid, seat)` |

### Xử lý prelabel nhiễu (`work_noisy.xml` trên `d22_wb11`–`d22_wb20`)

File khởi tạo `data/prelabels/work_noisy.xml` gồm 10 ảnh, 19 box, 3 `ERROR` và 1 `REVIEW`. Trong vòng gán đầu và rà soát `after`, nhóm đã sửa triệt để:
- Lỗi layout `S1` → `S3` tại `d22_wb11.jpg` và bổ sung người ở ghế `S5`.
- Lỗi thiếu thuộc tính `belt` tại `d22_wb12.jpg` và `d22_wb19.jpg`, đồng thời chuyển box hành lý bị gán nhầm là `person` sang lớp `item` (`wb12, wb16, wb19`).
- Cảnh báo trùng box `R_DUP_SEAT` tại `d22_wb14.jpg`: xóa 1 box dư trùng trên `S3`.
- Sửa nhãn tuổi `adult` → `child` kèm bổ sung `child_seat` ở `d22_wb15.jpg`; bổ sung 4 box `child` bị thiếu ở `wb13, wb17, wb18, wb20` và bật `can_review=true`.

### Các ca sửa chính từ `before` sang `after` và đối chiếu overlap

1. **`d22_wb08.jpg` — Bổ sung box `child` bị sót (nguy cơ Rework):**
   - Trong `before/oms.xml`, ghế `S3` chỉ có `child_seat` (`845c2db7baf30990-b1`) mà sót mất box `person` (`age=child`), dù phần Pose vẫn có skeleton thứ hai (`845c2db7baf30990-p2`) và bản overlap của Đàm Trần Minh Quang có vẽ box bé.
   - **Xử lý:** Bổ sung `person` `845c2db7baf30990-b3` (`S3`, `age=child`, `belt=not_fastened`, `can_review=true`), đồng thời cập nhật `adult` `S5` (`845c2db7baf30990-b2`) từ `belt=unknown` → `not_fastened`, `occluded=1`.
2. **`d22_wb09.jpg` & `d22_wb20.jpg` — Lệch `seat` ở Pose skeleton:**
   - Trong `before/pose.xml`, cả hai skeleton `5adaf6423f2118eb-p1` (`wb09`) và `899305b791615060-p1` (`wb20`) đều đang để mặc định `seat="S3"`, không khớp với box `person` ở ghế phải `S5`.
   - **Xử lý:** Đổi thuộc tính `seat` thành `S5` cho cả 2 skeleton; cập nhật `wb09` adult `S5` (`5adaf6423f2118eb-b1`) từ `belt=unknown` → `not_fastened`.
3. **`d22_wb13.jpg` — Ca tối, trẻ nằm ngược và đảo chiều Pose 17:**
   - Em bé sơ sinh nằm đầu hướng về góc dưới trái trong vùng bóng tối (`S3`). Bản `before/pose.xml` (`b3c031e8f6ed0651-p1`) bị đảo ngược các cặp ID chẵn/lẻ so với trục ảnh và đặt cả 5 mốc đầu (`1–5`) là `outside=1`.
   - **Xử lý:** Tăng sáng ảnh gốc kiểm chứng toàn bộ đầu bé nằm trong khung hình → đảo lại 8 cặp ID (`2↔3` … `16↔17`) để số chẵn luôn ở bên phải ảnh, số lẻ ở bên trái ảnh theo `docs/GUIDELINE.md`, và đặt 5 điểm đầu `1–5` ở trạng thái `occluded` (`9 visible, 8 occluded, 0 outside`).
4. **`d22_wb17.jpg` & `d22_wb18.jpg` — Siết chặt khung box theo ngưỡng IoU và `occluded`:**
   - Trên `d22_wb17.jpg`, box `person` trẻ `S3` (`6ff1d6acf6ed5832-b1`) ban đầu có `ytl=224.56` trùm lên 64 px phần tựa đầu ghế trống; sau khi đối chiếu ảnh tăng sáng và bản overlap của Minh Quang đã thu gọn thành `ytl=288.60` (`[73.30, 288.60, 326.00, 607.20]`, khớp `IoU=1.000` với box trẻ trong overlap).
   - Trên `d22_wb18.jpg`, thu gọn cạnh phải `child_seat` `S5` (`7056a4b8651142f5-b1`) từ `xbr=940.70` → `915.00`; đồng thời rà bật cờ `occluded=1` cho các box bị cắt bởi mép khung hình (`wb07, 08, 09, 11, 12, 13, 14, 15, 17, 18, 19, 20`) và cập nhật `wb11` `S5` adult (`faf3e914a3845084-b1`) `belt=not_fastened`.
5. **Đối chiếu overlap độc lập lần 2 (Đàm Trần Minh Quang):**
   - Phạm vi: 5 ảnh OMS (`wb08, wb11, wb13, wb15, wb17`) và 3 ảnh Pose (`wb08, wb13, wb20`).
   - Kết quả OMS sau sửa `after`: khớp **14/14 box** với `IoU` từ **`0.925` đến `1.000`** trên 13 box; riêng `d22_wb13.jpg` box trẻ có `IoU=0.658` do bản overlap cắt vùng đầu tối ở `ybr=561.80` nên reviewer giữ box `b3c031e8f6ed0651-b2` (`ybr=597.37`). Các bất đồng hệ thống trong bản overlap (đảo `S3↔S5` trên 5 ảnh OMS, tắt `can_review=false` ở 4 ca `child` gây `R_CHILD_REVIEW_FLAG`, và để mặc định `seat=S3` trên 4 skeleton Pose) đều đã được phân xử theo seat map/guideline và ghi đầy đủ trong `qc/review_log.csv`.
6. **Ca khó về dây an toàn, vệt nắng và Pose scope:**
   - **`d22_wb01.jpg` (`e8e680bd647e83b3-b1`):** Người lớn ở `S3` có cánh tay phải che chéo vùng vai–hông nên giữ nguyên `belt=unknown` thay vì suy đoán; các ca còn lại đều thấy rõ không có dây đeo chéo nên thống nhất `not_fastened`.
   - **Vệt nắng cố định:** Ánh nắng chiếu lên tựa ghế và sàn xe tại `wb01, wb02, wb10, wb18` không phải vật thể rời nên không gán `item`.
   - **Pose scope:** Tất cả 10/10 người trong 8 ảnh Pose đều đạt đủ tiêu chí scope (từ `9` đến `16/17` điểm `visible` và đều có ≥ 1 mốc đầu `1–5` ở trạng thái `visible` hoặc `occluded`), không phát sinh ca `UNCERTAIN_SCOPE` phải bỏ skeleton; các điểm ra ngoài khung ở `wb01, 03, 08, 09, 20` đều dùng cờ `outside=1`.

## QC và quyết định bàn giao

- **Phiếu QC 4:** [`qc/qc_form.csv`](../../qc/qc_form.csv) — Hoàn tất cả 8 mục (`yes`), kèm tên ảnh, tổng hợp số lượng và `annotation_uid` kiểm chứng.
- **Nhật ký review:** [`qc/review_log.csv`](../../qc/review_log.csv) — 14 dòng ghi rõ vấn đề từ `before`, kết quả đối chiếu overlap với Minh Quang, trạng thái (`fixed`/`confirmed`), lý do phân xử và người kiểm.
- **Quyết định bàn giao đề xuất:** **`Release`** (kèm kiểm tra cuối cùng đủ 4 báo cáo cá nhân để `verify-submission` thông qua; tỷ lệ lỗi box cuối cùng đối chiếu với gold riêng của ca do Coach chấm).
  - **Căn cứ theo [`RUBRIC.md`](../../RUBRIC.md):**
    1. `exports/after/oms.xml` và `exports/after/pose.xml` đạt **0 `ERROR`**, `0 R_CHILD_REVIEW_FLAG`, 9/9 ca trẻ được xác nhận và bật `can_review=true`.
    2. Không bỏ sót trẻ (đã phát hiện và bổ sung trẻ tại `d22_wb08.jpg`), không dùng nhầm `S1/S2`.
    3. Toàn bộ 10 skeleton Pose đủ scope, đúng quy ước chẵn/lẻ theo ảnh, khớp 100% `(image_uid, seat)` với OMS.
    4. Đã thực hiện đối chiếu overlap độc lập, thu gọn khung box tăng độ khít IoU, hoàn tất phiếu QC 4, review log và xóa toàn bộ `<meta>` bảo vệ thông tin tài khoản CVAT.

## Phân công và lệnh chạy lại

- **Bảng phân công chính thức:** [`TEAM.md`](../../TEAM.md)
  - **Nguyễn Quốc Hưng (`2A202604038`):** Nhóm trưởng · Reviewer/QA · OMS `d22_wb01`–`d22_wb05` & Pose `wb01, wb03, wb04, wb05`; gộp `before`, đối chiếu overlap, sửa `after`, lập `qc_form.csv`, `review_log.csv`, `group_report.md`, kiểm và gắn tag nộp.
  - **Nguyễn Thế Anh (`2A202603242`):** Annotator chính sửa prelabel OMS `d22_wb11`–`d22_wb20` (`work_noisy.xml`).
  - **Nguyễn Hoàng Nhân (`2A202603246`):** Annotator chính OMS `d22_wb06`–`d22_wb10` & Pose `wb08, wb09, wb13, wb20`.
  - **Đàm Trần Minh Quang (`2A202603336`):** Annotator độc lập lần 2 (Overlap): OMS `wb08, wb11, wb13, wb15, wb17` & Pose `wb08, wb13, wb20`.

- **Lệnh tái lập kiểm tra từ gốc repo (PowerShell / `.venv`):**

```powershell
# 1. Cài gói và kiểm tra môi trường + unit test
python -m oms_lab install-pack --pack "../class-b-student"
python -m oms_lab preflight --config config/lab.yaml
pytest -q

# 2. Xóa metadata CVAT khỏi 4 file XML bài nộp
python -m oms_lab strip-metadata

# 3. Chuẩn hóa, kiểm tra và so sánh before vs after
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare

# 4. Kiểm tra toàn bộ gói nộp (manifest, XML, CSV, báo cáo MSSV)
python -m oms_lab verify-submission
```
