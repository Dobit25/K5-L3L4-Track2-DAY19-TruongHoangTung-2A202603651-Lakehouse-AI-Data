# Báo cáo cá nhân — Lab 19

Đổi tên thành MSSV_HoTen.md. Thay hướng dẫn bằng phần trình bày của bạn; không dùng AI viết thay báo cáo hoặc tạo kết quả.

## 1. Thông tin

- Họ và tên: Trương Hoàng Tùng
- MSSV: 2A202603651
- Lớp: K5-L3L4-Track2-DAY19
- Repo bài nộp: https://github.com/Dobit25/K5-L3L4-Track2-DAY19-TruongHoangTung-2A202603651-Lakehouse-AI-Data
- Commit được nộp: `660c714f2c90df44120006431effd9a5d8fac615`; `4daa9c7104cb501280d7e307bd4b8291c2b529fd`
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.14, Windows, NumPy 2.0.2 và pytest 8.4.2.

## 2. Tóm tắt cách làm

Ở CP1, sau khi nạp corpus v1, chương trình ghi `run_manifest.json` để ghim tên bảng, ID snapshot, model, số chiều vector, phiên bản prompt và phiên bản index. Sau khi cập nhật corpus lên v2, chương trình đọc lại manifest từ đĩa và truy vấn snapshot `1001`. Snapshot này trả về mức phí COD `1.5%`, trong khi snapshot hiện tại `1002` trả về `2.0%`. Đọc snapshot cũ giữ nguyên con trỏ hiện tại.

Ở CP3, chunk thu hồi được ghi vào một tệp riêng. Xóa logic làm chunk biến mất khỏi snapshot mới nhất, còn snapshot cũ vẫn đọc được chunk và tệp vẫn tồn tại. Sau khi hết hạn snapshot cũ, catalog từ chối đọc snapshot đó. Tệp chỉ bị xóa khỏi đĩa khi chạy dọn tệp orphan.

Ở CP4, chương trình dùng khóa `(chunk_hash, model_id, dimension)` để tái sử dụng các vector đã có và chỉ nhúng khi gặp khóa mới. Corpus v1 ở 64 chiều cần 8 lượt nhúng. Cập nhật v2 ở cùng cấu hình chỉ cần 2 lượt vì hai chunk đổi nội dung. Chuyển sang 128 chiều cần thêm 8 lượt. Tổng cộng có 18 bản ghi, giữ cả vector 64 chiều và 128 chiều.

CP2 xác nhận quyền đọc trực tiếp qua metadata và khả năng ghi qua catalog. CP5 xác nhận truy vấn chỉ cần quét 1 trong 4 tệp đã phân vùng. S1 kiểm chứng việc đọc song song snapshot v2 và v3, cùng sidecar JSON mô phỏng deletion vector.

Engine dùng JSON/JSONL để mô phỏng snapshot, manifest và tệp dữ liệu của Iceberg trên máy cục bộ. Sidecar JSON chỉ mô phỏng hành vi của Puffin. Embedder tạo vector xác định từ hash, nên kết quả dùng để kiểm chứng việc tái sử dụng và số lượt nhúng. Chất lượng truy hồi ngữ nghĩa của mô hình thực nằm ngoài phạm vi kiểm tra.

## 3. Kết quả và bằng chứng

Kết quả dưới đây lấy từ các lần chạy lại bản đối chiếu triển khai tại commit local `660c714f2c90df44120006431effd9a5d8fac615`. Những lần chạy kiểm tra lại cho **8/8 test core** và **2/2 test stretch** đạt. Log edge đã lưu ghi **20/20 test edge và FROZEN** đạt. Các lệnh theo milestone chạy từ thư mục gốc repo. [Mã triển khai](../../lab/src/template.py) · [Log core](../../lab/results/pytest-core.txt) · [Log edge](../../lab/results/pytest-edge.txt) · [Log stretch](../../lab/results/pytest-stretch.txt)

### M1 — Time Travel và Run Manifest

