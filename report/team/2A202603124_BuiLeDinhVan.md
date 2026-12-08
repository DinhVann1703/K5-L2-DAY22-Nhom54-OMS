# Báo cáo cá nhân Day 22 OMS

- Họ tên: Bùi Lê Đình Văn
- MSSV: 2A202603124
- Nhóm: Nhom54, L2 ca sáng (class-a)

## Phần việc phụ trách

Trưởng nhóm, reviewer và người phụ trách QC.

- Gán OMS 5 ảnh trống `d22_wa01`–`d22_wa05` trên CVAT (8 box: 6 `person`, 2 `child_seat`), không có pose.
- Cài gói `class-a-student` bằng `install-pack`, tạo task CVAT của mình, hướng dẫn nhóm tạo task riêng trên CVAT cục bộ và quy ước tên file export.
- Gộp export của các thành viên thành `exports/before` và `exports/after` (OMS 20 ảnh, pose 8 ảnh), chạy `normalize`, `check`, `compare`, `strip-metadata`, `verify-submission`.
- Đối chiếu bản chính với lượt gán độc lập, quyết định các bất đồng, điền `qc/qc_form.csv`, `qc/review_log.csv`, `report/team/group_report.md`, `TEAM.md` và nộp bài.

## Đóng góp và kiểm chéo

- Kiểm chéo toàn bộ 20 ảnh: vẽ box của bản before lên ảnh (tăng sáng các ảnh tối) để tìm lỗi checker không bắt được. Tìm ra và giao sửa: thiếu `child_seat` trống S5 ở `wa13` (Hoà), trẻ ở `wa20` gán nhầm S3 (Hoà), box `wa11` kéo tới trần xe (Hoà), pose `wa08` S5 lệch vai và hông (Đức), lượt độc lập OMS của Giang gán nhầm `wa03` thay vì `wa08`.
- So hai lượt gán độc lập: OMS 14 đơn vị, 13/14 cặp IoU ≥ 0,85; pose 31/68 điểm khớp. Phân xử theo ảnh: `can_review` của trẻ và cờ `occluded` của ghế có trẻ ngồi theo bản chính; belt trẻ ở `wa15`, `wa17` theo lượt độc lập (`not_fastened`).
- Thống nhất quy ước cho cả nhóm sau review: belt `unknown` khi ảnh quá tối (`wa05`, `wa13`), `child_seat` có trẻ ngồi thì bật `occluded`.
- Ca đã giải quyết: `d22_wa05.jpg` gần như đen. Tôi tăng sáng file gốc, so với ảnh calibration `d22_c03` và demo `d22_d04`, xác định có ghế nôi (vải hồng chấm bị nắng chiếu) và em bé bên trong, gán `person` child + `can_review`, belt `unknown`, mở rộng box `child_seat` bao cả vỏ ghế.

## Bằng chứng

- Ảnh: `d22_wa01`–`d22_wa05` (phần gán), `d22_wa05.jpg` (ca khó), `d22_wa08`, `wa11`, `wa13`, `wa20` (lỗi tìm được khi review).
- Tệp: `exports/before/*.xml`, `exports/after/*.xml`, `reports/before`, `reports/after`, `reports/compare`, `qc/qc_form.csv`, `qc/review_log.csv` (20 dòng).
- Mục "Before/after và ca khó" và "QC và quyết định bàn giao" trong `report/team/group_report.md`.

## Khó khăn và bài học

- Checker chỉ bắt lỗi định dạng và quy tắc; thiếu người, thiếu ghế trống hay sai ghế phải nhìn ảnh mới thấy. Cả hai lượt gán cùng bỏ sót ghế trẻ ở `wa13`, nên gán độc lập không thay được việc review bằng mắt.
- Ảnh tối dễ bỏ sót trẻ, mà bỏ sót trẻ là Rework cả lô; cần tăng sáng và ghi rõ mức độ chắc chắn trong review log.
- Dùng CVAT cục bộ nên mỗi người một task; tôi phải gộp XML và kiểm tên ảnh, số ảnh trước khi chạy checker.
- Nhóm có dùng trợ lý AI để giải thích lệnh, viết script gộp XML và soạn nháp giấy tờ; tôi kiểm lại từng kết luận trên ảnh.
