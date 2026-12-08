# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- Nhóm: Nhom54, lớp L2, ca sáng. Gói `class-a-student` (20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg`), cài bằng `install-pack`, manifest `qc/pack_manifest.jsonl`.
- Seat map `config/seat_maps/zoe_rear.json` (camera hàng sau Renault Zoe): S1, S2 `not_present`; S3 trái ảnh, S4 giữa, S5 phải ảnh. Ghế xác định theo chỗ đặt hông, không theo đầu hay tay. Bộ ảnh của nhóm không có người ngồi S4.
- Ảnh SVIRO render (synthetic), giấy phép CC BY-NC-SA 4.0 (SVIRO / DFKI, `data/licenses/SVIRO.md`). Ảnh lớp, prelabel và file ZIP giữ trên máy, không đưa lên fork.
- Calibration: cả nhóm xem `d22_c01`–`d22_c04` và ảnh demo `d22_d04` để thống nhất: ghế trẻ trống vẫn gán; trẻ chỉ khi ngồi trong ghế trẻ / ghế nôi; dây an toàn chỉ `fastened` khi thấy dây chéo vai–hông.

## Before/after và ca khó

Checker không phát hiện thiếu người hay sai ghế, nên reviewer vẽ box lên cả 20 ảnh (tăng sáng các ảnh tối) và đối chiếu với lượt gán độc lập. Chi tiết từng vấn đề ở [qc/review_log.csv](../../qc/review_log.csv).

| | before | after |
|---|---:|---:|
| Ảnh OMS / pose | 20 / 8 | 20 / 8 |
| Box / skeleton | 40 / 9 | 41 / 9 |
| ERROR checker | 0 | 0 |
| REVIEW checker | 8 (R_PENDING, trẻ có can_review) | 8 (như trên) |

Sửa sau review:
- `d22_wa13.jpg`: cả hai lượt bỏ sót child_seat trống bên phải (ghế xám, vải hồng chấm bị nắng chiếu, túi xách treo phía trước), bổ sung `child_seat` S5.
- `d22_wa20.jpg`: trẻ ngồi ghế trẻ bên phải bị gán S3, sửa S5; mở rộng box tới mũi giày.
- `d22_wa11.jpg`: box người S5 kéo lên tới trần xe (sót từ prelabel), hạ xuống đỉnh đầu.
- `d22_wa05.jpg`: ảnh rất tối; tăng sáng file gốc mới thấy ghế nôi và em bé. Gán `person` child + `can_review`, belt `unknown`; mở rộng box `child_seat`. Đây là ca chưa chắc chắn nhất, để Coach đối chiếu.
- `d22_wa08.jpg` pose S5: vai, khuỷu, hông lệch tới 63 px giữa hai lượt; xem ảnh thấy lượt độc lập đặt đúng khớp, bản chính đã sửa 6 điểm.
- Belt trẻ ở `wa15`, `wa17` thống nhất `not_fastened` (ngực thấy rõ, không dây); `wa05`, `wa13` để `unknown` vì quá tối.

Đối chiếu hai lượt gán độc lập (bản chính before với lượt của Giang):
- OMS 5 ảnh `wa08`, `wa11`, `wa13`, `wa15`, `wa17`: 14 đơn vị, hai lượt cùng số box và cùng lớp, seat, age ở mọi cặp. 13/14 cặp IoU ≥ 0,85 (wa11 S5 0,77). 6/14 cặp khớp hoàn toàn; còn lại khác `can_review` trẻ (lượt độc lập quên), `occluded` của child_seat và belt trẻ. Cả hai lượt cùng bỏ sót child_seat S5 ở wa13.
- Pose 3 ảnh `wa08`, `wa13`, `wa20` (4 người, 68 điểm): 31/68 điểm khớp trạng thái và trong dung sai (±5 px visible, ±20 px occluded). Lệch lớn ở vai, hông, gối do khó xác định khớp dưới áo rộng và tư thế ngồi.
- Pose chưa đủ scope: em bé ở `wa05` không có skeleton vì không thấy mốc đầu (ID 1–5) và dưới 6 điểm visible (vỏ ghế nôi và bóng tối che); box OMS vẫn giữ.

## QC và quyết định bàn giao

Phiếu QC: [qc/qc_form.csv](../../qc/qc_form.csv) (8 mục đều `yes`, có bằng chứng). Review log: [qc/review_log.csv](../../qc/review_log.csv) (20 dòng).

Đề xuất: **Release** cho bản `exports/after`.
- Checker after 0 ERROR, mọi trẻ bật `can_review`, seat của mọi skeleton khớp box person.
- Các lỗi tìm được khi review (1 thiếu child_seat, 1 sai ghế trẻ, 1 box sai cạnh, 1 box child_seat quá nhỏ, 1 pose lệch) đã sửa và kiểm lại trên cùng ảnh.
- Rủi ro còn lại: `wa05` rất tối, xác định trẻ dựa trên ảnh tăng sáng; belt chưa có gold. Nếu Coach đối chiếu gold thấy trẻ bị bỏ sót hoặc tỷ lệ lỗi box trên 5 % thì chuyển Hold/Rework theo rubric.

## Phân công và lệnh chạy lại

Phân công: [TEAM.md](../../TEAM.md). Mỗi thành viên gán trên CVAT cục bộ trong task riêng chỉ chứa ảnh của mình (Hoà upload `work_noisy.xml` cho wa11–wa20), export CVAT for images 1.1; trưởng nhóm gộp các file thành một `oms.xml` và một `pose.xml` bằng script `work/merge_xml.py` (sắp theo tên ảnh, đánh lại id, bỏ `<meta>`).

```text
python -m oms_lab install-pack --pack "../day22/class-a-student"
python -m oms_lab preflight --config config/lab.yaml

python work/merge_xml.py exports/before/oms.xml  work/parts/before/oms_van.xml work/parts/before/oms_duc.xml work/parts/before/oms_hoa.xml
python work/merge_xml.py exports/before/pose.xml work/parts/before/pose_giang.xml work/parts/before/pose_duc.xml
python work/merge_xml.py exports/after/oms.xml   work/parts/after/oms_van.xml work/parts/after/oms_duc.xml work/parts/after/oms_hoa.xml
python work/merge_xml.py exports/after/pose.xml  work/parts/after/pose_giang.xml work/parts/after/pose_duc.xml

python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare

python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

Nhóm dùng trợ lý AI (Claude) để giải thích lệnh, viết script gộp XML, đọc kết quả checker, vẽ box lên ảnh để đối chiếu và soạn nháp các tệp QC, báo cáo. Nhãn do các thành viên tự gán trên CVAT; quyết định review do trưởng nhóm kiểm lại trên ảnh.