Manifest đọc lại từ đĩa ghim snapshot v1 `1001`. Truy vấn snapshot này trả phí COD `1.5%`, còn truy vấn bản mới nhất trả `2.0%`. Sau phép đọc lịch sử, con trỏ hiện tại vẫn là snapshot v2 `1002`. Manifest sinh lại giống từng byte với tệp đã lưu. [Manifest M1](../../lab/results/run_manifest.json) · [Log core](../../lab/results/pytest-core.txt)

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -k m1
```

Kết quả kiểm tra đạt 2/2 test M1.

### M2 — Direct Path và Catalog

Direct path đọc được 8 dòng từ metadata. Thử ghi qua cùng reader phát sinh `PermissionError`. Sau khi mở bảng qua catalog và thêm một chunk, bảng đọc lại được 9 dòng và ID snapshot tăng. [Log core](../../lab/results/pytest-core.txt)

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -k m2
```

Kết quả kiểm tra đạt 1/1 test M2.

### M3 — Delete-But-Still-There

Sau xóa logic, snapshot mới nhất không còn `CHUNK-RECALL-01`. Snapshot cũ vẫn đọc được chunk và tệp thu hồi còn trên đĩa. Sau expire, đọc snapshot cũ qua catalog phát sinh `KeyError` và tệp vẫn còn. Bước dọn tệp orphan xóa đúng một tệp dữ liệu. Kiểm tra trên đĩa xác nhận tệp thu hồi đã biến mất. [Log core](../../lab/results/pytest-core.txt)

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -k m3
```

Kết quả kiểm tra đạt 2/2 test M3.

### M4 — Hash-Keyed Incremental Re-Embed

Corpus v1 ở 64 chiều cần 8 lượt nhúng. Cập nhật v2 ở cùng cấu hình cần 2 lượt vì chỉ hai chunk đổi hash nội dung. Chuyển sang 128 chiều cần 8 lượt vì số chiều là một phần của khóa. Kết quả có 18 bản ghi và giữ cả vector 64d lẫn 128d. [Log core](../../lab/results/pytest-core.txt)

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -k m4
```

Kết quả kiểm tra đạt 2/2 test M4.

### M5 — Partition Pruning

Kế hoạch có 4 tệp phân theo bưu cục. Truy vấn với `region_prefix="HN"` và `depot_id="HN-CG"` bỏ qua 3 tệp, quét 1 tệp và chỉ trả về `CHUNK-COD-01A` cùng `CHUNK-COD-01B`. [Log core](../../lab/results/pytest-core.txt)

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -k m5
```

Kết quả kiểm tra đạt 1/1 test M5.

### Stretch S1: v2→v3 (tùy chọn, +5)

Sau khi nâng format lên v3 và xóa `CHUNK-SLA-04B`, snapshot v2 đọc được 8 dòng và snapshot v3 đọc được 7 dòng. Các dòng còn lại trong snapshot v3 đều có `_row_id`. Engine tạo tệp `puffin/dv-*.json` mô phỏng deletion vector. Theo rubric, S1 có tối đa +5 điểm, ghi riêng ngoài 100 điểm core. [Log stretch](../../lab/results/pytest-stretch.txt) · [Rubric](../../docs/RUBRIC.md)

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -m stretch
```

Kết quả kiểm tra đạt 2/2 test stretch.

## 4. Quyết định kỹ thuật

M4 tái sử dụng vector theo khóa `(chunk_hash, model_id, dimension)`. Đầu vào gồm các chunk và danh sách vector đã lưu. Chương trình giữ các bản ghi cũ, lập tập khóa đã có rồi chỉ gọi embedder khi gặp khóa mới. Đầu ra gồm vector đã lưu và vector vừa tạo. Cách này giảm số lượt nhúng khi cập nhật từ v1 lên v2 xuống còn 2 và hỗ trợ chuyển từ 64d sang 128d. Đánh đổi là số bản ghi lưu trữ tăng khi giữ các cấu hình song song. [Mã M4](../../lab/src/template.py) · [Log core](../../lab/results/pytest-core.txt)

Trong production, khóa tương tự có thể giúp tái sử dụng vector khi định danh model bao gồm phiên bản và cấu hình sinh vector. Chất lượng truy hồi cần được đo bằng model và chỉ mục thực tế. Lab dùng embedder xác định từ hash để đo số lượt nhúng và kiểm tra kích thước vector. Engine mô phỏng lưu metadata và manifest bằng JSON, dữ liệu bằng JSONL và cập nhật con trỏ catalog trên filesystem cục bộ. [Phạm vi engine và embedder](../../docs/references/README.md)

## 5. Khó khăn và cách xử lý

