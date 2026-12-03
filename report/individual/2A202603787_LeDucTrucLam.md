# Báo cáo cá nhân — Lab 19

Đổi tên thành MSSV_HoTen.md. Thay hướng dẫn bằng phần trình bày của bạn; không dùng AI viết thay báo cáo hoặc tạo kết quả.

## 1. Thông tin

- Họ và tên: Lê Đức Trúc Lâm
- MSSV: 2A202603787
- Lớp: L3L4 - Track 2
- Repo bài nộp: https://github.com/truclamld/K5-L3L4-Track2-DAY19-LeDucTrucLam-2A202603787-Lakehouse-AI-Data
- Commit được nộp: 7ec752f283b5758da7b9b7154f00af60bd52b85f (không tính commit điền phần này)
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.13.9, macOS 27 ARM, numpy 2.5.5 (do 2.0.2 theo đề bị lỗi), pytest 8.4.2.

## 2. Tóm tắt cách làm

_Mô tả cách ghim run manifest, đọc snapshot, xóa logic/vật lý và cập nhật vector theo content hash trong Lab 19. Nêu checkpoint đã hoàn thành và giới hạn của engine JSON/JSONL, embedder bằng hash._

Trong bài này, manifest được ghim thông qua `run_id` có chứa ngày giờ chạy độc nhất. Snapshot ID được ghi lại sau khi quá trình ghi dữ liệu được commit thành công, giúp dễ dàng truy ra phiên bản tại thời điểm snapshot.

Khi dữ liệu được xoá logic, dữ liệu đó chỉ bị xoá khỏi snapshot hiện tại, còn các snapshot cũ vẫn giữ lại dữ liệu đã bị xoá đó. Để xoá vật lý, phải chạy lệnh expire snapshot để xoá toàn bộ snapshot cũ và xoá bỏ file từ snapshot cũ bằng lệnh remove orphan files.

Đã hoàn thành các checkpoint từ CP1 - CP5, không hoàn thành S1.


## 3. Kết quả và bằng chứng

Dẫn đến code `../../lab/src/template.py` và log đã tạo trong `../../lab/results`. Không thay hướng dẫn bằng số mẫu của đề nếu chưa chạy ra kết quả đó.

### M1 — Time Travel và Run Manifest

_Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Đọc được 1.5% ở snapshot cũ và 2.0% ở latest; current snapshot vẫn là v2._

Commit: 75e7e6d

Test: ```python lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k m1 -v```

Log: [pytest-core.txt](../../lab/results/pytest-core.txt)

Từ run manifest chứa snapshot ID 1001 lưu trên đĩa, bằng cách thêm parameter snapshot ID vào lệnh read_rows trong bảng, phiên bản dữ liệu cũ có chunk ID `CHUNK-COD-01A` có chứa 1.5% trong text, trong khi bản mới với cùng chunk ID là 2.0%. Việc đọc lại snapshot cũ không làm rollback dữ liệu về snapshot đấy, như đã kiểm tra bằng lệnh `current_snapshot_id`.

### M2 — Direct Path và Catalog

_Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Direct path đọc 8 dòng và từ chối ghi; catalog ghi được dòng thứ 9, snapshot tiến lên._

Commit: c823880

Test: ```python lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k m2 -v```

Log: [pytest-core.txt](../../lab/results/pytest-core.txt)

Trong công cụ direct_path đọc thẳng dữ liệu từ file, kết quả trả ra từ read_rows() là một list 8 items, tương đương 8 dòng trong bảng. Nhưng khi công cụ này thử chèn record vào bảng, lỗi Permission Error xảy ra. Đó là do công cụ này chỉ có quyền đọc (read-only), không có quyền ghi.

Trong khi đó, công cụ catalog cho phép đọc và ghi, nên công cụ này không chỉ đọc được đúng 8 dòng như direct_path, mà còn ghi được thành công thêm 1 bản ghi mới. Kiểm tra bảng mới cho thấy số dòng đã tăng lên 9, còn snapshot lên 1 đơn vị (hơn snapshot cũ).

### M3 — Delete-But-Still-There

_Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Sau delete: latest không có chunk, snapshot cũ và file vẫn còn. Sau expire: API qua catalog không đọc snapshot cũ. Sau cleanup: file thu hồi không còn._

Commit: 2a6d394

Test: ```python lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k m3 -v```

Log: [pytest-core.txt](../../lab/results/pytest-core.txt)

Trong lần đầu delete dữ liệu, query bảng bằng read_rows không còn chunk đã delete, nhưng khi query bằng snapshot cũ trước delete thì chunk đã xoá vẫn còn, và cả file recall chứa chunk đã xoá đấy.

Khi chạy lệnh expire và giữ lại 1 snapshot, tất cả snapshot trừ snapshot mới nhất bị xoá khỏi database và không thể query được nữa, nhưng file chứa dữ liệu cũ đấy vẫn còn trên đĩa và có thể tra soát được. Chỉ khi chạy lệnh remove_orphan_files, tất cả file trên đĩa không gắn với snapshot nào bị xoá hẳn, lúc đó dữ liệu mới thực sự mất đi.

### M4 — Hash-Keyed Incremental Re-Embed

_Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Số lần gọi lần lượt là 8, 2 và 8; tổng 18 hàng vector, đồng thời có 64d và 128d._

Commit: d3b8e7e

Test: ```python lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k m4 -v```

Log: [pytest-core.txt](../../lab/results/pytest-core.txt)

