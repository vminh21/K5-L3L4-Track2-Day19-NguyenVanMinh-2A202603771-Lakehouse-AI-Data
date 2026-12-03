# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Văn Minh
- MSSV: 2A202603771
- Lớp: K5 · L3/L4 · Track2 · Day19
- Repo bài nộp: https://github.com/vminh21/K5-L3L4-Track2-Day19-NguyenVanMinh-2A202603771-Lakehouse-AI-Data
- Commit được nộp: code và log/manifest nằm ở `7734ff5`; commit ngay sau chỉ thêm báo cáo này (HEAD của `main`). Commit theo từng milestone: M1 `8c17f79`, M2 `12db2bb`, M3 `f5b4a38`, M4 `f9053f5`, M5 `997eb90`, S1 `343b025`.
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.16 trong `.venv` trên macOS 26.7.3 (Darwin 25.6.0, Apple Silicon); numpy 2.0.2, pytest 8.4.2.

## 2. Tóm tắt cách làm

Toàn bộ bài làm nằm trong `lab/src/template.py`. Tôi không sửa engine, raw-data hay test, và `check_frozen.py` báo `FROZEN OK: 17/17` cả trước lẫn sau khi làm. Tôi thêm ba helper nhỏ dùng chung:

- `_load_chunks`: đọc file JSON và gắn `chunk_hash = compute_chunk_hash(text)`.
- `_resolve_base_dir`: dùng `warehouse_dir` nếu có, nếu không thì tạo thư mục bằng `tempfile.mkdtemp`.
- `_text_of`: lấy text theo `chunk_id`.

Các milestone:

- **M1:** `build_run_manifest` trả về hợp đồng tái lập gồm `run_id, table, snapshot_id, model_id, dimension, prompt_version, index_version`. Manifest không chứa đường dẫn tuyệt đối. `run_time_travel_proof` thực hiện tuần tự:
  1. Nạp v1 vào bảng.
  2. Ghi `run_manifest.json` ghim snapshot v1.
  3. Cập nhật v2 bằng `replace_rows_by_key`.
  4. **Đọc lại manifest từ đĩa**, rồi time travel bằng `read_rows(snapshot_id=...)`.
- **M2:** `DirectPathTableReader` trỏ vào một file metadata cố định nên chỉ đọc được, còn lệnh ghi bị chặn bằng `PermissionError`. Ghi qua `catalog.load_table(...).append_rows` đi qua CAS của catalog nên tạo được snapshot mới.
- **M3:** chunk thu hồi được append trong một commit riêng để có file vật lý riêng. Sau đó quan sát ba pha: `logical_delete`, `expire_snapshots(keep_last=1)` và `remove_orphan_files()`.
- **M4:** khóa là `(chunk_hash, model_id, dimension)`. Kết quả bắt đầu từ `list(existing_embeddings)` để giữ lại vector cũ, và chỉ gọi `embed` khi khóa chưa tồn tại.
- **M5:** bảng phân vùng theo `{"depot_buckets": 4, "region_truncate": 2}`, append mỗi bưu cục thành một file, rồi gọi `explain_pruning(region_prefix="HN", depot_id="HN-CG")`.
- **S1:** dùng bảng v2, nâng lên v3 bằng `upgrade_to_v3`, rồi `logical_delete(["CHUNK-SLA-04B"])` để engine sinh sidecar `puffin/dv-*.json`.

Giới hạn mô phỏng: engine dùng JSON/JSONL để mô phỏng metadata, manifest và snapshot của Iceberg. Nó không tạo bảng Iceberg hay file Puffin chuẩn để DuckDB/Spark mở trực tiếp. Catalog là file `catalog.json` cục bộ, có khóa writer và dùng `os.replace`. Embedder là test double sinh vector từ hash token, không phải model Qwen và không mang ngữ nghĩa.

## 3. Kết quả và bằng chứng

Code nằm ở [`../../lab/src/template.py`](../../lab/src/template.py). Log và manifest nằm trong [`../../lab/results`](../../lab/results):

- `pytest-core.txt`: `8 passed, 2 deselected`, exit 0.
- `pytest-edge.txt`: `20 passed`, exit 0.
- `pytest-stretch.txt`: `2 passed, 8 deselected`, exit 0.
- `run_manifest.json`

Tôi chạy thêm toàn bộ `lab/tests` (gồm content scope) và được `35 passed`. Các số liệu dưới đây lấy từ lần chạy thật trên máy, đã đối chiếu với log.

### M1 — Time Travel và Run Manifest

- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` → `2 passed`. Commit `8c17f79`.
- Quan sát: `snap_v1 = 1001`, `snap_v2 = 1002`. Manifest trên đĩa ghim `snapshot_id: 1001` (xem `lab/results/run_manifest.json`).
- Đọc snapshot 1001 theo manifest ra: "…Phi dich vu COD ap dung la **1.5%** gia tri don hang…". Đọc latest ra: "…cap nhat thanh **2.0%**…".
- Sau khi time travel, `current_snapshot_id` vẫn là `1002` (`read_did_not_rollback=True`), và có đủ 8 `chunk_hash` lịch sử.
- Giải thích: time travel chỉ đọc metadata của snapshot cũ, không commit gì vào catalog. Con trỏ hiện tại chỉ đổi khi gọi `rollback_to_snapshot`, là một commit riêng.

### M2 — Direct Path và Catalog

- Lệnh: `-k m2` → `1 passed`. Commit `12db2bb`.
- Quan sát: `direct_read_count=8`, `direct_write_blocked=True`, `catalog_count_after_write=9`, `catalog_snapshot_advanced=True` (snapshot 1001 → 1002).
- Giải thích: đường dẫn trực tiếp không có cơ chế compare-and-swap nên không thể ghi an toàn. Catalog kiểm tra `version` trước khi đổi con trỏ sang file metadata mới, nhờ vậy commit có tính nguyên tử.

### M3 — Delete-But-Still-There

- Lệnh: `-k m3` → `2 passed`. Commit `f5b4a38`.
- Sau `logical_delete`: `present_in_latest=False`, `present_in_prior_snapshot=True`, `physical_file_exists_after_delete=True`.
- Sau `expire_snapshots(keep_last=1)`: đọc snapshot cũ báo `KeyError` (`prior_snapshot_readable_after_expire=False`), nhưng `physical_file_exists_after_expire_before_orphan=True`.
- Sau `remove_orphan_files()`: `physical_file_exists_after_orphan_cleanup=False`, `removed_orphan_files=['data/part-56170b1d2c.jsonl']`. Tên file đổi theo uuid mỗi lần chạy.
- Giải thích: chỉ file thu hồi bị xóa, vì file v1 vẫn được snapshot còn sống tham chiếu. Đây là lý do một yêu cầu xóa vì pháp lý phải chạy đủ cả expire lẫn cleanup.

### M4 — Hash-Keyed Incremental Re-Embed

- Lệnh: `-k m4` → `2 passed`. Commit `f9053f5`.
- Quan sát: `initial_embed_calls=8`, `incremental_embed_calls=2` (chỉ `CHUNK-COD-01A/01B` đổi nội dung), `cutover_dim128_calls=8`, `total_embedding_rows=18`, `has_both_dim64_and_dim128=True`.
- Giải thích: 6 chunk không đổi có cùng hash nên được tái sử dụng. Khi chuyển sang 128d, khóa đổi theo `dimension` nên phải nhúng lại cả 8 chunk, trong khi 10 hàng 64d vẫn được giữ cho giai đoạn cutover.

### M5 — Partition Pruning

- Lệnh: `-k m5` → `1 passed`. Commit `997eb90`.
- Quan sát: `total_files=4`, `files_scanned=1`, `files_pruned=3`, `matched_chunk_ids=['CHUNK-COD-01A', 'CHUNK-COD-01B']`.
- Giá trị bucket MD5 mod 4: HN-CG → 1, HN-DD → 0, SG-Q1 → 0, DN-HC → 3.
- Giải thích từng file:
  - SG-Q1 và DN-HC bị bỏ qua vì tiền tố vùng không phải `HN`.
  - HN-DD có tiền tố `HN` nhưng ở bucket 0, khác bucket 1, nên cũng bị bỏ qua.
  - Chỉ file HN-CG được đọc.
- Nếu hai bưu cục trùng bucket thì file vẫn bị quét, và bước lọc theo dòng sẽ loại bỏ phần thừa.

### Stretch S1: v2→v3 (tùy chọn, +5)

- Lệnh: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` → `2 passed` (`lab/results/pytest-stretch.txt`). Commit `343b025`.
- Quan sát: `format_version_after_upgrade=3`, `v2_snapshot_count=8`, `v3_snapshot_count=7`, `puffin_dv_created=True`, `row_ids_present=True`.
- Giải thích: ở v3, delete không ghi lại data file mà ghi một sidecar JSON liệt kê `deleted_row_ids` của file được tham chiếu. Sidecar này mô phỏng deletion vector, không phải file Puffin nhị phân chuẩn. Lúc đọc, các dòng có `_row_id` nằm trong danh sách sẽ bị lọc bỏ. Snapshot v2 cũ không có sidecar này nên vẫn đọc được 8 dòng.

## 4. Quyết định kỹ thuật

