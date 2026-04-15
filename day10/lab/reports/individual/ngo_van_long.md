# Báo Cáo Cá Nhân — Lab Day 10: Data Pipeline & Observability

**Họ và tên:** Ngo Van Long  
**Vai trò:** Ingestion Owner + Cleaning & Quality Owner  
**Ngày nộp:** 2026-04-15  

---

## 1. Tôi phụ trách phần nào?

Tôi chịu trách nhiệm chính cho ba module cốt lõi của pipeline:

- **`etl_pipeline.py`** — entrypoint toàn bộ luồng `ingest → clean → validate → embed`; thiết kế cấu trúc `cmd_run()`, log `run_id/raw_records/cleaned_records/quarantine_records`, ghi manifest JSON, tích hợp freshness check 2 boundary (ingest + publish).
- **`transform/cleaning_rules.py`** — 9 cleaning rules (6 baseline + 3 mới: Rule A `quarantine_missing_exported_at`, Rule B `strip_bom_and_control_chars`, Rule C `quarantine_chunk_too_short`); tích hợp đọc `hr_leave_min_effective_date` từ `contracts/data_contract.yaml` thay vì hardcode.
- **`quality/expectations.py`** — 8 expectations (6 baseline + E7 `no_missing_exported_at` halt, E8 `chunk_text_min_length_20` warn); thiết kế phân tầng severity halt/warn.

Phối hợp với **Embed Owner** để đảm bảo `chunk_id` ổn định qua rerun và **Monitoring / Docs Owner** để cung cấp manifest đủ field cho freshness check.

---

## 2. Một quyết định kỹ thuật

**Quyết định: chọn `halt` (thay vì `warn`) cho E7 — `no_missing_exported_at`.**

Ban đầu tôi cân nhắc để E7 là `warn` vì `exported_at` rỗng không trực tiếp làm sai nội dung chunk. Tuy nhiên, `exported_at` là trường duy nhất pipeline dùng để tính **freshness ingest boundary** — nếu chunk lọt vào cleaned mà thiếu `exported_at`, manifest sẽ ghi `latest_exported_at=""` → `freshness_check` trả về `WARN: no_timestamp_in_manifest` → mất khả năng giám sát SLA data nguồn hoàn toàn.

Quyết định cuối: `halt`, vì mất traceability freshness = mất observability = rủi ro im lặng nguy hiểm hơn mất một chunk. Rule A quarantine row thiếu `exported_at` trước khi vào expectation suite, nên với pipeline chuẩn E7 luôn PASS. Kịch bản `--skip-validate` + tắt Rule A mới làm E7 FAIL — đúng intent "bằng chứng inject Sprint 3".

Kết quả đo được (`run_sprint2.log`):
```
expectation[no_missing_exported_at] OK (halt) :: missing_exported_at_count=0
```

---

## 3. Một sự cố / anomaly đã xử lý

**Anomaly: BOM và ký tự điều khiển trong `chunk_text` (row 12, 13 của CSV mẫu).**

Khi tôi kiểm tra output `cleaned_sprint1.csv` tôi nhận thấy row 12 có `chunk_text` bắt đầu bằng ký tự `\ufeff` (BOM — Byte Order Mark) dài thêm 1 byte vô hình, và row 13 chỉ gồm BOM không có nội dung thực. Hai row này vẫn lọt qua baseline rules vì `len(text) > 0` và `doc_id` hợp lệ.

**Vấn đề:** BOM trong embedding gây noise (vector lệch nghĩa); chunk BOM-only sau embedding tạo vector vô nghĩa chiếm slot trong top-k retrieval.

**Fix:** Thêm Rule B `strip_bom_and_control_chars` (regex `[\x00-\x08\x0b\x0c\x0e-\x1f\x7f\ufeff]`): nếu text sau strip rỗng → quarantine `empty_after_bom_strip`; nếu còn nội dung → clean text. Thêm E8 `chunk_text_min_length_20` (warn) để phát hiện nếu rule bị tắt.

Kết quả (`quarantine_sprint2.csv`): row 13 → `reason=empty_after_bom_strip`; `cleaned_sprint2.csv`: row 12 có BOM stripped, text sạch.

---

## 4. Bằng chứng trước / sau

Trích từ `artifacts/eval/before_after_eval.csv` (`run_id`: `inject-bad` → `sprint3-clean`, `top_k=5`):

| scenario | question_id | hits_forbidden | Diễn giải |
|----------|-------------|----------------|-----------|
| `inject-bad` | `q_refund_window` | **yes** | Chunk "14 ngày làm việc" lọt top-5 khi `--no-refund-fix` |
| `sprint3-clean` | `q_refund_window` | **no** | Rule fix_refund + E3 halt đảm bảo không còn chunk stale |
| `inject-bad` | `q_leave_version` | **yes** | HR bản 2025 bypassed quarantine, `--skip-hr-stale` |
| `sprint3-clean` | `q_leave_version` | **no** | `quarantine_sprint3-clean.csv`: `reason=stale_hr_policy_effective_date` |

Log `run_sprint3-clean.log` xác nhận: `embed_prune_removed=5` — 5 stale vectors từ inject-bad đã bị xóa.

---

## 5. Cải tiến tiếp theo

Nếu có thêm 2 giờ, tôi sẽ tích hợp đầy đủ **rule versioning từ `data_contract.yaml`**: không chỉ đọc `hr_leave_min_effective_date` mà còn đọc `refund_window_days` và `refund_stale_marker` từ YAML để rule fix refund cũng không hardcode. Khi policy thay đổi (ví dụ v5 đổi sang 10 ngày), chỉ cần sửa YAML + rerun pipeline mà không cần sửa code Python — đây là bước quan trọng để pipeline có thể tự phục vụ team data mà không cần developer.
