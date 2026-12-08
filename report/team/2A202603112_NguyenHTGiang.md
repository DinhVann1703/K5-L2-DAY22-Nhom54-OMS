# Báo cáo cá nhân Day 22 OMS

- Họ tên: Nguyễn H.T. Giang
- MSSV: 2A202603112
- Nhóm: Nhom54, L2 ca sáng (class-a)

## Phần việc phụ trách

- Gán pose 17 điểm cho 4 ảnh `d22_wa01`, `wa03`, `wa04`, `wa05` (4 skeleton: 1 người ở `wa01`, 2 người ở `wa03`, 1 trẻ ở `wa04`).
- Gán độc lập lần hai, không mở bài của người gán thứ nhất:
  - OMS 5 ảnh `wa08`, `wa11`, `wa13`, `wa15`, `wa17` (task riêng, không upload prelabel).
  - Pose 3 ảnh `wa08`, `wa13`, `wa20` (4 skeleton).
- Mỗi skeleton gắn thuộc tính `seat` trùng với box `person` cùng ảnh; ID 1–17 theo phía ảnh.

## Đóng góp và kiểm chéo

- Lượt độc lập của tôi là cơ sở để reviewer đo mức đồng thuận: OMS 13/14 cặp box IoU ≥ 0,85, cùng lớp, ghế, tuổi ở mọi cặp; pose 31/68 điểm khớp trong dung sai.
- Pose `wa08` người S5: lượt của tôi đặt vai, khuỷu và hông đúng khớp, bản chính đặt lệch vào trong (vai trái ảnh lệch 63 px). Reviewer chọn theo lượt của tôi và Đức đã sửa.
- Belt của trẻ ở `wa15`, `wa17`: tôi gán `not_fastened` vì ngực trẻ thấy rõ, không có dây chéo; bản cuối thống nhất theo cách này.
- Tôi sai ở hai chỗ và đã sửa: ban đầu gán độc lập nhầm `wa03` thay vì `wa08` (đã gán bổ sung `wa08`), và quên bật `can_review` cho trẻ ở `wa13`, `wa15`, `wa17` (bản chính đúng).
- Ca đã giải quyết: em bé trong ghế nôi ở `wa05` không đủ scope pose (không thấy mốc đầu ID 1–5, dưới 6 điểm visible vì vỏ ghế và bóng tối che) nên tôi không vẽ skeleton, box OMS vẫn giữ.

## Bằng chứng

- Ảnh: `d22_wa01`, `wa03`, `wa04`, `wa05` (pose), `d22_wa08`, `wa11`, `wa13`, `wa15`, `wa17` (OMS độc lập), `d22_wa08`, `wa13`, `wa20` (pose độc lập).
- Tệp: `exports/before/pose.xml` và `exports/after/pose.xml` (4 ảnh đầu), lượt độc lập `indep_oms.xml`, `indep_pose.xml` giữ trên máy nhóm.
- Các dòng `wa05` (pose), `wa08`, `wa13`, `wa15`, `wa17` trong `qc/review_log.csv`.

## Khó khăn và bài học

- Khó nhất là đặt vai và hông khi người mặc áo rộng hoặc ngồi nghiêng; hai người dễ lệch 10–30 px. Cần lấy khớp xương, không lấy mép áo.
- Pose đặt theo phía ảnh: ID chẵn là bên phải ảnh, không theo tay phải của người trong ảnh.
- Gán độc lập phải đúng danh sách ảnh; tôi kiểm lại tên ảnh trong task trước khi export.