**Giữ lại toàn bộ hàng vector cũ và dùng khóa ba thành phần trong M4.**

- Đầu vào là danh sách chunk cùng các embedding đã có. Đầu ra là danh sách embedding cũ cộng thêm hàng mới.
- Nếu chỉ dùng `chunk_hash` làm khóa, lần cutover 64→128 sẽ coi mọi chunk là đã nhúng (0 lần gọi), dẫn tới index 128d bị thiếu.
- Nếu tạo danh sách mới thay cho danh sách cũ, vector 64d sẽ mất trong lúc index cũ vẫn đang phục vụ.
- Đánh đổi: tốn thêm bộ nhớ (18 hàng thay vì 8), đổi lại cutover không có downtime và rollback được.
- Trong production cần thêm bước dọn các hàng của dimension cũ sau khi chuyển xong, và hash phải được tính trên nội dung đã chuẩn hóa. Engine của lab dùng `strip()`.

Ở M1, tôi cố ý đọc lại `run_manifest.json` từ đĩa thay vì dùng biến `snap_v1` trong bộ nhớ. Bằng chứng tái lập phải dựa vào thứ được lưu bền, không dựa vào trạng thái của tiến trình đang chạy.

## 5. Khó khăn và cách xử lý

- **Môi trường:** `python3` mặc định trên máy là 3.15.2 và chưa có numpy, nên lần thử đầu báo `ModuleNotFoundError: numpy`. Gói `numpy==2.0.2` mà đề khóa ra đời trước Python 3.15, nên tôi không cài vào bản này. Cách xử lý: tạo venv bằng `python3.12 -m venv .venv`, cài lại `requirements.txt`, rồi chạy mọi lệnh bằng `.venv/bin/python`. `check_frozen` vẫn báo OK.
- **Commit theo milestone:** M2 và M3 được viết cùng lúc. Tôi tách hai hunk diff và dùng `git apply --cached` để mỗi milestone có commit riêng, sau đó chạy lại test của từng phần.
- **Kiểm tra M5:** tôi in giá trị `bucket_transform` của 4 bưu cục để chắc rằng việc file được bỏ qua là nhờ cả bucket lẫn tiền tố, không phải do tình cờ.

## 6. Tự đánh giá và sử dụng AI

| Tiêu chí | Điểm tối đa | Tự đánh giá | Bằng chứng |
|---|---:|---:|---|
| M1 Time Travel & Manifest | 25 | 25 | 2 test đạt, `run_manifest.json` |
| M2 Direct Path & Catalog | 10 | 10 | 1 test đạt |
| M3 Delete-But-Still-There | 25 | 25 | 2 test đạt |
| M4 Incremental Re-Embed | 25 | 25 | 2 test đạt |
| M5 Partition Pruning | 15 | 15 | 1 test đạt |
| **Core** | **100** | **100** | `pytest-core.txt`: 8 passed |
| S1 v2→v3 (bonus) | +5 | +5 | `pytest-stretch.txt`: 2 passed |

Không có mục nào chưa đạt. Phần vấn đáp do TA đánh giá riêng.

**Sử dụng AI:** tôi dùng Claude Code (Anthropic) cho các việc sau:

- Đọc đề và lập kế hoạch.
- Viết code cho TODO1–7 trong `template.py`.
- Chạy test và lưu log.
- Soạn báo cáo này dựa trên kết quả chạy thật.

Log được sinh từ các lần chạy pytest thật (Claude Code thực thi lệnh qua `tee`) và không bị sửa tay. Không file khóa nào bị sửa. Tôi tự kiểm chứng bằng `check_frozen.py` (17/17 OK), các test autograder, edge và stretch, và bằng cách chạy riêng từng hàm để đối chiếu số liệu trong báo cáo với output.

## 7. Tài liệu tham khảo

- Tài liệu trong repo đề: `docs/student_guide.md` (các bước từng milestone), `docs/CHECKPOINTS.md`, `docs/RUBRIC.md`, `docs/SUBMISSION.md`.
- `docs/references/README.md`: phạm vi mô phỏng (sidecar JSON thay cho Puffin, bucket dùng MD5 thay vì Murmur3). `docs/references/duckdb/iceberg_duckdb_reference.sql`: chỉ đọc lướt để đối chiếu khái niệm direct path và time travel, không chạy.
- Mã nguồn engine được cấp: `lab/src/lakehouse_engine.py` (đọc để hiểu snapshot, manifest, CAS, delete, expire, orphan và pruning).
- Không dùng nguồn ngoài nào khác ngoài các liên kết Iceberg/Puffin specification được dẫn trong `docs/references/README.md`, và tôi chưa đọc các liên kết đó.
