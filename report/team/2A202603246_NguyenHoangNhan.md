# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Nguyễn Hoàng Nhân
- **MSSV:** 2A202603246
- **Nhóm/ca:** Nhom_NguyenQuocHung, L2 · ca chiều (class-b)

## Phần việc phụ trách

Mình phụ trách gán nhãn cho các ảnh OMS `d22_wb06.jpg`–`d22_wb10.jpg` và gán Pose 17 điểm cho các ảnh được phân công `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg`.

- **OMS:** xác định các đối tượng `person`, `child_seat`, `item`; vẽ bounding box theo phần nhìn thấy; gán thuộc tính `seat`, cùng các thuộc tính của `person` là `age`, `belt`, `can_review`.
- **Pose:** gán một skeleton `person` cho mỗi người đủ scope, gồm 17 điểm từ ID 1 đến 17, và gán thuộc tính `seat` khớp với người trong ảnh.
- **Quy ước áp dụng:** theo seat map `zoe_rear_v1`, các vị trí quan sát được trong nhóm ảnh này là S3 và S5; không suy diễn S1/S2 vì camera không quan sát hàng ghế trước.

## Đóng góp và kiểm chéo

Mình hoàn thành lượt gán độc lập cho phạm vi được giao và rà lại danh sách ảnh, số lượng shape, label, seat và các điểm Pose trong hai file XML trước khi bàn giao.

Kết quả rà soát trên các file được giao:

- OMS có 5 ảnh và 8 box: 4 `child_seat`, 2 `person`, 2 `item`.
- Các `child_seat` nằm ở S3; hai `person` lần lượt ở S5 (`d22_wb08.jpg`) và S5 (`d22_wb09.jpg`). Hai `item` nằm ở S3 và S5 (`d22_wb10.jpg`).
- Pose có 4 ảnh và 5 skeleton: 2 người ở S3/S5 trong `d22_wb08.jpg`, 1 người ở S3 trong `d22_wb09.jpg`, 1 người ở S3 trong `d22_wb13.jpg`, và 1 người ở S3 trong `d22_wb20.jpg`.
- Mỗi skeleton có đủ cấu trúc 17 điểm. Các điểm ở ngoài ảnh được đánh dấu `outside=1`; các điểm bị che được đánh dấu `occluded=1`, không gán tọa độ giả để thay thế.

Trong lượt đối chiếu này, XML không chứa mã annotation shape riêng; vì vậy bằng chứng được định danh bằng tên ảnh, label, seat và thứ tự shape/skeleton trong ảnh. Các kết quả QC, review log và before/after cần được đối chiếu thêm từ hồ sơ nhóm khi nhóm hoàn thiện các file đó.

## Bằng chứng

| Tệp | Phạm vi bằng chứng | Kết quả đọc được |
|---|---|---|
| `report/team/oms.xml` | Job 26; ảnh `d22_wb06.jpg`–`d22_wb10.jpg` | 5 ảnh, 8 box; các label `child_seat`, `person`, `item`; seat S3/S5 |
| `report/team/pose.xml` | Job 27; ảnh `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg` | 5 skeleton, mỗi skeleton 17 điểm; thuộc tính seat S3/S5 |
| `TEAM.md` | Dòng phân công Nguyễn Hoàng Nhân | Xác nhận phạm vi OMS và Pose được giao |
| `config/seat_maps/zoe_rear.json` | Seat map của camera Zoe hàng sau | Căn cứ kiểm tra seat hợp lệ và vị trí quan sát |
| `docs/GUIDELINE.md` | Quy tắc OMS và Pose 17 | Căn cứ kiểm tra label, thuộc tính, `outside` và `occluded` |

Do trong workspace hiện chưa có `qc/qc_form.csv`, `qc/review_log.csv` và các báo cáo `before/after` tương ứng, báo cáo cá nhân này không kết luận Release/Hold/Rework và không khẳng định kết quả so sánh gold.
