# Bài nộp Day 21 · DMS (Nhóm g01)

## Phiên bản công cụ & guideline
* `CVAT 2.75.0, dms_lab 1.1.0, guideline dms-lab-v1.1`

## Lệnh chạy lại kết quả

```powershell
# 1. Chuẩn bị và kiểm tra môi trường
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# 2. Tạo task trên CVAT
python -m dms_lab create-tasks --clips c1 --apply
python -m dms_lab create-tasks --clips c2 --apply
python -m dms_lab create-tasks --clips c3 --apply
python -m dms_lab create-tasks --clips c1 --replica 2 --apply

# 3. Export nhãn (annotations-only)
python -m dms_lab export --out exports/before
python -m dms_lab export --replica 2 --out exports/overlap

# 4. Chuẩn hóa & kiểm tra lượt before / after
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after

# 5. Chuẩn hóa overlap & đo đồng thuận c1
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# 6. Ra quyết định QC & sinh phiếu QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

## Bảng đóng góp thành viên

| Thành viên | Đóng góp |
|---|---|
| Nguyễn Hồng Sơn (Mem 1) | Gán nhãn `c1` và `c2` (video state/event + 8 ảnh landmark), review các flag trong `reports/before/issues.csv`, lập `qc/review_log.csv`, phân xử bất đồng `c1`, kiểm tra phiếu `qc/qc_form.csv` và viết `submission/report.md`. |
| Phạm Hoàng Minh (Mem 2) | Gán nhãn `c3` (video state/event + 4 ảnh landmark), gán độc lập overlap `c1-r2` (video + 3 ảnh tổng hợp), gom 14 file ZIP, chạy pipeline `normalize`/`check`/`compare`/`qc` và tổng hợp bài nộp. |
