# Báo cáo Day 21 — Gán nhãn DMS & Kiểm tra chất lượng (Nhóm ĐTH · `g03`)

## 1. Phạm vi dữ liệu & Quy trình thực hiện
- **Gói dữ liệu:** `day21-g03` (`driver_id = drv-g03`), gồm 3 video clip 16 s ở 30 fps (`g03-c1`, `g03-c2`, `g03-c3`, mỗi clip 480 frame) và 12 ảnh landmark (9 ảnh tổng hợp ca khó + 3 ảnh mặt người thật từ dataset LaPa: `g03-c1r`, `g03-c2r`, `g03-c3r`).
- **Quy trình 3 người:** `huudang-de` phụ trách `c1`, `Tuan-Bach` phụ trách `c2` và bản gán độc lập `c1-r2`, `hungvu208` phụ trách `c3`, gom dữ liệu, chạy kiểm tra tự động và review/phân xử trung lập.
- **Công cụ:** `CVAT 2.82.0`, `dms_lab 1.1.0`, schema `dms-lab-v1.1`.

## 2. Xử lý các ca khó (Hard Cases)
- **`g03-c1` (`huudang-de`):**
  - *Sự kiện chạm biên (`466..479`, 14 frame `eyes_closed`):* Bị cắt ở frame cuối clip 479 nên ngắn hơn ngưỡng 16 frame; đặt `eyes_closed_event=true` kèm `review_reason=partial_event` và `can_review=true` để công cụ ghi `pending` (không tính là positive).
  - *Mắt bất đối xứng (`18`, `20..22`):* Một mắt nhắm/một mắt mở → gán `eye=unknown`, `review_reason=asymmetric`, `can_review=true`.
  - *Đoạn chớp mắt / mở miệng ngắn (`75..80`, `126..154`):* Sau khi rà soát lại biên từng frame trên CVAT, các đoạn không đủ ngưỡng (`< 16` frame cho `eyes_closed` hoặc `< 30` frame cho `yawn`) được đặt event về `false`.
  - *Ảnh thật LaPa (`g03-c1r_lapa_8604096936_0.jpg`):* Gán 1 box `face` theo tâm mặt `(740, 800)` trong `data/README_day21-g03.md`; các điểm bị che khuất hoàn toàn ở `longmaytrai` và `moitrong` được giữ nguyên ID ở trạng thái `outside` kèm `visibility_reason`.
- **`g03-c2` (`Tuan-Bach`):**
  - *Đoạn mặt bị che/khuất hoàn toàn (`53..63`, 11 frame, `simulated_gray`):* Đặt các trường trạng thái về `unknown` kèm `review_reason=occlusion` và `can_review=true` để không nội suy sai qua đoạn mất mặt.
  - *Biên sự kiện nhìn điện thoại (`99..154`, 56 frame):* Lượt `before` ngắt `phone_event=false` sớm ở frame `128` (gây lỗi `EVENT_DURATION` 29 frame và `EVENT_STATE_CONFLICT` trên `128..154`); ở lượt `after` đã kéo `phone_event=true` đủ đến `154` và đặt `false` tại `155` (`end+1`).
  - *Chớp mắt ngắn (`352..356`, 5 frame):* Giữ `gaze=unknown` + `review_reason=occlusion` trong đoạn nhắm mắt và trả `gaze=road` ngay từ `357..479` (lượt `before` bị giữ `gaze=unknown` kéo dài đến hết clip).
  - *Ảnh thật LaPa (`g03-c2r_lapa_11895262983_1.jpg`) và gộp nhóm:* Gán 1 box `face` theo tâm `(370, 442)` (`face_uid=g03-c2r-drv`), gộp `face` + 7 skeleton vào cùng `group_id=1` trên cả 4 ảnh (xóa 4 lỗi `BAD_GROUP`); hai cụm `longmaytrai`/`longmayphai` bị che được ước lượng `occluded` kèm `visibility_reason` (còn 2 cờ `review` `VISIBILITY_MIN`). Tổng thể `c2` giảm từ **`6 error, 10 review` → `0 error, 2 review`**.
  - *Bản độc lập `g03-c1-r2` (`Tuan-Bach`, `exports/overlap/`):* Gán độc lập 480 frame + 3 ảnh tổng hợp; xử lý nhắm mắt hợp lệ `18..33` (16 frame → `true`), nhắm mắt đúng 15 frame `71..85` (`= 0,50 s`, `f86` đã mở nửa mắt → `false`), mắt bất đối xứng `188..274` (`eye=unknown`, `review_reason=asymmetric`) và sự kiện chạm biên cuối `466..479` (14 frame → `true`, `review_reason=partial_event`), đạt **`0 error, 1 review` (`pending`)**.
