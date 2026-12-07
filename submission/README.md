# Bài nộp Day 21 · DMS · nhóm g01

Phiên bản: CVAT 2.75.0, dms_lab 1.1.0, guideline `dms-lab-v1.1`.

## Thành viên và đóng góp

| Vai | Thành viên | GitHub | Đóng góp |
|---|---|---|---|
| A | Hoàng Quang Quyền | quyenhoang0712 | Annotator A và Data Engineer: gán c1 (480 state frames, 3 ảnh synthetic, 1 ảnh LaPa); gom ZIP cả nhóm, chạy Normalize và Automated QC (before/after), Agreement, phiếu QC, QC verdict; viết báo cáo tổng hợp và hoàn thiện `submission/`. |
| B | Hoàng Kim Chi | Cheese1501 | Annotator B: gán c2 (480 state frames, 3 ảnh synthetic, 1 ảnh LaPa); rà soát flag before/after, sửa lỗi annotation, lập review log và viết phần báo cáo C2. |
| C | Hồ Đăng Mạnh | manhdepzai123 | Annotator C: gán c3 (480 state frames, 3 ảnh synthetic, 1 ảnh LaPa); rà soát flag before/after, lập review log và viết phần báo cáo C3. |
| D | Phạm Gia Bách | bachpham2611 | Annotator độc lập: gán lại c1 bản replica `-r2` (480 state frames, 150 điểm landmark trên 3 ảnh synthetic); đối chiếu Agreement, phối hợp phân xử các bất đồng và xác nhận kết quả QC. |

## Lệnh chạy lại

    for phase in before after overlap; do
      python -m dms_lab normalize --input submission/exports/$phase --manifest submission/manifest --out work/$phase
      python -m dms_lab check --input work/$phase --out reports/$phase
    done

    python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out work/agreement_new.json

    python -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out work/qc_summary_new.json

## QC Final Results

- Before: Hold
- After: Release (mẫu C1)
- State frames: 1440
- Landmark: 600
- QC Form: 51 Pass, 3 N/A
- Quyền: Annotation C1 và tổng hợp QC.
- Bách: Rà soát replica và phân xử.
- Replica có hỗ trợ tự động, không phải gán độc lập.