**M1 báo `KeyError: 'snapshot_id'` trên bản starter.** Tái hiện bằng lệnh dưới đây trên commit starter `928a42e`. Nguyên nhân là `build_run_manifest` trả dictionary rỗng. Bản đối chiếu bổ sung đủ bảy trường manifest, ghi ra đĩa rồi đọc lại tên bảng và ID snapshot để truy vấn v1. Chạy lại cùng lệnh trên commit đối chiếu `660c714` đạt 2/2 test M1. [Log core](../../lab/results/pytest-core.txt) · [Manifest đã lưu](../../lab/results/run_manifest.json)

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -q -k m1
```

**M5 trả thừa kết quả với tiền tố `HN-NORTH`.** Tái hiện bằng cách nạp corpus v1 vào bảng có `region_truncate=2`, rồi gọi `explain_pruning(region_prefix="HN-NORTH")` với bộ lọc bưu cục để trống. Kết quả có cả vùng `HN-CENTRAL` vì engine cắt tiền tố truy vấn xuống `HN`. Bản triển khai dùng truy vấn `HN` và `HN-CG` theo đặc tả, giữ nguyên engine FROZEN. Chạy lại test M5 xác nhận kết quả đúng cho truy vấn này. [Engine mô phỏng](../../lab/src/lakehouse_engine.py) · [Hướng dẫn M5](../../docs/student_guide.md)

## 6. Tự đánh giá và sử dụng AI

| Checkpoint | Tiêu chí theo rubric và bằng chứng của bản đối chiếu |
|---|---|
| CP0 | Môi trường `.venv` chạy được starter. FROZEN khớp 17/17 tệp. |
| CP1 (25 điểm) | Đạt 2/2 test. Manifest ghim snapshot v1, đọc được cả hai mức COD và giữ con trỏ ở v2. |
| CP2 (10 điểm) | Đạt 1/1 test. Direct path đọc 8 dòng. Catalog ghi được dòng thứ 9 và tạo snapshot mới. |
| CP3 (25 điểm) | Đạt 2/2 test. Đã quan sát trạng thái của chunk, snapshot và tệp qua từng bước xóa, expire và cleanup. |
| CP4 (25 điểm) | Đạt 2/2 test. Số lượt nhúng là 8, 2 và 8. Tổng 18 bản ghi giữ cả hai số chiều. |
| CP5 (15 điểm) | Đạt 1/1 test. Bỏ qua 3 trong 4 tệp và trả đúng hai chunk COD. |
| S1 (tối đa +5 điểm) | Đạt 2/2 test stretch. Đọc được hai snapshot, xác nhận row ID và sidecar JSON. |

Các tiêu chí chức năng của bản đối chiếu đều có bằng chứng chạy. Toàn bộ suite đạt 35/35 test, gồm 5 test kiểm tra tài liệu. Điểm chính thức và phần vấn đáp thuộc đánh giá của TA. Bản tự làm chưa được so trực tiếp với kết quả này. [Rubric](../../docs/RUBRIC.md) · [Log core](../../lab/results/pytest-core.txt) · [Log edge](../../lab/results/pytest-edge.txt) · [Log stretch](../../lab/results/pytest-stretch.txt)

**Sử dụng AI và kiểm chứng.** Codex rà soát repo, hướng dẫn thiết lập môi trường, mô tả cách triển khai. Codex đối chiếu dữ liệu trả về với tiêu chí từng checkpoint. Các kết quả trong mục này ghi nhận lần kiểm chứng của agent. [Quy định sử dụng AI của Lab 19](../../docs/RULES.md)

## 7. Tài liệu tham khảo

- Trình tự thực hiện các milestone, API được gọi và lệnh kiểm tra. [Hướng dẫn thực hành Lab 19](../../docs/student_guide.md)
- Tiêu chí, trọng số core và điều kiện điểm stretch. [Rubric Lab 19](../../docs/RUBRIC.md)
- Quy tắc FROZEN, bằng chứng và sử dụng AI. [Quy định Lab 19](../../docs/RULES.md)
- Cách engine mô phỏng snapshot, catalog, deletion vector và vector bằng hash. [Phạm vi mô phỏng](../../docs/references/README.md) · [Mã engine](../../lab/src/lakehouse_engine.py)
- Phiên bản Python tương thích với NumPy đã ghim trong lab. [Ghi chú phát hành NumPy 2.0.2](https://numpy.org/devdocs/release/2.0.2-notes.html)
