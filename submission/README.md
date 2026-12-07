# Day 21 Submission — Nhóm ĐTH (`g03`)

- **Repository:** https://github.com/huudang-de/K5-L2B-Track2-DAY21-DTH-DMS
- **Phiên bản công cụ & schema:** `CVAT 2.82.0`, `dms_lab 1.1.0`, `guideline dms-lab-v1.1`
- **Mã nhóm / Driver ID:** `day21-g03` / `drv-g03`

## Lệnh chạy lại kết quả

```powershell
# 1. Chuẩn bị & kiểm tra môi trường
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# 2. Chuẩn hóa & kiểm tra lượt BEFORE (6 ZIP gộp từ cả nhóm)
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# 3. Chuẩn hóa & kiểm tra lượt AFTER (6 ZIP sau khi sửa lỗi)
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 4. Đo đồng thuận phần overlap c1 vs c1-r2
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# 5. Quyết định QC theo tầng & sinh phiếu QC 3
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

## Bảng đóng góp thành viên

| Thành viên | Vai trò | Đóng góp |
|---|---|---|
| `huudang-de` | Nhóm trưởng, Annotator A (`c1`), Report & Submission | Thiết lập repo nhóm, cấu hình môi trường; gán nhãn `g03-c1` (state + 4 ảnh landmark gồm LaPa) với hỗ trợ pre-label MediaPipe cục bộ cho box `face_state`; sửa toàn bộ lỗi `BAD_GROUP`, `EVENT_DURATION`, `EVENT_STATE_CONFLICT` về `0 error`; viết `report.md`, `README.md` và gom bài nộp `submission/`. |
| `Tuan-Bach` | Annotator B (`c2`), Annotator độc lập (`c1-r2`) | Gán nhãn `g03-c2` (state + 4 ảnh landmark gồm LaPa), sửa lỗi `c2` sau QC; gán độc lập bản `g03-c1 --replica 2` (video + 3 ảnh tổng hợp) vào `exports/overlap/` để đo đồng thuận. |
| `hungvu208` | Annotator C (`c3`), Data Engineer / QC, Reviewer trung lập | Gán nhãn `g03-c3` (state + 4 ảnh landmark gồm LaPa), sửa lỗi `c3` sau QC; gom & làm sạch XML của 6 ZIP `before`/`after` và 2 ZIP `overlap`; chạy `normalize`, `check`, `compare --intersect`, `qc`; điền `qc/review_log.csv`, phân xử bất đồng `c1` vs `c1-r2` và hoàn thiện `qc/qc_form.csv`. |
