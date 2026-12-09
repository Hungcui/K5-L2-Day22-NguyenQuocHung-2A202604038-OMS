# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Đàm Trần Minh Quang
- **MSSV:** 2A202603336
- **Nhóm/ca:** Nhom_NguyenQuocHung, L2 · ca chiều (class-b)

## Phần việc phụ trách

Gán độc lập lần 2 trong task riêng: Gán độc lập từ ảnh trống (không xem bài người khác trước khi export before) gồm: OMS wb08, wb11, wb13, wb15, wb17 và Pose 17 wb08, wb13, wb20; xong gửi XML để đối chiếu và hỗ trợ rà qc/qc_form.csv.

## Đóng góp và kiểm chéo

Phụ trách gán độc lập lần 2 theo danh sách OMS tại `d22_wb08`, `d22_wb11`, `d22_wb13`, `d22_wb15` và `d22_wb17`; gán độc lập pose 17 trên `d22_wb08`, `d22_wb13` và `d22_wb20`. Không mở bản gán lần đầu trước khi export bản hiện tại. Sau export, đối chiếu `oms.xml` với `pose.xml` và hỗ trợ reviewer đối chiếu:

- Đối chiếu seat trên mỗi skeleton pose với box `person` OMS cùng ảnh; kiểm 4 skeleton pose, 68 điểm 17-keypoint và các cờ `outside`/`occluded`.
- Kiểm đồng bộ số box OMS trong 5 ảnh phụ trách: 14 box gồm person, child_seat và item; kiểm ghế quan sát được S3/S5, không dùng S1/S2.
- Đối chiếu Pose: ghi `outside` cho điểm ra ngoài khung và `occluded` cho điểm còn có căn cứ nhưng bị che, thay vì coi điểm ngoài ảnh là visible.

## Bằng chứng

Các bằng chứng nằm trong hai export XML: `oms.xml`, job OMS id 15, 5 ảnh OMS đã phụ trách và **tổng cộng 14 box**.

`pose.xml`, job Pose id 16, 3 ảnh và 4 skeleton pose đã gán. Các ca được nêu chi tiết gồm `d22_wb08`, `d22_wb11`, `d22_wb13`, `d22_wb15`, `d22_wb17` và `d22_wb20`.
