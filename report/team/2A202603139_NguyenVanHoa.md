# Báo cáo cá nhân Day 22 OMS

- Họ tên: Nguyễn Văn Hoà
- MSSV: 2A202603139
- Nhóm: Nhom54, L2 ca sáng (class-a)

## Phần việc phụ trách

- Sửa prelabel OMS (`data/prelabels/work_noisy.xml`) cho 10 ảnh `d22_wa11`–`d22_wa20` trên CVAT: thêm box thiếu, xoá box thừa, sửa ghế, tuổi, dây an toàn, `can_review` và kích thước box.
- Bản before của tôi có 23 box; bản after 24 box sau khi bổ sung theo review.
- Sửa theo review và export lại bản after.

## Đóng góp và kiểm chéo

- So với prelabel, cả 10 ảnh đều đã được sửa: thêm người hoặc ghế trẻ bị thiếu ở `wa11`, `wa13`, `wa15`, `wa17`, `wa18`, `wa20`; bỏ box thừa ở `wa14`, `wa16`; mọi trẻ bật `can_review`.
- Sửa theo review: bổ sung `child_seat` trống S5 ở `wa13`; đổi ghế trẻ ở `wa20` từ S3 sang S5 và mở rộng box tới mũi giày; hạ cạnh trên box người S5 ở `wa11` (prelabel kéo tới trần xe); đổi belt trẻ ở `wa15`, `wa17` sang `not_fastened`; bật `occluded` cho ghế trẻ có trẻ ngồi ở `wa20`.
- 4 ảnh của tôi (`wa11`, `wa13`, `wa15`, `wa17`) được Giang gán độc lập: cùng số người, cùng ghế và tuổi ở mọi cặp.
- Ca đã giải quyết: ở `wa13` vật màu xám, vải hồng chấm bên phải trông như ghế xe bị nắng chiếu; so hoa văn với vải ghế xe (kẻ ô) và ảnh demo `d22_d04` thì đó là ghế trẻ trống, có túi xách treo phía trước, nên gán thêm `child_seat` S5.

## Bằng chứng

- Ảnh: `d22_wa11`–`d22_wa20`; các ảnh sửa sau review `d22_wa11`, `wa13`, `wa15`, `wa17`, `wa20`.
- Tệp: `exports/before/oms.xml`, `exports/after/oms.xml` (10 ảnh).
- Các dòng `wa11`, `wa13`, `wa15`, `wa17`, `wa20` trong `qc/review_log.csv`.

## Khó khăn và bài học

- Prelabel cố ý sai nhiều kiểu: sai ghế, thiếu người, box quá to. Không được tin box có sẵn, phải kiểm từng box trên ảnh.
- Ghế tính theo chỗ đặt hông: trẻ ngồi ghế trẻ bên phải là S5 dù box có thể lấn sang giữa.
