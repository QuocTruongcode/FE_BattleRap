# Số liệu vận hành - Battle Score

Thư mục này chứa ảnh chụp màn hình số liệu thực tế của sản phẩm [battlerap.id.vn](https://battlerap.id.vn), dùng để kiểm chứng các con số trong CV.

- **Ngày chụp:** 08/12/2026
- **Khoảng thời gian số liệu:** 30 ngày gần nhất (khoảng 08/11 - 08/12/2026), trừ khi ghi chú khác
- **Nguồn:** Cloudflare Dashboard (Analytics, R2) và trang quản trị của chính ứng dụng

---

## Tóm tắt

| Chỉ số | Giá trị | Ảnh |
|---|---|---|
| Người dùng đăng ký | 212 | `04` |
| Dung lượng lưu trữ trên R2 | 42,23 GB | `03` |
| Dữ liệu phân phối qua Cloudflare (30 ngày) | 19,8 GB | `01` |
| Tỷ lệ lỗi server (5xx) | 0,32% (250 / 78,11k request) | `01` |
| Origin response time (p50 / p95) | 142 ms / 681 ms | `02` |

---

## Chi tiết từng ảnh

### 01 - Cloudflare Analytics: Requests
![Cloudflare Requests](01-cloudflare-requests-2026-12-08.png)

Tab Requests của domain `battlerap.id.vn`, khung "Last 30 days".

- **Total data transfer: 19,8 GB.** Là dung lượng Cloudflare gửi ra cho người truy cập (chủ yếu là segment video HLS), tính cả traffic từ bot và các request không phải video. Dung lượng tăng mạnh từ khoảng 01/12 do mình bắt đầu phân phối video qua Cloudflare từ thời điểm đó.
- **5xx error rate: 0,32%** (250 trên 78,11k request).
- **Lưu ý:** Số *Total requests* và *Total visits* **không phải số người dùng**. Một lượt xem video sinh ra hàng trăm request (mỗi segment HLS là một request), và các số này có thể gồm cả bot và crawler.

### 02 - Cloudflare Analytics: Performance
![Cloudflare Performance](02-cloudflare-performance-2026-12-08.png)

- **Origin response time:** p50 = 142 ms, p95 = 681 ms. Đây là thời gian server xử lý request, không phải thời gian tải trang của người dùng.
- **HTTP/3 và TLS 1.3** chiếm phần lớn traffic.

### 03 - Cloudflare R2: Bucket storage
![Cloudflare R2](03-r2-storage-2026-12-08.png)

- **Bucket size: 42,23 GB.** Là tổng dung lượng đang lưu trong bucket, gồm các video đã chuyển mã nhiều mức chất lượng, cắt segment HLS và mã hoá AES-128.
- Số *Class A/B Operations* chỉ tính trong khoảng 30/11 - 07/12.

### 04 - Trang quản trị: Số người dùng
![Số người dùng](04-admin-user-count-2026-12-08.png)

- **212 người dùng** trong trang quản lý người dùng của ứng dụng. Số này gồm cả tài khoản quản trị và tài khoản thử nghiệm của mình.
- Ảnh đã được cắt/che thông tin cá nhân của người dùng.

---

## Ghi chú

- Toàn bộ số liệu là ảnh chụp tại một thời điểm và sẽ thay đổi theo thời gian.
- Ảnh chỉ giữ các thông tin cần thiết để kiểm chứng, không chứa thông tin cá nhân của người dùng khác.