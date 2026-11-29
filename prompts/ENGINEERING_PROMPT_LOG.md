# Nhật ký Prompting Kỹ thuật (Engineering Prompt Log)

Tài liệu này tổng hợp toàn bộ lịch sử prompting thực tế của đồ án môn **An toàn thông tin (Information Security)** do sinh viên **Trần Gia Thuận (MSSV: `072206007183`, chữ số cuối: `3`)** thực hiện qua **10 phiên làm việc Antigravity** (`2026-11-21` đến `2026-11-29`) và **17 commit Git** (`370346c` đến `d886f91`).

| Tệp nhật ký | Phạm vi tài liệu liên kết |
| :--- | :--- |
| [p1_sha256_first_principles.md](./p1_sha256_first_principles.md) | [algorithms/sha256.py](../algorithms/sha256.py), [docs/bao_cao_sha256.md](../docs/bao_cao_sha256.md) |
| [p2_aes128_gf256_cbc.md](./p2_aes128_gf256_cbc.md) | [algorithms/aes128.py](../algorithms/aes128.py), [docs/bao_cao_aes128.md](../docs/bao_cao_aes128.md) |
| [p3_rsa_miller_rabin_crt.md](./p3_rsa_miller_rabin_crt.md) | [algorithms/rsa.py](../algorithms/rsa.py), [docs/bao_cao_rsa.md](../docs/bao_cao_rsa.md) |
| [p4_ecdsa_secp256k1.md](./p4_ecdsa_secp256k1.md) | [algorithms/ecdsa.py](../algorithms/ecdsa.py), [docs/bao_cao_ecdsa.md](../docs/bao_cao_ecdsa.md) |
| [p5_adversarial_audit_and_qa.md](./p5_adversarial_audit_and_qa.md) | [tests/audit_is_project.py](../tests/audit_is_project.py), [PROJECT_REQUIREMENTS.md](../PROJECT_REQUIREMENTS.md), [README.md](../README.md), [.gitignore](../.gitignore), [docs/TranGiaThuan_072206007183.docx](../docs/TranGiaThuan_072206007183.docx) |

---

## Bước 1 (P01–P04) | 2026-11-21 20:42 – 22:22

**File tạo ra:** `algorithms/sha256.py`, `algorithms/aes128.py`, `algorithms/rsa.py`, `algorithms/ecdsa.py`, `docs/bao_cao_sha256.md`, `docs/bao_cao_aes128.md`, `docs/bao_cao_rsa.md`, `docs/bao_cao_ecdsa.md`, `README.md`

```text
Đọc toàn bộ yêu cầu đề bài và thông tin cá nhân của tôi (Họ tên: Trần Gia Thuận, MSSV: 072206007183, chữ số cuối: 3), kiểm tra kỹ quy định ánh xạ thuật toán rồi triển khai hoàn chỉnh 4 thuật toán từ nguyên lý gốc qua các commit đầu (`370346c`..`eeabdb5`):
1. Xác định 4 thuật toán theo đúng quy tắc MSSV: SHA-256 (bắt buộc), AES-128 (khóa 128-bit lấy từ 128 bit đầu của SHA-256 chuỗi họ tên UTF-8 "Trần Gia Thuận"), RSA (chữ số cuối 3 mod 3 = 0) và ECDSA trên đường cong secp256k1 (chữ số cuối 3 mod 4 = 3).
2. Cài đặt mã nguồn Python thuần từ nguyên lý gốc (tuyệt đối không dùng thư viện mật mã có sẵn như cryptography, PyCryptodome, PyNaCl, OpenSSL, hashlib), chỉ sử dụng thư viện chuẩn Python và tích hợp liên kết chéo sang module sha256.py tự viết cho AES-128 và ECDSA.
3. Soạn đầy đủ 4 báo cáo học thuật đảm bảo 8 mục bắt buộc cho mỗi thuật toán: lịch sử/phạm vi, nền tảng toán học, kiến trúc chi tiết và mã giả, tính toán minh họa từng bước bằng tay, giải thích mã nguồn, kiểm thử vector chuẩn và đánh giá hiệu năng thực nghiệm, ưu/nhược điểm cùng trường hợp sử dụng.
```

