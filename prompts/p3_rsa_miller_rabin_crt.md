# Lịch sử Prompt cho RSA (`algorithms/rsa.py` & `docs/bao_cao_rsa.md`)

Tài liệu ghi lại toàn bộ các bước prompting cài đặt hệ mật bất đối xứng **RSA kèm tăng tốc CRT** (theo quy tắc chữ số cuối MSSV `3 mod 3 = 0`), kiểm chứng ví dụ số nhỏ, sửa lỗi miền chọn cơ số Miller–Rabin và gia cố chống tấn công Wiener / Bleichenbacher Padding Oracle.

---

## Bước 1 (P01) | 2026-11-21 22:00 – 22:09

**File tạo ra:** `algorithms/rsa.py`, `docs/bao_cao_rsa.md`, `README.md`

```text
Áp dụng đúng quy định MSSV `072206007183` (chữ số cuối `3 mod 3 = 0`), thiết kế và cài đặt hoàn chỉnh hệ mật khóa công khai RSA kèm tăng tốc CRT bằng Python thuần (`commit a8481d2`):
1. Cài đặt toàn bộ các thuật toán nền tảng từ nguyên lý gốc: `pow_mod` (bình phương và nhân nhị phân), `extended_gcd` (Euclid mở rộng), `mod_inverse`, kiểm thử tính nguyên tố xác suất `is_prime_miller_rabin` 40 vòng kèm bảng sàng các số nguyên tố lẻ nhỏ dưới 1000, và sinh cặp khóa an toàn bằng `secrets`.
2. Cài đặt chuẩn đệm `pkcs1_pad` / `pkcs1_unpad` (PKCS#1 v1.5), chia khối mã hóa chuỗi UTF-8 tiếng Việt `encrypt_text` / `decrypt_text`, và cài đặt hai chế độ giải mã trong `rsa_decrypt_int`: lũy thừa chuẩn $(c^d \bmod n)$ và tăng tốc Định lý Thặng dư Trung Hoa theo công thức Garner (`use_crt=True`).
3. Chạy hàm kiểm chứng ví dụ tính tay số nhỏ `verify_hand_calculation_example` ($p = 61, q = 53, e = 17$, thông điệp $m = 65$ cho ký tự `'A'`), thực nghiệm benchmark trên khóa `512/1024/2048-bit`, rồi hoàn thiện `bao_cao_rsa.md` đủ 8 mục học thuật và cập nhật `README.md`.
```

---

## Bước 2 (P02) | 2026-11-24 21:00 – 21:38

**File chỉnh sửa:** `algorithms/rsa.py`

```text
Áp dụng các bản vá logic phát hiện qua đợt kiểm toán chỉ đọc lần 1 đối với quá trình sinh khóa và đóng gói khối RSA (`commit 80f5792`):
1. Trong `is_prime_miller_rabin`, sửa cận ngẫu nhiên cơ số $a$ từ `secrets.randbelow(n - 4) + 2` thành `secrets.randbelow(n - 3) + 2` để lấy trọn vẹn khoảng $[2, n - 2]$.
2. Trong `generate_keypair`, dùng `half_bits = key_size // 2` và `other_bits = key_size - half_bits`, đồng thời bổ sung kiểm tra `if n.bit_length() != key_size: continue` để bảo đảm mô-đun $n = p \cdot q$ luôn đúng số bit yêu cầu.
3. Trong `encrypt_text` và `decrypt_text` ở chế độ raw chunking (`use_padding=False`), đổi giới hạn khối xuống `max_chunk = mod_len - 3` và đóng gói cố định theo cấu trúc `b'\x00' + chunk_len.to_bytes(2, "big") + chunk + bytes(max_chunk - chunk_len)` nhằm bảo đảm luôn có $m < n$ và khôi phục chính xác byte đầu.
```

---

## Bước 3 (P03) | 2026-11-27 12:10 – 2026-11-27 12:39

**File chỉnh sửa:** `algorithms/rsa.py`, `docs/bao_cao_rsa.md`, `tests/audit_is_project.py`

```text
Thực hiện gia cố bảo mật chuyên sâu và vá toàn bộ điều kiện biên cho `rsa.py` theo kiểm toán phản biện đợt 2 (`commit 1efce1b`):
1. Trong `generate_keypair`, chặn số mũ công khai chẵn hoặc `< 3` (`e < 3 or e % 2 == 0`), giới hạn `e < 2^(key_size - 2)`, ép `1 < e < phi` và kiểm tra cận an toàn chống tấn công Wiener (`3 * d > math.isqrt(math.isqrt(n))` cho khóa từ 64-bit trở lên).
2. Viết lại `pkcs1_unpad` (RFC 8017 Mục 7.2.2) quét trọn vẹn khối đến `target_len` không thoát sớm với biến tích lũy `bad` và ném một `ValueError` thống nhất nhằm giảm rò rỉ Bleichenbacher Padding Oracle; bổ sung xử lý đúng chuỗi rỗng `""` trong `encrypt_text` và kiểm tra byte `0x00` đệm đuôi của raw chunking trong `decrypt_text`.
3. Chuẩn hóa thông báo tiếng Việt có dấu, cập nhật ghi chú tốc độ CRT thực nghiệm (`~3.0x - 4.0x`) và bổ sung các ca kiểm thử biên (`e` chẵn, chuỗi rỗng, raw chunk hỏng) trong `audit_is_project.py` cùng phần giải thích trong `bao_cao_rsa.md`.
```

---

## Bước 4 (P04) | 2026-11-28 16:55 – 2026-11-29 09:59

**File chỉnh sửa:** `algorithms/rsa.py`, `docs/bao_cao_rsa.md`

```text
Tái cấu trúc đường dẫn tệp, chuyển ngữ báo cáo RSA sang tiếng Anh học thuật và đính chính số liệu bảng sàng số nguyên tố (`commits 8356821, 76dbf14, d886f91`):
1. Di chuyển mã nguồn về `algorithms/rsa.py` và báo cáo về `docs/bao_cao_rsa.md`, sau đó dịch toàn bộ báo cáo sang tiếng Anh (`## Section 1.`..`## Section 8.`) bảo toàn ví dụ $p = 61, q = 53, e = 17$ và bảng benchmark.
2. Kiểm tra lại số lượng phần tử trong bảng sàng các số nguyên tố lẻ nhỏ hơn 1000 của `algorithms/rsa.py`: phát hiện báo cáo đang ghi nhầm là `168` (gồm cả số chẵn `2`) và sửa chính xác lại thành `167 small odd primes` trong `docs/bao_cao_rsa.md`.
```
