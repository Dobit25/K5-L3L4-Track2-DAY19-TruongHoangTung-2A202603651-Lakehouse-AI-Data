# Lab 19 — Báo cáo triển khai đối chiếu

## Quá trình thực hiện

1. Kiểm tra FROZEN và chạy starter để ghi nhận trạng thái ban đầu. Bộ test báo 25 đạt và 10 lỗi chức năng ở các hàm TODO.
2. Hoàn thiện bảy hàm M1–M5 và S1 trong `template.py`, dùng lại API của engine và dữ liệu gốc. Mỗi lượt kiểm tra dùng warehouse mới để có thể tái hiện. [Mã triển khai](../../lab/src/template.py)
3. Chạy smoke, các cell Python trong notebook, ba nhóm test và toàn bộ suite. Chạy riêng M1 để tạo manifest trong warehouse tạm, sau đó sao chép nguyên tệp vào thư mục kết quả. Lần chạy M1 độc lập thứ hai cho nội dung manifest giống từng byte. [Manifest M1](../../lab/results/run_manifest.json)

## Kết quả quan sát được

| Mục | Cách kiểm chứng và kết quả |
|---|---|
| M1 - Time Travel | Ghi manifest với snapshot `1001`, sau đó cập nhật theo `chunk_id`. Đọc lại manifest từ đĩa cho COD `1.5%` và 8 hash lịch sử. Bản hiện tại cho COD `2.0%` và vẫn ở snapshot `1002`. |
| M2 - Direct Path và Catalog | Đọc 8 dòng qua đường dẫn metadata. Phép ghi trực tiếp báo `PermissionError`. Ghi qua bảng mở từ catalog tạo snapshot mới có 9 dòng. |
| M3 - Xóa và thu hồi tệp | Nạp chunk thu hồi trong lần ghi riêng. Sau xóa logic, snapshot mới ẩn chunk, snapshot cũ còn đọc được và file còn trên đĩa. Sau expire, catalog báo `KeyError` khi đọc snapshot cũ nhưng file vẫn tồn tại. Cleanup xóa một file orphan, chính là file của chunk thu hồi. |
| M4 - Re-embed gia tăng | Ba lượt gọi embedder lần lượt là `8`, `2` và `8`, tạo 18 bản ghi có cả 64d và 128d. Kiểm tra bổ sung xác nhận hai chunk trùng nội dung dùng chung một lần nhúng trong cùng cấu hình, chạy lại không gọi embedder thêm, và đổi model tạo bản ghi mới. |
| M5 - Pruning | Tạo một file cho mỗi bưu cục. Truy vấn `HN` / `HN-CG` quét 1 trong 4 file và trả `CHUNK-COD-01A`, `CHUNK-COD-01B`. |
| S1 - v2 → v3 | Snapshot v2 đọc 8 dòng và snapshot v3 sau xóa còn 7 dòng. Các dòng còn lại có `_row_id` và engine sinh sidecar JSON mô phỏng deletion vector. |

Các lần chạy lưu log cho **8 test core, 20 test edge/FROZEN và 2 test stretch**, tất cả đều đạt. Lượt chạy toàn bộ suite đạt **35/35**, gồm thêm 5 test kiểm tra tính nhất quán của tài liệu. FROZEN xác nhận **17/17** tệp khóa. [Log core](../../lab/results/pytest-core.txt) · [Log edge](../../lab/results/pytest-edge.txt) · [Log stretch](../../lab/results/pytest-stretch.txt)

## Quyết định kỹ thuật và phạm vi

- M1 dùng cả tên bảng và ID snapshot từ manifest đã đọc lại. Nhờ vậy các trường đã lưu xác định đầu vào lịch sử trong cùng warehouse. ID snapshot thuộc phạm vi của bảng trong catalog mô phỏng.
- M4 dùng khóa `(chunk_hash, model_id, dimension)` và giữ toàn bộ bản ghi trước đó. Cơ chế này tiết kiệm lượt nhúng lại và giữ được nhiều cấu hình vector, với chi phí tăng số bản ghi lưu trữ.
- M5 dùng tiền tố `HN` dài đúng hai ký tự theo đề. Engine được cấp có hành vi sai với tiền tố như `H` hoặc `HN-NORTH`, nên kết quả M5 chỉ xác nhận truy vấn đã đặc tả.
- Engine lưu JSON/JSONL và sidecar JSON. Embedder tạo vector xác định từ hash để kiểm chứng số lần gọi. Phần kiểm chứng dùng engine cục bộ, còn SQL DuckDB tham khảo cần môi trường Iceberg riêng. [Phạm vi mô phỏng](../../docs/references/README.md)

## Tái kiểm tra

Từ thư mục gốc dự án, chạy:

```powershell
.\.venv\Scripts\python.exe lab/tools/check_frozen.py
.\.venv\Scripts\python.exe lab/src/template.py
.\.venv\Scripts\python.exe lab/tools/test_lab.py -q
```

Để đối chiếu với bản tự làm, so sánh các trường của manifest, kết quả snapshot và vòng đời file, khóa vector cùng số lượt nhúng, và số file được quét. Tên file dữ liệu chứa thành phần ngẫu nhiên nên phép so sánh M3 nên dựa vào file thu hồi thực tế của mỗi lần chạy.

## Tài liệu tham khảo

[Hướng dẫn Lab 19](../../docs/student_guide.md) · [Rubric Lab 19](../../docs/RUBRIC.md) · [Engine mô phỏng được cấp](../../lab/src/lakehouse_engine.py)