---

## Bước 2 (P05–P07) | 2026-11-22 12:29 – 2026-11-23 23:05

**File chỉnh sửa:** `algorithms/aes128.py`, `docs/bao_cao_aes128.md`, `algorithms/ecdsa.py`, `tests/audit_is_project.py`, `.gitignore`, `docs/TranGiaThuan_072206007183.docx`

```text
Rà soát lỗi suy diễn khóa sinh viên, loại bỏ phụ thuộc dự phòng và thiết lập quy trình kiểm định ban đầu trước khi đóng gói (`commit d0280f3`):
1. Phát hiện sai sót nối thừa chữ số '3' vào chuỗi kiểm thử thành 'Tran Gia Thuan 3' trong aes128.py; yêu cầu sửa lại chỉ sử dụng chính xác chuỗi họ tên "Trần Gia Thuận" (18 byte UTF-8) để băm lấy khóa 128-bit và đổi ví dụ tính tay Vòng 0–1 sang chuỗi "Tran Gia Thuan" (14 byte) đệm PKCS#7 thêm 2 byte `0x02 0x02` cho khớp hoàn toàn giữa mã nguồn và báo cáo.
2. Xóa bỏ nhánh dự phòng `except ImportError: import hashlib` trong ecdsa.py để ép sử dụng trực tiếp module `sha256.py` tự viết, đồng thời mở rộng bộ kiểm định tự động quét AST trên cả 4 thuật toán.
3. Tạo `.gitignore` để chặn `__pycache__/`, `*.py[cod]` và xóa toàn bộ file `.pyc` đã lỡ đưa vào chỉ mục Git, đồng thời tổng hợp bản thảo báo cáo Word `TranGiaThuan_072206007183.docx` kèm công thức OMML và ảnh chụp kết quả chạy code.
```

---

## Bước 3 (P08–P10) | 2026-11-23 18:07 – 2026-11-24 21:38

**File chỉnh sửa:** `algorithms/aes128.py`, `algorithms/rsa.py`, `docs/TranGiaThuan_072206007183.docx`

```text
Chuẩn hóa báo cáo Word theo chuẩn học thuật và thực hiện kiểm toán bảo mật đợt 1 ở chế độ chỉ đọc trước khi vá lỗi mã nguồn (`commit 80f5792`):
1. Chuẩn hóa công thức toán học (LaTeX/OMML), bổ sung hệ thống trích dẫn chuẩn IEEE `[1]–[12]` và biên tập lại văn phong học thuật tránh trùng lặp nội dung trên tài liệu Word.
2. Yêu cầu chạy kiểm toán chỉ đọc toàn bộ dự án để rà soát lỗi logic, sau đó áp dụng bản vá: thêm kiểm tra độ dài bản mã phải là bội số dương của 16 byte trong `giai_ma_aes128_ecb` của aes128.py.
3. Trong `rsa.py`, sửa miền chọn cơ số Miller–Rabin từ `secrets.randbelow(n - 4) + 2` thành `secrets.randbelow(n - 3) + 2`, ép kiểm tra `n.bit_length() == key_size` khi sinh khóa và chuẩn hóa khung raw chunking thành `0x00 || chunk_len (2B) || chunk || 0x00...` (`max_chunk = mod_len - 3`) để luôn đảm bảo `m < n`.
```

---

## Bước 4 (P11–P13) | 2026-11-24 21:40 – 2026-11-26 10:58

**File chỉnh sửa:** `docs/bao_cao_sha256.md`, `docs/bao_cao_aes128.md`, `docs/bao_cao_rsa.md`, `docs/bao_cao_ecdsa.md`, `docs/TranGiaThuan_072206007183.docx`, `tests/audit_is_project.py`

