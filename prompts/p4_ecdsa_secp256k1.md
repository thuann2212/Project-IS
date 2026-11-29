# Lịch sử Prompt cho ECDSA `secp256k1` (`algorithms/ecdsa.py` & `docs/bao_cao_ecdsa.md`)

Tài liệu tổng hợp toàn bộ quá trình prompting xây dựng hệ chữ ký số đường cong Elliptic **ECDSA trên đường cong `secp256k1`** (theo quy tắc chữ số cuối MSSV `3 mod 4 = 3`), mô phỏng tấn công lặp nonce $k$, sửa sai sót học thuật và gia cố kiểm tra nhóm con chuẩn SEC 1 v2 / BIP-62.

---

## Bước 1 (P01) | 2026-11-21 22:09 – 2026-11-21 22:22

**File tạo ra:** `algorithms/ecdsa.py`, `docs/bao_cao_ecdsa.md`, `README.md`

```text
Áp dụng đúng quy định MSSV `072206007183` (chữ số cuối `3 mod 4 = 3`), cài đặt hoàn chỉnh hệ chữ ký số ECDSA trên đường cong `secp256k1` bằng Python thuần và biên tập báo cáo 8 mục (`commit eeabdb5`):
1. Xây dựng cấu trúc `Point` (kèm điểm vô cực `INFINITY_POINT`) và lớp `EllipticCurve` cài đặt đầy đủ phép toán nhóm Abel theo dạng Weierstrass rút gọn ($y^2 \equiv x^3 + ax + b \pmod p$): kiểm tra điểm thuộc đường cong, điểm đối, cộng điểm dây cung, nhân đôi điểm tiếp tuyến và nhân vô hướng `scalar_mult` (Double-and-Add).
2. Tích hợp `bam_sha256_bytes` từ `sha256.py` trong `hash_message_to_int`, cài đặt quy trình sinh khóa, ký số `sign_message`, xác minh `verify_signature` và hàm `attack_nonce_reuse` minh họa khôi phục khóa riêng $d$ khi tái sử dụng nonce $k$ trên hai thông điệp khác nhau.
3. Định nghĩa đường cong nhỏ $E(\mathbb{F}_{17})$ để đối chiếu ví dụ tính tay, đo hiệu năng ký/xác minh trên `SECP256K1`, hoàn thiện `bao_cao_ecdsa.md` đủ 8 mục và cập nhật `README.md`.
```

---

## Bước 2 (P02) | 2026-11-23 22:43 – 2026-11-23 23:05

**File chỉnh sửa:** `algorithms/ecdsa.py`, `tests/audit_is_project.py`

```text
Loại bỏ hoàn toàn nhánh nhập thư viện băm dự phòng của Python để tuân thủ tuyệt đối quy định không sử dụng `hashlib` (`commit d0280f3`):
1. Trong `ecdsa.py`, xóa bỏ khối `except ImportError: import hashlib` và thay bằng import trực tiếp từ module `sha256.py` tự cài đặt từ nguyên lý gốc.
2. Đưa `ecdsa.py` vào phạm vi quét AST tự động của bộ kiểm định `audit_is_project.py` nhằm bảo đảm không còn dấu vết `hashlib` ở bất kỳ nhánh điều kiện nào.
```

---

## Bước 3 (P03) | 2026-11-24 21:40 – 2026-11-26 10:58

**File chỉnh sửa:** `docs/bao_cao_ecdsa.md`, `docs/TranGiaThuan_072206007183.docx`

```text
Rà soát và hiệu chỉnh các lỗi tính toán cùng các nhận định kỹ thuật chưa chính xác trong báo cáo ECDSA dựa trên kiểm toán chỉ đọc:
1. Kiểm tra lại ví dụ tính tay trên đường cong hữu hạn nhỏ $E(\mathbb{F}_{17})$: sửa tọa độ điểm kết quả từ $R = (16, 13)$ về đúng giá trị toán học $R = (16, 4)$ trong cả báo cáo Markdown lẫn tài liệu Word `docs/TranGiaThuan_072206007183.docx`.
2. Xóa bỏ các mô tả không có trong mã nguồn thực tế của `ecdsa.py` (như khẳng định sử dụng nonce tất định RFC 6979 hay thuật toán nhân đa điểm Straus's multi-exponentiation).
3. Kiểm tra và giải trình đầy đủ toàn bộ các import thư viện chuẩn đang dùng trong `ecdsa.py` (`secrets`, `math`, `time`, `dataclasses`, `typing` cùng module `sha256`).
```

---

## Bước 4 (P04) | 2026-11-27 12:10 – 2026-11-27 12:39

**File chỉnh sửa:** `algorithms/ecdsa.py`, `docs/bao_cao_ecdsa.md`, `tests/audit_is_project.py`

```text
Gia cố điều kiện biên hình học, kiểm tra thành viên nhóm con và chống uốn dẻo chữ ký cho `ecdsa.py` qua kiểm toán phản biện đợt 2 (`commit 1efce1b`):
1. Bổ sung `Point.__post_init__` kiểm tra tính nhất quán của `(x, y)` và loại bỏ kiểu `bool`; trong `EllipticCurve.__init__`, kiểm tra `p > 3`, `n > 1`, `h >= 1` và xác minh `n * G == O`; cập nhật `is_on_curve` yêu cầu tọa độ chuẩn tắc `0 <= x < p` và `0 <= y < p` đúng chuẩn SEC 1 v2.
2. Trong `scalar_mult`, xóa bỏ bước rút gọn `k %= self.n` để phép kiểm tra thành viên nhóm con (`n * Q == O`) khi cofactor `h > 1` hoạt động chính xác thay vì bị triệt tiêu về `0 * Q`; đồng thời cập nhật kiểm tra `curve.h != 1` trong `verify_signature` và thêm tùy chọn chuẩn hóa `low_s` (BIP-62) vào `sign_message`.
3. Ràng buộc kiểu số nguyên (`not isinstance(..., bool)`) và miền `[1, n - 1]` cho `private_key`, `k_custom` và các tham số của `attack_nonce_reuse` (kèm `(s1 - s2) % curve.n != 0`), bổ sung ca kiểm thử cofactor `h > 1` và `low_s` trong `audit_is_project.py`.
```

---

## Bước 5 (P05) | 2026-11-28 16:55 – 2026-11-29 09:59

**File chỉnh sửa:** `algorithms/ecdsa.py`, `docs/bao_cao_ecdsa.md`

```text
Quy hoạch thư mục dự án, dịch báo cáo ECDSA sang tiếng Anh học thuật và hoàn thiện cơ chế import `sha256` (`commits 8356821, 76dbf14, 7cfc108, d886f91`):
1. Di chuyển mã nguồn về `algorithms/ecdsa.py` và báo cáo về `docs/bao_cao_ecdsa.md`, dịch báo cáo sang tiếng Anh (`## Section 1.`..`## Section 8.`) giữ nguyên toàn bộ phép tính tay $E(\mathbb{F}_{17})$, kịch bản tấn công lặp nonce $k$ và benchmark `secp256k1`.
2. Thêm khối `try/except ImportError` cho phép nhập `bam_sha256_bytes` từ `sha256` hoặc `algorithms.sha256` tùy ngữ cảnh chạy mà vẫn tuyệt đối không dùng `hashlib`, cập nhật lại các neo dòng `#L` trong `docs/bao_cao_ecdsa.md` và chuẩn hóa ký tự xuống dòng cuối tệp `algorithms/ecdsa.py`.
```
