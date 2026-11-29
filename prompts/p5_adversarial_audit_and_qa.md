# Lịch sử Prompt Kiểm toán Phản biện, Tái cấu trúc & QA (`tests/audit_is_project.py`, `README.md`, `docs/TranGiaThuan_072206007183.docx`)

Tài liệu ghi lại quá trình thiết lập kỹ năng kiểm định tự động, hai đợt kiểm toán bảo mật độc lập (16 $\rightarrow$ 25 $\rightarrow$ 30 hạng mục), làm sạch lịch sử Git, tái cấu trúc repo thành `algorithms/`, `tests/`, `docs/` và kiểm tra chất lượng tài liệu Word trước khi nộp.

---

## Bước 1 (P01) | 2026-11-23 15:10 – 2026-11-23 23:05

**File tạo ra:** `tests/audit_is_project.py`, `.gitignore`, `docs/TranGiaThuan_072206007183.docx`

```text
Thiết lập quy trình kiểm định tự động ban đầu và khởi tạo báo cáo tổng hợp Word trước khi tinh chỉnh mã nguồn (`commit d0280f3`):
1. Xây dựng kỹ năng `is-crypto-auditor` và script kiểm định tự động ban đầu gồm 16 hạng mục: quét cây cú pháp trừu tượng AST kiểm tra cấm thư viện mật mã có sẵn (`cryptography`, `PyCryptodome`, `hashlib`, `ssl`...), xác minh vector chuẩn SHA-256 và AES-128, rồi mở rộng phạm vi kiểm toán cho cả RSA và ECDSA.
2. Tạo tệp `.gitignore` để loại bỏ `__pycache__/` và `*.py[cod]`, đồng thời gỡ các tệp `.pyc` đã lỡ đưa lên Git.
3. Tổng hợp nội dung từ 4 báo cáo thành bản thảo báo cáo Word `docs/TranGiaThuan_072206007183.docx` với công thức toán OMML và kịch bản chụp ảnh kết quả thực thi.
```

---

## Bước 2 (P02) | 2026-11-23 18:07 – 2026-11-26 10:58

**File chỉnh sửa:** `tests/audit_is_project.py`, `docs/TranGiaThuan_072206007183.docx`

```text
Chuẩn hóa học thuật báo cáo Word và thực hiện kiểm toán chỉ đọc 2 lần trước khi áp dụng chỉnh sửa (`commit 80f5792`):
1. Chuẩn hóa công thức toán học (OMML), viết lại diễn đạt tránh trùng lặp văn bản và gắn đủ bộ tài liệu tham khảo chuẩn IEEE `[1]–[12]` trong `docs/TranGiaThuan_072206007183.docx`.
2. Thực hiện đợt kiểm toán chỉ đọc lần 1 nhằm rà soát lỗi logic trong mã nguồn (làm cơ sở vá AES-128 ECB và Miller–Rabin/raw chunking RSA), sau đó chạy đợt kiểm toán chỉ đọc tiền nộp bài (nâng lên 25 hạng mục) đối chiếu chéo giữa code và Word.
3. Khắc phục đồng bộ 3 nhóm sai lệch trên Word (tọa độ $R = (16, 4)$ trên $E(\mathbb{F}_{17})$, bảng `Table 3.1` SHA-256, loại bỏ nhận định sai về RFC 6979 / Straus's multi-exponentiation, đồng nhất 1 bộ benchmark duy nhất), kiểm tra thông tin sinh viên `"Trần Gia Thuận"` trên cả 4 file và soạn bộ câu hỏi bảo vệ đồ án.
```

---

## Bước 3 (P03) | 2026-11-27 12:10 – 2026-11-28 16:02

**File chỉnh sửa:** `tests/audit_is_project.py`, `docs/TranGiaThuan_072206007183.docx`, `README.md`