```text
Đối chiếu chéo ở chế độ chỉ đọc giữa mã nguồn Python, các báo cáo Markdown và tài liệu Word `docs/TranGiaThuan_072206007183.docx` trước khi bảo vệ:
1. Thống nhất một bộ số liệu thực nghiệm (benchmark) duy nhất xuyên suốt giữa đầu ra chạy thực tế và báo cáo, sửa lại tên hàm và chú thích cho khớp đúng mã nguồn hiện hành (chuyển phạm vi kiểm toán từ 16 lên 25 hạng mục).
2. Sửa dứt điểm các sai sót toán học và mô tả sai thực tế cài đặt: sửa tọa độ điểm kết quả trên đường cong nhỏ E(F_17) từ R=(16, 13) về đúng R=(16, 4); sửa toán hạng xoay vòng trung gian ở bảng `Table 3.1` của SHA-256; xóa bỏ các nhận định không có thật trong code về RFC 6979 hay Straus's multi-exponentiation.
3. Rà soát sự có mặt của toàn bộ tên sinh viên "Trần Gia Thuận" và từng thư viện chuẩn trong `ecdsa.py`, đồng thời tạo bài luyện hỏi đáp bảo vệ đồ án (viva walkthrough) bám sát mã nguồn.
```

---

## Bước 5 (P14–P15) | 2026-11-27 12:10 – 2026-11-28 16:02

**File chỉnh sửa:** `algorithms/sha256.py`, `algorithms/aes128.py`, `algorithms/rsa.py`, `algorithms/ecdsa.py`, `tests/audit_is_project.py`, `docs/bao_cao_sha256.md`, `docs/bao_cao_aes128.md`, `docs/bao_cao_rsa.md`, `docs/bao_cao_ecdsa.md`, `docs/TranGiaThuan_072206007183.docx`, `README.md`

```text
Kích hoạt kiểm toán phản biện bảo mật độc lập đợt 2 để tìm và vá triệt để các lỗ hổng điều kiện biên và nâng cấp bộ test (`commit 1efce1b`):
1. Gia cố 4 module mật mã: trong `aes128.py`, kiểm tra ma trận trạng thái 4x4, số lượng 11 RoundKey và viết lại `bo_dem_pkcs7` theo vòng lặp tích lũy không thoát sớm nhằm giảm rò rỉ Padding Oracle; trong `rsa.py`, chặn số mũ `e` chẵn hoặc `< 3`, bổ sung ngưỡng Wiener `3*d > isqrt(isqrt(n))`, siết `pkcs1_unpad` chống Bleichenbacher Oracle và xử lý đúng chuỗi rỗng.
2. Trong `ecdsa.py`, bổ sung kiểm tra điểm hợp lệ chuẩn SEC 1 v2 (`is_on_curve`, `n * G == O`), bỏ rút gọn `k %= self.n` trong `scalar_mult` để tránh hỏng phép kiểm tra thành viên nhóm con khi cofactor `h > 1`, và thêm tùy chọn chuẩn hóa chữ ký `low_s` theo BIP-62; trong `sha256.py`, ràng buộc miền `0 <= n < 32` cho `rotr`/`shr` và giới hạn độ dài thông điệp `< 2^64` bit theo FIPS 180-4.
3. Mở rộng bộ kiểm định lên 30/30 hạng mục, kiểm chứng chi tiết ví dụ tính tay SHA-256 trên chuỗi `"Trần Gia Thuận"` và `"TRAN GIA THUAN"` (kiểm tra ký tự dấu cách ASCII `0x20`, cộng modulo `2^32`, phần dư `% 448`) và đồng bộ hướng dẫn chụp ảnh minh chứng.
```

---

## Bước 6 (P16–P18) | 2026-11-28 16:04 – 2026-11-28 17:04

**File chỉnh sửa:** `PROJECT_REQUIREMENTS.md`, `tests/audit_is_project.py`, `algorithms/sha256.py`, `algorithms/aes128.py`, `algorithms/rsa.py`, `algorithms/ecdsa.py`, `docs/bao_cao_sha256.md`, `docs/bao_cao_aes128.md`, `docs/bao_cao_rsa.md`, `docs/bao_cao_ecdsa.md`, `README.md`, `.gitignore`