- **`g03-c3` (`hungvu208`):**
  - *[TODO: Điền ca khó của `c3` — ví dụ clip `occlusion`, ảnh LaPa há miệng/biểu cảm mạnh, cách đặt `occluded` và `review_reason`.]*

## 3. Số liệu kiểm tra Trước / Sau (Before vs. After)

| Hạng mục / Tầng | Before (`reports/before`) | After (`reports/after`) | Ghi chú |
|---|---:|---:|---|
| Blocker | *[TODO]* | 0 | |
| Error | *[TODO]* | 0 | Riêng `c1` giảm từ `8 error` → `0 error` (hết `BAD_GROUP`, `EVENT_DURATION`, `EVENT_STATE_CONFLICT`) |
| Review | *[TODO]* | *[TODO]* | |
| Tầng `A_state_frames` (sample_n / confirmed_errors) | *[TODO]* | *[TODO]* | |
| Tầng `A_landmark_points` (sample_n / confirmed_errors) | *[TODO]* | *[TODO]* | |
| Tầng `B_events` (sample_n / confirmed_errors) | *[TODO]* | *[TODO]* | |

## 4. Đồng thuận (`c1` vs `c1-r2`) & Phân xử
- **Kết quả `dms_lab compare --intersect` (`qc/agreement.json`):** *[TODO: Điền các chỉ số đồng thuận state / event / landmark NME giữa `huudang-de` và `Tuan-Bach`.]*
- **Cách phân xử (`hungvu208`):** *[TODO: Tóm tắt các bất đồng chính trên `c1` và lý do chọn phương án cuối cùng theo guideline v1.1.]*
- **Quyết định QC cuối cùng (`qc/qc_summary.json`):** *[TODO: Release / Hold / Rework + lý do theo tỉ lệ lỗi từng tầng.]*

## 5. Hạn chế & Bài học rút ra
1. **Rủi ro lệch ngưỡng 1–2 frame:** Ở 30 fps, chỉ lệch 1 frame (ví dụ 15 vs 16 frame `eyes_closed`, hoặc 29 vs 30 frame `yawn`) sẽ đổi trạng thái hợp lệ của cả sự kiện; cần kiểm tra biên bằng phím nhảy keyframe (`E`/`R`) và chạy `dms_lab check` sau mỗi lần sửa.
2. **Nhóm landmark (`BAD_GROUP`):** Trên CVAT rất dễ quên gộp box `face` vào chung group với 7 skeleton; cần kiểm tra `faces=4` trong output của `normalize` trước khi chốt.
3. **Giới hạn pre-label tự động (MediaPipe):** Model cục bộ giúp tạo box `face_state` nhanh trên 480/480 frame nhưng không tự phân biệt được `gaze` (gương/đồng hồ/điện thoại) và dễ lệch 1–2 frame ở biên chớp mắt/ngáp, bắt buộc phải có bước con người review lại.
4. **Giới hạn ảnh tổng hợp vs thực tế:** Dữ liệu tổng hợp có viền mi/môi rõ hơn ảnh thật (LaPa) hoặc ảnh hồng ngoại ban đêm, không đại diện trực tiếp cho độ chính xác mô hình ngoài thực tế.
