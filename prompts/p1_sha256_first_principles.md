# Lịch sử Prompt cho SHA-256 (`algorithms/sha256.py` & `docs/bao_cao_sha256.md`)

Tài liệu ghi lại các bước prompting thực tế dùng để thiết kế, cài đặt từ nguyên lý gốc, đối chiếu tính tay và gia cố điều kiện biên cho hàm băm **SHA-256** (FIPS 180-4) của đồ án.

---

## Bước 1 (P01) | 2026-11-21 20:42 – 20:47

**File tạo ra:** `docs/bao_cao_sha256.md`

```text
Đóng vai giảng viên và chuyên gia mật mã học hướng dẫn môn An toàn thông tin, xây dựng nền tảng lý thuyết chuẩn mực cho thuật toán băm SHA-256 (NIST FIPS 180-4) trước khi lập trình:
1. Trình bày 6 mục lý thuyết trọng tâm: lịch sử hình thành và phạm vi áp dụng; cấu trúc đệm thông điệp Merkle–Damgård (thêm bit `1`, đệm bit `0` đến đồng dư 448 mod 512, nối độ dài 64-bit Big-Endian) và hàm nén Davies–Meyer; cách dẫn xuất 8 giá trị băm khởi tạo $H^{(0)}$ và 64 hằng số vòng $K$ từ phần thập phân căn bậc hai và căn bậc ba của các số nguyên tố đầu tiên.
2. Trình bày chính xác 6 phép toán logic 32-bit ($\text{Ch}$, $\text{Maj}$, $\Sigma_0$, $\Sigma_1$, $\sigma_0$, $\sigma_1$), công thức mở rộng lịch trình thông điệp $W[0..63]$ và mã giả đầy đủ 64 vòng nén.
3. Thực hiện ví dụ tính tay minh họa từng bước cho chuỗi `"abc"` ở các vòng đầu tiên ($t = 0, 1$) để làm chuẩn đối chiếu cho bài cài đặt mã nguồn.
```

---

## Bước 2 (P02) | 2026-11-21 20:55 – 21:22

**File tạo ra:** `algorithms/sha256.py`, `docs/bao_cao_sha256.md`, `README.md`

```text
Từ nền tảng lý thuyết đã thống nhất, cài đặt hoàn chỉnh `sha256.py` bằng Python thuần và biên tập báo cáo 8 mục cho SHA-256 (`commits 370346c, e4fdfce, b1e9578`):
1. Cài đặt từ nguyên lý gốc toàn bộ phép toán bit trên từ 32-bit (`MASK_32`, `rotr`, `shr`), dẫn xuất hằng số từ số nguyên tố bằng số học nguyên (không phụ thuộc `hashlib` hay thư viện mật mã ngoài), cài đặt `dem_thong_diep`, `chia_khoi_512bit`, `nen_mot_khoi` và hàm giao diện `bam_sha256_bytes`.
2. Kiểm chứng ngay với các vector chuẩn FIPS 180-4 (`b""` và `b"abc"`), đồng thời thực hiện băm chuỗi họ tên UTF-8 `"Trần Gia Thuận"` (18 byte) để xuất digest 256-bit, khóa AES-128 (16 byte đầu) và IV CBC (16 byte sau) phục vụ liên kết chéo sang AES-128 và ECDSA.
3. Hoàn thiện báo cáo `bao_cao_sha256.md` đủ 8 mục theo quy định đồ án và khởi tạo `README.md` cùng kho lưu trữ GitHub `IS-TEXT-`.
```

---

## Bước 3 (P03) | 2026-11-24 21:40 – 2026-11-26 10:58

**File chỉnh sửa:** `docs/bao_cao_sha256.md`, `docs/TranGiaThuan_072206007183.docx`

```text
Thực hiện đối chiếu chéo ở chế độ chỉ đọc giữa `sha256.py` với phần báo cáo Markdown và báo cáo Word `docs/TranGiaThuan_072206007183.docx` nhằm loại bỏ sai lệch số liệu:
1. Sửa lại toán hạng phép xoay bit trung gian ở bảng `Table 3.1` trong phần tính tay SHA-256 cho nhất quán 100% với biến trạng thái trong hàm nén `nen_mot_khoi`.
2. Đồng bộ tên các hàm (`rotr`, `shr`, `dem_thong_diep`, `nen_mot_khoi`, `bam_sha256_bytes`) và giữ thống nhất duy nhất một bộ số liệu benchmark thực nghiệm giữa output chạy Python thực tế và tài liệu nộp.
```

---

## Bước 4 (P04) | 2026-11-27 12:10 – 2026-11-28 16:02

**File chỉnh sửa:** `algorithms/sha256.py`, `docs/bao_cao_sha256.md`, `tests/audit_is_project.py`

```text
Gia cố điều kiện biên và kiểu đầu vào trong `sha256.py`, đồng thời rà soát kỹ từng phép tính tay trước kỳ bảo vệ (`commit 1efce1b`):
1. Bổ sung ràng buộc `0 <= n < 32` cho `rotr(x, n)` và `shr(x, n)`; kiểm tra kiểu `bytes`/`bytearray`/`memoryview` và chặn độ dài thông điệp `>= 2^64` bit trong `dem_thong_diep` đúng chuẩn FIPS 180-4; ép kiểm tra khối 64 byte và vector trạng thái 8 từ 32-bit trong `chia_khoi_512bit` và `nen_mot_khoi`.
2. Bổ sung vector biên 448-bit đa khối `b"abcdbcdecdefdefgefghfghighijhijkijkljklmklmnlmnomnopnopq"` vào danh sách kiểm thử trong `main()` và bộ `audit_is_project.py`.
3. Kiểm tra lại toàn bộ phép tính tay SHA-256 theo từng bước trên chuỗi `"TRAN GIA THUAN"` và `"Trần Gia Thuận"` (đối chiếu byte dấu cách ASCII `0x20`, phần dư độ dài `% 448` và phép cộng modulo `2^32`).
```

---

## Bước 5 (P05) | 2026-11-28 16:55 – 2026-11-28 17:32

**File chỉnh sửa:** `algorithms/sha256.py`, `docs/bao_cao_sha256.md`

```text
Sắp xếp lại cấu trúc tệp và chuyển ngữ báo cáo SHA-256 sang tiếng Anh học thuật (`commits 8356821, 829bf0e, 76dbf14`):
1. Di chuyển mã nguồn về `algorithms/sha256.py` và báo cáo về `docs/bao_cao_sha256.md`, cập nhật đường dẫn và lệnh chạy `python -X utf8 algorithms/sha256.py`.
2. Dịch toàn bộ nội dung `docs/bao_cao_sha256.md` sang tiếng Anh học thuật với cấu trúc tiêu đề `## Section 1.` đến `## Section 8.`, bảo toàn nguyên vẹn công thức ARX, bảng tính tay $t = 0, 1$ trên `"abc"` và kết quả thực nghiệm.
```