```text
Làm sạch lịch sử kho mã nguồn Git, tách công cụ kiểm thử độc lập và tái cấu trúc thư mục theo chuẩn dự án phần mềm (`commits ad2c5e6, b2c5110, 8356821, 829bf0e`):
1. Đưa `.agents/` và `.kilo/` vào `.gitignore`, dùng `git filter-branch` xóa sạch dấu vết thư mục nội bộ khỏi toàn bộ lịch sử commit trước khi đẩy lại lên `origin/main`.
2. Tách phần kiểm thử tự động thành script `audit_is_project.py` hoàn toàn độc lập để người chấm chỉ cần `git clone` và chạy 1 lệnh là kiểm chứng toàn bộ 30 hạng mục, đồng thời sửa lỗi giả định đường dẫn tuyệt đối theo máy cá nhân.
3. Quy hoạch lại cây thư mục dự án thành `algorithms/`, `tests/`, `docs/`, đưa đề bài chính thức vào `PROJECT_REQUIREMENTS.md`, và cập nhật toàn bộ tham chiếu tệp, câu lệnh chạy trong báo cáo cùng `README.md`.
```

---

## Bước 7 (P19–P20) | 2026-11-28 17:05 – 2026-11-28 17:32

**File chỉnh sửa:** `docs/bao_cao_sha256.md`, `docs/bao_cao_aes128.md`, `docs/bao_cao_rsa.md`, `docs/bao_cao_ecdsa.md`, `tests/audit_is_project.py`, `README.md`

```text
Chuyển ngữ đồng bộ hệ thống tài liệu kỹ thuật sang tiếng Anh học thuật và hoàn thiện trang chủ kho mã nguồn (`commit 76dbf14`):
1. Dịch toàn bộ 4 báo cáo trong `docs/` (`bao_cao_sha256.md`, `bao_cao_aes128.md`, `bao_cao_rsa.md`, `bao_cao_ecdsa.md`) sang tiếng Anh học thuật, bảo toàn nguyên vẹn toàn bộ số liệu tính tay, bảng benchmark, công thức toán học và liên kết mã nguồn.
2. Cập nhật logic kiểm tra tiêu đề 8 mục trong `tests/audit_is_project.py` chuyển từ mẫu `## Mục {i}.` sang `## Section {i}.` để bảo đảm đạt 30/30 hạng mục kiểm định sau khi dịch.
3. Viết lại hoàn chỉnh `README.md` gồm 9 phần rõ ràng, mô tả kiến trúc liên kết giữa `sha256.py` với `aes128.py`/`ecdsa.py`, bảng vector kiểm thử, kết quả thực nghiệm và bổ sung hướng dẫn chạy kèm cờ `-X utf8` trên Windows.
```

---

## Bước 8 (P21–P23) | 2026-11-28 17:35 – 2026-11-29 13:14

**File chỉnh sửa:** `algorithms/aes128.py`, `algorithms/ecdsa.py`, `docs/bao_cao_aes128.md`, `docs/bao_cao_ecdsa.md`, `docs/bao_cao_rsa.md`, `docs/TranGiaThuan_072206007183.docx`

```text
Hoàn thiện cơ chế import đa ngữ cảnh, đồng bộ hóa hoàn toàn báo cáo Word và rà soát chất lượng cuối cùng trước khi nộp (`commits 7cfc108, d886f91`):
1. Cập nhật cơ chế import `sha256` trong `algorithms/aes128.py` và `algorithms/ecdsa.py` hỗ trợ cả hai cách chạy trực tiếp hoặc theo package `algorithms.*` không dùng thư viện băm ngoài, đồng thời cập nhật neo dòng `#L` trong `docs/bao_cao_aes128.md` và `docs/bao_cao_ecdsa.md`.
2. Phát hiện và sửa lỗi đếm số nguyên tố lẻ nhỏ dưới 1000 từ `168` thành `167 small odd primes` trong `docs/bao_cao_rsa.md` (không tính số nguyên tố chẵn `2`), đồng thời rà lại định dạng cuối tệp `algorithms/ecdsa.py`.
3. Đồng bộ `docs/TranGiaThuan_072206007183.docx` theo đường dẫn mới (`algorithms/...`, `tests/audit_is_project.py`), lên danh sách các ảnh chụp màn hình Terminal sạch cần chụp lại và thực hiện kiểm tra XML Word 3 lớp (mục lục, đánh số trang, khoảng trắng, lỗi tràn bảng) trước khi bàn giao.
```