```text
Kích hoạt kiểm toán phản biện bảo mật độc lập đợt 2 nâng cấp bộ kiểm thử lên 30/30 hạng mục và đồng bộ tài liệu hướng dẫn (`commit 1efce1b`):
1. Đóng vai chuyên gia kiểm toán mật mã phản biện độc lập để rà soát lỗ hổng điều kiện biên và kênh kề trên cả 4 thuật toán; nâng cấp `audit_is_project.py` lên 30 hạng mục kiểm định toàn diện gồm: quét AST cấm import ngoài, NIST FIPS 180-4 & 197, Padding Oracle / độ dài khối sai ở AES-128, chuỗi rỗng / `e` chẵn / Bleichenbacher ở RSA, cofactor `h > 1` / BIP-62 `low_s` ở ECDSA và kiểm tra đối chiếu 8 mục cùng số liệu thực nghiệm trên cả 4 báo cáo.
2. Cập nhật đồng bộ các giải thích gia cố bảo mật sang `docs/TranGiaThuan_072206007183.docx` và `README.md`.
3. Kiểm chứng chi tiết ví dụ tính tay SHA-256 cho chuỗi họ tên sinh viên và xuất danh sách hình chụp màn hình Terminal kèm chú thích tiếng Anh chuẩn xác.
```

---

## Bước 4 (P04) | 2026-11-28 16:04 – 2026-11-28 17:32

**File tạo ra:** `PROJECT_REQUIREMENTS.md`, `tests/audit_is_project.py`, `README.md`, `.gitignore`

```text
Dọn sạch lịch sử kho lưu trữ Git, tách script kiểm định độc lập và chuẩn hóa cây thư mục cùng trang chủ `README.md` (`commits ad2c5e6, b2c5110, 8356821, 829bf0e, 76dbf14`):
1. Bổ sung `.agents/` và `.kilo/` vào `.gitignore`, sử dụng `git filter-branch` xóa sạch hai thư mục này khỏi toàn bộ lịch sử commit trước khi đẩy lại lên GitHub.
2. Tách `audit_is_project.py` thành bộ kiểm định hoàn toàn độc lập không phụ thuộc đường dẫn tuyệt đối cá nhân để bất kỳ ai sau khi `git clone` đều chạy được bằng một lệnh duy nhất.
3. Quy hoạch lại cấu trúc repository gồm `algorithms/`, `tests/`, `docs/` và `PROJECT_REQUIREMENTS.md`; cập nhật `tests/audit_is_project.py` kiểm tra tiêu đề `## Section {i}.` khớp với 4 báo cáo tiếng Anh và viết lại hoàn chỉnh `README.md` 9 phần kèm hướng dẫn chạy cờ `-X utf8`.
```

---

## Bước 5 (P05) | 2026-11-28 17:35 – 2026-11-29 13:14

**File chỉnh sửa:** `docs/TranGiaThuan_072206007183.docx`, `tests/audit_is_project.py`, `docs/bao_cao_rsa.md`

```text
Đồng bộ cuối cùng tài liệu Word theo cấu trúc thư mục mới và thực hiện rà soát chất lượng 3 lớp trước khi nộp (`commits 7cfc108, d886f91`):
1. Cập nhật toàn bộ tên tệp và câu lệnh chạy trong `docs/TranGiaThuan_072206007183.docx` sang đường dẫn chuẩn `algorithms/...` và `tests/audit_is_project.py`, kèm danh sách các ảnh chụp màn hình Terminal sạch cần cập nhật lại.
2. Sửa lỗi đếm `168` thành `167 small odd primes` trong `docs/bao_cao_rsa.md`, rà lại cơ chế import đa ngữ cảnh trong AES/ECDSA và xác minh `python -B -X utf8 tests/audit_is_project.py` đạt 30/30 PASS.
3. Thực hiện kiểm tra XML trực tiếp bên trong tệp Word `docs/TranGiaThuan_072206007183.docx` ở mức khắt khe nhất (mục lục tự động, đánh số trang, khoảng trắng/ngắt đoạn, tràn bảng và nhãn hình/bảng) trước khi bàn giao đồ án.
```
