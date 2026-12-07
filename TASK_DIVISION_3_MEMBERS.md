# Kế hoạch chia việc chi tiết cho nhóm 3 người — Day 21 DMS Lab

Repo nhóm: https://github.com/huudang-de/K5-L2B-Track2-DAY21-DTH-DMS  
Tài liệu gốc: [STUDENT_LAB.md](STUDENT_LAB.md) · [CHECKPOINTS.md](CHECKPOINTS.md) · [SUBMISSION.md](SUBMISSION.md) · [RULES.md](RULES.md)

---

## 1. Nguyên tắc phân công (3 người)

Vì lab chuẩn thiết kế cho 4–6 người (3 annotator chính + 1 annotator độc lập `c1-r2` + Reviewer + Data Engineer/QC + Report), khi làm nhóm **3 người** cần đảm bảo:
1. **Không tự chấm chéo bản của mình:** Người gán `c1` (**Thành viên 1 — `huudang-de`**) **không** được làm người gán độc lập `c1-r2` (**Thành viên 2 — `Tuan-Bach`**) và **không** làm người phân xử bất đồng `c1` (**Thành viên 3 — `hungvu208`**).
2. **Mỗi máy tự chạy CVAT cục bộ:** Mỗi thành viên tự tạo task cho phần của mình, chỉ gửi file **ZIP annotations-only** (không kèm ảnh/video) qua kênh riêng của nhóm.
3. **Không commit dữ liệu cấm:** Không commit ảnh, video, gói đề (`data/`), `.env`, token, hay thông tin cá nhân lên repo public.

---

## 2. Bảng phân vai tổng quan

| Thành viên | Phần gán nhãn trên CVAT | Vai trò quy trình / QC / Nộp bài | Ước tính |
|---|---|---|---|
| **Thành viên 1 — `huudang-de`** *(Nhóm trưởng / Annotator A + Report & Submit)* | Clip **`c1`** (`state` + `landmark`: 1 video + 3 ảnh tổng hợp + 1 ảnh thật LaPa) | Quản lý repo & mời thành viên; sửa lỗi `c1` sau QC; viết `submission/report.md`, `submission/README.md`; gom `submission/`, commit, push & gắn tag `day21-submission`. | ~2,5–3 giờ |
| **Thành viên 2 — `Tuan-Bach`** *(Annotator B + Annotator độc lập)* | Clip **`c2`** (`state` + `landmark`: 1 video + 3 ảnh tổng hợp + 1 ảnh thật LaPa) **+** Clip **`c1 --replica 2`** (1 video + 3 ảnh tổng hợp, **không xem** bản của `huudang-de`) | Sửa lỗi `c2` sau QC; xuất 2 ZIP `-r2` vào `exports/overlap/` để đo đồng thuận. | ~2,5–3 giờ |
| **Thành viên 3 — `hungvu208`** *(Annotator C + Data Engineer/QC + Reviewer trung lập)* | Clip **`c3`** (`state` + `landmark`: 1 video + 3 ảnh tổng hợp + 1 ảnh thật LaPa) | Sửa lỗi `c3` sau QC; gom 6 ZIP `before`, 6 ZIP `after`, 2 ZIP `overlap`; chạy `normalize`, `check`, `compare --intersect`, `qc`; điền `qc/review_log.csv`, phân xử `c1` vs `c1-r2`, điền `qc/qc_form.csv` & `qc_summary.json`. | ~2,5–3 giờ |

