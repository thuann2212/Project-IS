# Lịch sử Prompt cho AES-128 (`algorithms/aes128.py` & `docs/bao_cao_aes128.md`)

Tài liệu tổng hợp lịch sử prompting xây dựng thuật toán mã hóa khối **AES-128** trên trường hữu hạn $GF(2^8)$, cơ chế trích xuất khóa liên kết từ `sha256.py`, chỉnh sửa ví dụ tính tay PKCS#7 và gia cố chống Padding Oracle.

---

## Bước 1 (P01) | 2026-11-21 21:35 – 2026-11-21 21:49

**File tạo ra:** `algorithms/aes128.py`, `docs/bao_cao_aes128.md`

```text
Cài đặt thuật toán mã hóa khối đối xứng AES-128 hoàn toàn từ nguyên lý gốc bằng Python thuần và biên tập báo cáo 8 mục tương ứng (`commit b4086cf`):
1. Cài đặt toán học trên trường Galois $GF(2^8)$ với đa thức tối giản $x^8 + x^4 + x^3 + x + 1$ (`0x11B`), sinh S-Box và InvS-Box đại số từ nghịch đảo nhân và biến đổi affine (không hardcode mù), sau đó cài đặt đủ 4 phép biến đổi vòng (`SubBytes`, `ShiftRows`, `MixColumns`, `AddRoundKey`), mở rộng khóa 44 từ 32-bit, đệm PKCS#7 cùng hai chế độ ECB và CBC.
2. Nhập trực tiếp `bam_sha256_bytes` từ module `sha256.py` tự viết để băm họ tên sinh viên `"Trần Gia Thuận"` lấy 16 byte đầu làm khóa AES-128 và 16 byte sau làm vector khởi tạo IV cho chế độ CBC.
3. Đối chiếu chuẩn NIST FIPS 197 (Appendix B), truy vết chi tiết Vòng 0–1 để khớp ví dụ tính tay và hoàn thành `bao_cao_aes128.md` đủ 8 mục học thuật.
```

---

## Bước 2 (P02) | 2026-11-22 12:29 – 2026-11-23 23:05

**File chỉnh sửa:** `algorithms/aes128.py`, `docs/bao_cao_aes128.md`

```text
Khắc phục lỗi ghép thừa chữ số cuối MSSV vào chuỗi khóa và chuẩn hóa ví dụ tính tay PKCS#7 trong cả mã nguồn lẫn báo cáo (`commit d0280f3`):
1. Kiểm tra lại hàm `main()` và `lay_khoa_va_iv_sinh_vien`: phát hiện trước đó đã chèn thừa `'3'` thành `'Tran Gia Thuan 3'` (16 byte); yêu cầu sửa lại chỉ băm chính xác họ tên `"Trần Gia Thuận"` (18 byte UTF-8) để sinh khóa 128-bit và IV 128-bit.
2. Đổi dữ liệu đầu vào phần truy vết Vòng 0 và Vòng 1 sang chuỗi `"Tran Gia Thuan"` (14 byte ASCII) rồi gọi `dem_pkcs7(..., 16)` để đệm 2 byte `0x02 0x02` thành khối 16 byte, giúp minh họa luôn cơ chế PKCS#7 ngay trong ví dụ tính tay.
3. Cập nhật toàn bộ ma trận trạng thái và giá trị đầu ra qua Vòng 0–1 trong `bao_cao_aes128.md` cho khớp chính xác tuyệt đối với kết quả chạy thực tế của `aes128.py`.
```

---

## Bước 3 (P03) | 2026-11-24 21:00 – 2026-11-24 21:38

**File chỉnh sửa:** `algorithms/aes128.py`

```text
Áp dụng bản vá từ kết quả kiểm toán bảo mật đợt 1 đối với chế độ giải mã khối (`commit 80f5792`):
1. Trong `giai_ma_aes128_ecb(ban_ma, khoa_16_byte)`, bổ sung bước kiểm tra `len(ban_ma) == 0 or (len(ban_ma) % 16 != 0)` và ném `ValueError` trước khi giải mã từng khối.
2. Bảo đảm mọi bản mã bị cắt xén không nguyên khối 16 byte đều bị từ chối ngay từ đầu thay vì giải mã dở dang rồi mới lỗi ở bước gỡ đệm.
```

---

## Bước 4 (P04) | 2026-11-27 12:10 – 2026-11-27 12:39

**File chỉnh sửa:** `algorithms/aes128.py`, `docs/bao_cao_aes128.md`, `tests/audit_is_project.py`

```text
Gia cố toàn diện các hàm lõi AES-128 và cơ chế gỡ đệm PKCS#7 theo phản biện bảo mật đợt 2 (`commit 1efce1b`):
1. Thêm kiểm tra kiểu `bytes`/`bytearray`/`memoryview` và đúng 16 byte tại `bytes_sang_state`, `mo_rong_khoa_aes128`; kiểm tra kích thước ma trận `4x4` tại `state_sang_bytes` và đủ 11 khóa vòng tại `ma_hoa_khoi_16byte`, `giai_ma_khoi_16byte`.
2. Trong `dem_pkcs7`, kiểm tra kiểu dữ liệu đầu vào và ràng buộc kích thước khối `[1, 255]`; viết lại `bo_dem_pkcs7` dùng vòng lặp quét trọn vẹn khối cuối cùng để tích lũy cờ lỗi (không thoát sớm khi kiểm tra từng byte đệm) và ném một thông báo `ValueError` đồng nhất nhằm giảm thiểu rò rỉ kênh kề Padding Oracle.
3. Cập nhật các ca kiểm thử biên độ dài bản mã và sai đệm PKCS#7 trong `audit_is_project.py` và đồng bộ giải thích mã nguồn trong báo cáo.
```

---

## Bước 5 (P05) | 2026-11-28 16:55 – 2026-11-28 18:12

**File chỉnh sửa:** `algorithms/aes128.py`, `docs/bao_cao_aes128.md`

```text
Tổ chức lại thư mục, dịch báo cáo sang tiếng Anh học thuật và hoàn thiện khả năng import đa ngữ cảnh (`commits 8356821, 76dbf14, 7cfc108`):
1. Di chuyển mã nguồn về `algorithms/aes128.py` và báo cáo về `docs/bao_cao_aes128.md`, chuyển ngữ báo cáo sang tiếng Anh (`## Section 1.`..`## Section 8.`) giữ nguyên toàn bộ phép tính tay Vòng 0–1 trên `"Tran Gia Thuan"` + PKCS#7 `0x02 0x02`.
2. Bổ sung cơ chế import linh hoạt `sha256.py` trong `algorithms/aes128.py` (`from sha256 import bam_sha256_bytes` kèm `try/except ImportError` sang `from algorithms.sha256 import bam_sha256_bytes`, không dùng bất kỳ fallback `hashlib` nào) và cập nhật lại số dòng tham chiếu `#L` trong `docs/bao_cao_aes128.md`.
```