Lần gọi đầu tiên, danh sách vector hiện tại đang rỗng, nên các chunk đều chưa có vector liên kết. Có tổng cộng 8 chunk trong dữ liệu nên 8 vector tương ứng được tạo với chunk hash tạo từ text của chunk, model ID của embed model và dimension của embed model.

Lần gọi thứ 2, danh sách đã có vector liên kết. Trong v2, có 2 chunk có nội dung text thay đổi. Nội dung text mới khiến chunk hash bị thay đổi so với chunk hash cũ, khiến key vector không còn khớp (không tìm thấy trong seen key). Do vậy 2 vector mới đã được tạo lại với hash mới cho 2 chunk này.

Lần gọi thứ 3, cùng dữ liệu v2, nhưng dimension bị thay đổi từ 64 lên 128. Điều này khiến toàn bộ key của các vector mới bị thay đổi so với vector cũ, do dimension là 1 thành phần trong key. Bộ embed thay toàn bộ vector cũ với key cũ thành vector mới theo dimension mới (8 vector).


### M5 — Partition Pruning

_Ghi hành vi quan sát được, lệnh kiểm tra, commit và đường dẫn log. Giải thích bằng kết quả của bạn: Plan có 4 file, bỏ qua ít nhất 2 file và trả đúng CHUNK-COD-01A, CHUNK-COD-01B._

Commit: fad2757

Test: ```python lab/tools/test_lab.py lab/tests/autograder/test_lab.py -k m5 -v```

Log: [pytest-core.txt](../../lab/results/pytest-core.txt)

Đầu tiên, các chunk được nhóm lại theo các depot ID như `HN-CG`, tạo thành 4 nhóm chunk tương đương 4 depot ID đặc trưng. Khi insert vào table, cả cụm nhóm được insert vào, tạo ra 4 file dữ liệu theo các nhóm.

Bộ lọc được đặt là depot "HN-CG" và region "HN". Khi quét qua các file, hệ thống bỏ qua các depot ID khác là "HN-DD", "SG-Q1" và "DN-HC", do vậy 3 file dữ liệu tương ứng bị bỏ qua, chỉ có đúng 1 file có depot ID là "HN-CG" được mở.

Khi mở file dữ liệu của depot ID, hệ thống tiếp tục tìm kiếm các chunk có tiền tố region bắt đầu bằng "HN". Cả 2 chunk `CHUNK-COD-01A` và `CHUNK-COD-01B` của depot ID "HN-CG" đều có region bắt đầu bằng HN ("HN-NORTH"), nên hệ thống trả về 2 chunk này.

### Stretch S1: v2→v3 (tùy chọn, +5)

Nếu làm S1, dẫn log hai test stretch, snapshot 8/7 dòng, row ID và sidecar JSON mô phỏng deletion vector. Điểm +5 ghi riêng ngoài 100 điểm core; nếu bỏ qua, ghi rõ.

Không thực hiện.

## 4. Quyết định kỹ thuật

_Chọn một quyết định ảnh hưởng kết quả, giải thích đầu vào/đầu ra và đánh đổi. Phân biệt khái niệm production với phần engine mô phỏng._

Trong milestone 3, việc delete theo logic là lựa chọn chuẩn trong quá trình xử lý xoá dữ liệu. Khi dữ liệu bị xoá, dữ liệu sẽ tạm thời bị ẩn khỏi snapshot mới những vẫn tồn tại trên storage. Việc này sẽ giúp giảm thiểu nguy cơ xoá nhầm hay đảm bảo trường hợp cần khôi phục 1 số dữ liệu nhất định, có thể restore lại qua snapshot cũ.

Đánh đổi lại là việc dữ liệu cũ không còn sử dụng bị dồn lại có thể tiêu tốn tài nguyên lưu trữ và nguy cơ lộ lọt nếu database không được bảo mật đúng. Cần có thêm cơ chế bảo mật cả dữ liệu cũ lẫn mới để tránh lộ lọt, đồng thời có cơ chế dọn dẹp định kỳ để giải phóng tài nguyên lưu trữ.

## 5. Khó khăn và cách xử lý

_Ghi lỗi thực tế, cách tái hiện, sửa đổi và kiểm tra lại._

Trong milestone 4, khi append vào danh sách các embed vector, mình chỉ append mỗi chunk mà quên không append key và chính vector. Test xảy ra lỗi khi không đọc được model_id và dimension. Nhờ kiểm tra kỹ lại cấu trúc của 1 vector, mình đã chỉnh sửa lại cho append 1 dictionary gồm chunk, các key gồm chunk hash, model ID, dimension, và chính vector. Chạy pytest đã cho kết quả pass.

## 6. Tự đánh giá và sử dụng AI

_Đối chiếu từng CP với docs/RUBRIC.md, nêu phần chưa đạt. Ghi công cụ AI, mục đích sử dụng và việc bạn đã tự kiểm chứng._

Toàn bộ checkpoint trong rubric đã được hoàn thành về mặt kỹ thuật. Phần báo cáo có thể có thiếu sót liên quan đến các nội dung giải thích kết quả và cách diễn đạt chưa tốt, nên điểm thành phần có thể thấp hơn số điểm tối đa tương ứng một chút.

Codex được sử dụng trong bài nhằm mục đích kiểm tra thiếu sót trong quá trình code thủ công file `template.py`. Codex cũng đồng thời gợi ý cách điền báo cáo bằng 1 loạt các câu hỏi cho từng phần, nhưng không viết hộ.

## 7. Tài liệu tham khảo

_Liệt kê nguồn và phần tham khảo, hoặc ghi không dùng nguồn ngoài._

Không dùng nguồn ngoài.