> **Lưu ý tên repo khi nộp:** Theo [SUBMISSION.md](SUBMISSION.md#tên-repo), kiểm tra lại tên fork public theo mẫu `K5-<LevelHoacLop>-Track2-DAY21-<TenNhom>-DMS` nếu giảng viên yêu cầu chuẩn hóa tên repo.

---

## 3. Việc chung cả 3 thành viên phải làm trước (0:00 – 0:15)

Mỗi người làm trên máy của mình:

1. **Clone repo & cấu hình Git (email noreply):**
   ```sh
   git clone https://github.com/huudang-de/K5-L2B-Track2-DAY21-DTH-DMS.git
   cd K5-L2B-Track2-DAY21-DTH-DMS
   git config user.name "TEN_HIEN_THI"
   git config user.email "EMAIL_NOREPLY_GITHUB"
   ```
2. **Cài môi trường & giải nén gói đề `day21-gXX-package.zip`** *(thay `gXX` bằng mã nhóm của bạn, ví dụ `g01`)*:
   - Windows PowerShell:
     ```powershell
     py -3.11 -m venv .venv
     $env:Path = "$((Resolve-Path '.venv\Scripts').Path);$env:Path"
     python -m pip install -r requirements.txt
     if (-not (Test-Path -LiteralPath '.env')) { Copy-Item -LiteralPath '.env.example' -Destination '.env' }
     Expand-Archive -LiteralPath 'day21-gXX-package.zip' -DestinationPath '.'
     ```
   - Điền `CVAT_HOST=http://localhost:8080` và `CVAT_TOKEN` (hoặc `CVAT_USER`/`CVAT_PASSWORD`) vào `.env`.
3. **Chạy `prepare` và `preflight` (đạt `0 FAIL` và `[PASS] CVAT auth`):**
   ```sh
   python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
   python -m dms_lab preflight --config config/lab.yaml --cvat on
   ```
4. **Làm nhanh bài tập E1–E4** ([STUDENT_LAB.md §5.1](STUDENT_LAB.md#51-tự-khám-phá-trên-cvat-sau-buổi-demo)) để chắc chắn không sai thứ tự ID 50 điểm, không quên gộp 1 group, không đặt `(0,0)` cho điểm `outside`, và đặt event `true`/`false` đúng `end+1`.

---

## 4. Chi tiết công việc từng thành viên theo mốc thời gian

### Thành viên 1 (`huudang-de`) — Annotator A (`c1`) + Report + Nộp bài

| Mốc | Việc cần làm | Lệnh / Đầu ra |
|---|---|---|
| **0:15 – 1:15** | Tạo task `c1` trên CVAT và gán nhãn `c1` (1 video `face_state` + 3 ảnh tổng hợp + 1 ảnh LaPa theo tâm mặt trong `data/README_day21-gXX.md`). | `python -m dms_lab create-tasks --clips c1`<br>`python -m dms_lab create-tasks --clips c1 --apply` |
| **1:15 – 1:25** | Export `before` (annotations-only), tự chạy `normalize` + `check` để kiểm tra sơ bộ, sau đó gửi **2 ZIP** trong `exports/before/` cho **`hungvu208`**. | `python -m dms_lab export --out exports/before`<br>`python -m dms_lab normalize --input exports/before --out work/before`<br>`python -m dms_lab check --input work/before --out reports/before` |
| **1:25 – 1:55** | Trong lúc chờ `hungvu208` gom & review `before`, chuẩn bị khung `submission/report.md` và `submission/README.md` (phiên bản CVAT/toolkit, lệnh chạy lại, bảng đóng góp 3 thành viên: `huudang-de`, `Tuan-Bach`, `hungvu208`). | `submission/report.md`<br>`submission/README.md` |
| **1:55 – 2:15** | Nhận danh sách flag của `c1` từ `hungvu208`, mở đúng frame/ảnh trên CVAT của mình để sửa lỗi thật, Save, rồi export lại vào `exports/after/` và gửi **2 ZIP** mới cho **`hungvu208`**. | `python -m dms_lab export --out exports/after` |
| **2:15 – 2:35** | Hỗ trợ `hungvu208` giải thích ca khó trên `c1` (nếu có bất đồng với bản `c1-r2` của `Tuan-Bach`) và cập nhật phần phân tích ca khó, số liệu trước/sau vào `submission/report.md`. | `submission/report.md` (hoàn thiện) |
| **2:35 – 3:00** | Nhận toàn bộ kết quả QC từ `hungvu208`, gom vào `submission/` theo đúng cấu trúc [SUBMISSION.md#gom-bài](SUBMISSION.md#gom-bài) (`work/after/*` → `submission/normalized/`, `reports/before|after` → `submission/qc/before|after`), kiểm tra `git diff --cached --name-only` (tuyệt đối không có ảnh/video/`.env`), commit, push và gắn tag `day21-submission`. Nộp link trên LMS trước **23:59**. | PowerShell gom bài:<br>`New-Item -ItemType Directory -Force -Path 'submission/manifest','submission/exports','submission/normalized','submission/qc' \| Out-Null`<br>`Copy-Item -LiteralPath 'data/manifests/clips.csv','data/manifests/frame_map.csv' -Destination 'submission/manifest'`<br>`Copy-Item -LiteralPath 'exports/before','exports/after','exports/overlap' -Destination 'submission/exports' -Recurse -Force`<br>`Copy-Item -Path 'work/after/*' -Destination 'submission/normalized' -Force`<br>`Copy-Item -LiteralPath 'reports/before','reports/after' -Destination 'submission/qc' -Recurse -Force`<br>`Copy-Item -LiteralPath 'qc/review_log.csv','qc/agreement.json','qc/qc_form.csv','qc/qc_summary.json' -Destination 'submission/qc'`<br><br>Commit & tag:<br>`git add -- submission`<br>`git diff --cached --name-only`<br>`git commit -m "Day 21 submission"`<br>`git push`<br>`git tag day21-submission`<br>`git push origin day21-submission` |

---

### Thành viên 2 (`Tuan-Bach`) — Annotator B (`c2`) + Annotator độc lập (`c1-r2`)

| Mốc | Việc cần làm | Lệnh / Đầu ra |
|---|---|---|
| **0:15 – 1:15** | Tạo task `c2` trên CVAT và gán nhãn `c2` (1 video `face_state` + 3 ảnh tổng hợp + 1 ảnh LaPa). | `python -m dms_lab create-tasks --clips c2`<br>`python -m dms_lab create-tasks --clips c2 --apply` |
| **1:15 – 1:25** | Export `before`, tự chạy `normalize` + `check` sơ bộ, gửi **2 ZIP** `c2` trong `exports/before/` cho **`hungvu208`**. | `python -m dms_lab export --out exports/before`<br>`python -m dms_lab normalize --input exports/before --out work/before`<br>`python -m dms_lab check --input work/before --out reports/before` |
| **1:25 – 2:00** | Tạo task độc lập `c1 --replica 2` (`...-c1-r2`: 1 video + 3 ảnh tổng hợp) và gán **độc lập hoàn toàn** (không hỏi/không xem nhãn `c1` của `huudang-de`). | `python -m dms_lab create-tasks --clips c1 --replica 2`<br>`python -m dms_lab create-tasks --clips c1 --replica 2 --apply` |
| **2:00 – 2:15** | Nhận flag của `c2` từ `hungvu208`, sửa trên CVAT, Save, export vào `exports/after/` và gửi **2 ZIP** `c2` mới cho **`hungvu208`**. | `python -m dms_lab export --out exports/after` |
| **2:15 – 2:25** | Hoàn tất & Save `c1-r2`, export `--replica 2` vào `exports/overlap/` và gửi **2 ZIP** `...-c1-r2` cho **`hungvu208`**. | `python -m dms_lab export --replica 2 --out exports/overlap` |
| **2:25 – 3:00** | Cung cấp ghi chú các ca khó gặp ở `c2` và `c1-r2` cho `huudang-de` đưa vào `submission/report.md`; kiểm tra chéo nhánh `submission/` trước khi `huudang-de` gắn tag. | Ghi chú ca khó cho `report.md` |

---

### Thành viên 3 (`hungvu208`) — Annotator C (`c3`) + Data Engineer/QC + Reviewer trung lập

| Mốc | Việc cần làm | Lệnh / Đầu ra |
|---|---|---|
| **0:15 – 1:15** | Tạo task `c3` trên CVAT và gán nhãn `c3` (1 video `face_state` + 3 ảnh tổng hợp + 1 ảnh LaPa). | `python -m dms_lab create-tasks --clips c3`<br>`python -m dms_lab create-tasks --clips c3 --apply` |
| **1:15 – 1:35** | Export `c3` vào `exports/before/`, gom đủ **6 ZIP** (`c1`, `c2`, `c3` — mỗi clip 2 ZIP) từ `huudang-de` & `Tuan-Bach` vào `exports/before/`. Làm sạch email/tên thật trong `<owner>`/`<assignee>` của XML (nếu có), rồi chạy `normalize` & `check` gộp toàn nhóm. | `python -m dms_lab export --out exports/before`<br>`python -m dms_lab normalize --input exports/before --out work/before`<br>`python -m dms_lab check --input work/before --out reports/before` |
| **1:35 – 1:55** | Mở `reports/before/report.html`, tạo `qc/review_log.csv` từ `reports/before/issues.csv`. Review **ít nhất 3 flag khác nhau**, điền đủ `status`, `decision`, `evidence_ref` (ưu tiên flag của `c1`/`c2`; nếu có flag ở `c3`, nhờ `huudang-de` hoặc `Tuan-Bach` kiểm tra chéo để tránh tự review). Gửi danh sách flag cần sửa theo `clip_id` cho `huudang-de` (`c1`) và `Tuan-Bach` (`c2`), đồng thời tự sửa `c3` trên CVAT. | PowerShell:<br>`New-Item -ItemType Directory -Force -Path 'qc' \| Out-Null`<br>`Copy-Item -LiteralPath 'reports/before/issues.csv' -Destination 'qc/review_log.csv'` |
| **1:55 – 2:15** | Export `c3` sau sửa vào `exports/after/`, gom đủ **6 ZIP** mới vào `exports/after/`, **làm sạch email/tên thật trong `<owner>`/`<assignee>` của XML (nếu có)**, rồi chạy lại `normalize` & `check`. | `python -m dms_lab export --out exports/after`<br>`python -m dms_lab normalize --input exports/after --out work/after`<br>`python -m dms_lab check --input work/after --out reports/after` |
| **2:15 – 2:35** | Nhận **2 ZIP** `...-c1-r2` từ `Tuan-Bach` vào `exports/overlap/`, **làm sạch email/tên thật trong XML (nếu có)**, chạy `normalize` và `compare --intersect`. Phân xử bất đồng giữa `c1` (`huudang-de`) và `c1-r2` (`Tuan-Bach`). | `python -m dms_lab normalize --input exports/overlap --out work/overlap`<br>`python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json` |
| **2:35 – 2:50** | Lập `qc/qc_input_before.yaml` và `qc/qc_input_after.yaml` theo mẫu [STUDENT_LAB.md §5](STUDENT_LAB.md#5-quy-trình-bắt-buộc) (mẫu số tách riêng từng tầng: `A_state_frames`, `A_landmark_points`, `B_events`, kèm `permission_ok`, `reference_ok`, `review_complete`), chạy `dms_lab qc` ra `qc/qc_summary.json` và điền phiếu `qc/qc_form.csv` *(lưu ý ảnh thật `cNr` chỉ có các mục `A6–A8`)*. Gửi `exports/`, `work/after/`, `reports/`, `qc/` cho `huudang-de` để gom vào `submission/`. | `python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json`<br>`python -m dms_lab qc --form-template qc/qc_form.csv` |

---

## 5. Checklist kiểm tra trước khi gắn tag `day21-submission`

- [ ] `submission/manifest/` có `clips.csv` và `frame_map.csv`.
- [ ] `submission/exports/before/` và `submission/exports/after/` mỗi thư mục có đủ **6 ZIP** annotations-only (3 state + 3 landmark), đã kiểm không chứa ảnh và không lộ email/tên thật trong XML.
- [ ] `submission/exports/overlap/` có đủ **2 ZIP** `...-c1-r2`.
- [ ] `submission/normalized/` chứa toàn bộ output của `normalize` chạy từ `exports/after/`.
- [ ] `submission/qc/before/` và `submission/qc/after/` có `issues.csv`, `summary.json`, `report.html`.
- [ ] `submission/qc/review_log.csv` có ít nhất 3 dòng đã review đủ `status`, `decision`, `evidence_ref`.
- [ ] `submission/qc/agreement.json`, `submission/qc/qc_form.csv`, `submission/qc/qc_summary.json` đầy đủ và nhất quán với số liệu trong `submission/report.md`.
- [ ] `submission/README.md` có đủ lệnh chạy lại, phiên bản công cụ và **bảng đóng góp đủ cả 3 thành viên**.
- [ ] Đã gắn tag `day21-submission` trên fork public `https://github.com/huudang-de/K5-L2B-Track2-DAY21-DTH-DMS` và nộp link qua LMS trước **23:59**.
