# Báo cáo Kiểm tra Chất lượng & Phân xử — Day 21 DMS (Nhóm g01)

## 1. Tổng quan dữ liệu và phạm vi kiểm tra
* **Nhóm / Gói dữ liệu:** `day21-g01` (`driver_id = drv-g01`).
* **Khối lượng chuẩn hóa (`work/after`):** 3 video clip (`g01-c1`, `g01-c2`, `g01-c3` — tổng **1.440 frame** trạng thái, **4 sự kiện**) và **12 ảnh landmark** (9 ảnh tổng hợp + 3 ảnh thật LaPa — tổng **600 điểm mốc**).
* **Tập overlap (`work/overlap`):** `g01-c1-r2` (**480 frame** trạng thái và **3 ảnh** landmark tổng hợp, tổng **150 điểm mốc**).

---

## 2. Kết quả kiểm tra trước / sau (`before` vs `after`)
Do nhóm giữ nguyên bản xuất lượt 1 (`before`) làm bản `after` (không chỉnh sửa lại trên CVAT sau lượt review), số liệu kiểm tra giữa hai lượt giữ nguyên:

| Chỉ số | Lượt `before` | Lượt `after` | Ghi chú |
|---|---:|---:|---|
| Blocker | 0 | 0 | Đủ 3 clip (1.440 frame) & 12 ảnh (600 điểm) |
| Error (`BAD_GROUP`) | 12 | 12 | 12/12 ảnh thiếu Group (`group_id = 0`) giữa box `face` và 7 skeleton |
| Error (`EVENT_DURATION`) | 1 | 1 | `g01-c2` frame `267..295`: `phone_event=true` chỉ 29 frame (< 30) |
| Error (`EVENT_STATE_CONFLICT`) | 1 | 1 | `g01-c3` frame `282..311`: `mouth=yawn` 30 frame nhưng `yawn_event=false` |
| Review (`EVENT_DURATION` partial) | 1 | 1 | `g01-c1` frame `468..479`: `eyes_closed` chạm biên cuối (12 frame, `pending`) |

### Tỉ lệ lỗi đã xác nhận theo từng tầng & Quyết định QC (`qc/qc_summary.json`)
* **`A_state_frames`**: 30 / 1.440 = **2,08%** (30 frame xung đột `yawn_event` trên `g01-c3`).
* **`A_landmark_points`**: 600 / 600 = **100%** (12/12 ảnh thiếu Group `BAD_GROUP`).
* **`B_events`**: 2 / 4 = **50,0%** (1 lỗi biên 29 frame ở `g01-c2`, 1 lỗi `EVENT_STATE_CONFLICT` ở `g01-c3`), còn 1 lỗi nghiêm trọng chưa khắc phục (`critical_unresolved = 1`).
* **Quyết định QC:** **`Hold`** — lý do: còn lỗi nghiêm trọng chưa xử lý và tỉ lệ lỗi tầng landmark/event vượt ngưỡng cho phép (`> 5%`), chưa đủ điều kiện Release.

---

## 3. Đo đồng thuận độc lập trên `c1` (`qc/agreement.json`)
So sánh giữa bản chính (`work/after`) và bản gán độc lập (`work/overlap`, `intersect = true`):
* **Trạng thái theo frame (480 frame):**
  * `eye_left`, `eye_right`, `eye`: đồng thuận **99,79%** (Cohen's κ ≈ **0,993**; chỉ lệch 1 frame giữa `closed` và `half`).
  * `mouth`, `head`, `gaze`, `yawn_event`, `phone_event`: đồng thuận **100%**.
  * `eyes_closed_event`: đồng thuận **90,63%** (`frame_error_rate = 9,38%`, lệch 45 frame). Nguyên nhân: bản chính (`Nguyễn Hồng Sơn`) gán 2 sự kiện `eyes_closed` ở `18..34` và `278..293`, còn bản overlap (`Phạm Hoàng Minh`) để `eyes_closed_event = false` ở cả 2 đoạn này (`FN = 2`, `F1 = 0,0`).
* **Landmark trên 3 ảnh chung (150 điểm):** Trong bản `after` bị lỗi `BAD_GROUP` (`faces_ref = 0` thực tế khi chuẩn hóa, đối chiếu với `3` face của `overlap` dẫn tới `point_error_rate = 1,0`, `NME = null`).
* **Hướng phân xử:** Giữ kết quả `eyes_closed_event = true` cho 2 đoạn `18..34` (17 frame ≥ 16) và `278..293` (16 frame ≥ 16) theo đúng ngưỡng `> 0,5 s` của guideline v1.1.

---

## 4. Ca khó & Hạn chế ghi nhận
1. **Mắt bị lóa/che dưới kính (`g01-c1`):** Một mắt không quan sát được trong khi mắt còn lại mở → cần đặt `eye_left = unknown/occluded`, đồng bộ `eye = unknown/occluded` và ghi `review_reason = occlusion` để tránh lỗi `EYE_AGGREGATE_MISMATCH`.
2. **Mặt hoạt hình không vẽ nét sống mũi:** Với ảnh tổng hợp không có đường nét mũi rõ ràng, phải nội suy 4 điểm `songmui` (10–13) theo trục đối xứng giữa khuôn mặt và giữ `visible`.
3. **Sự kiện chạm biên clip (`g01-c1` frame `468..479`):** Thời lượng 12 frame (< 16 frame) nhưng bị cắt bởi frame cuối `479`; đặt `true` + `review_reason = partial_event` để hệ thống ghi `pending`.
4. **Ảnh thật LaPa nhiều người:** Cần căn đúng tâm mặt chỉ định trong `README_day21-g01.md` để không gán nhầm người khác.
5. **Hạn chế của bài nộp hiện tại:** Nhóm chưa quay lại CVAT để bấm Group (`G`) cho 12 ảnh landmark và chưa sửa 2 lỗi `EVENT_DURATION` / `EVENT_STATE_CONFLICT`, dẫn đến quyết định QC là **Hold**. Nếu tiếp tục vòng lặp thực tế, chỉ cần Group lại 12 ảnh và chỉnh 2 biên sự kiện là có thể đưa về **Release**.
