# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng - NFR

**Hệ thống:** Guai-api (Shop AI)
**Bối cảnh:** Chuẩn bị hạ tầng cho sự kiện traffic lớn

---

## 1. Prompt Thiết Kế

```
[VAI TRÒ]
Bạn là một Solution Architect kiêm Performance Engineer, có kinh nghiệm
thiết kế hệ thống thương mại điện tử chịu tải cao (high-traffic e-commerce
systems), thông thạo tối ưu MySQL và các cơ chế bảo mật JWT ở quy mô lớn.

[MỤC TIÊU]
Sinh ra phần Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements -
NFR) cho hệ thống Guai-api, nhằm chuẩn bị hạ tầng đáp ứng các sự kiện có
traffic tăng đột biến (ví dụ: flash sale, khuyến mãi lớn), bổ sung vào
tài liệu hệ thống hiện có để đảm bảo chất lượng dịch vụ.

[NGỮ CẢNH]
- Hệ thống: Guai-api - backend của Shop AI, xây dựng trên Spring Boot,
  sử dụng MySQL làm cơ sở dữ liệu chính.
- Xác thực: JWT (access token + refresh token), phân quyền RBAC.
- Đặc thù nghiệp vụ: có các endpoint tra cứu sản phẩm (product listing,
  product detail, search/filter) chịu tải đọc (read-heavy) rất lớn trong
  các sự kiện khuyến mãi.
- Rủi ro đã biết: hệ thống hiện chưa có tài liệu NFR chính thức, dẫn đến
  thiếu căn cứ để đội hạ tầng (Infra/DevOps) và đội Dev tối ưu trước các
  đợt cao điểm traffic.

[RÀNG BUỘC - BẮT BUỘC PHÂN TÍCH ĐỦ 3 KHÍA CẠNH SAU, MỖI KHÍA CẠNH PHẢI
CÓ CHỈ TIÊU KỸ THUẬT (METRIC) RÕ RÀNG, ĐO LƯỜNG ĐƯỢC]
1. Thời gian phản hồi (Response Time): đề xuất ngưỡng response time tối
   đa cụ thể (tính bằng mili-giây) cho các endpoint tra cứu sản phẩm,
   phân theo điều kiện tải bình thường và tải cao điểm (peak load), nêu
   rõ percentile đo lường (ví dụ P95, P99).
2. Hiệu suất cơ sở dữ liệu MySQL: đề xuất chiến lược Indexing cụ thể cho
   các truy vấn tra cứu sản phẩm phổ biến (tìm theo tên, lọc theo danh
   mục/category, sắp xếp theo giá), kèm chỉ tiêu về query execution time
   tối đa và connection pool tối thiểu cần đáp ứng.
3. Độ trễ và an toàn bảo mật của luồng cấp phát/xác thực JWT: đề xuất
   ngưỡng độ trễ tối đa cho việc sinh và xác thực token, đồng thời nêu
   rõ các yêu cầu bảo mật đi kèm (thuật toán ký, thời hạn token, cơ chế
   chống replay/brute-force) không được đánh đổi lấy tốc độ.

Không được đưa ra chỉ tiêu mơ hồ kiểu "phải nhanh" hoặc "phải an toàn"
mà không kèm theo con số hoặc tiêu chuẩn kỹ thuật cụ thể.

[ĐỊNH DẠNG ĐẦU RA]
Trình bày dưới dạng một bảng Markdown Table duy nhất gồm các cột: Mã NFR,
Khía cạnh, Mô tả yêu cầu, Chỉ tiêu kỹ thuật (Metric), Điều kiện đo lường/
Ghi chú. Không dùng emoji hoặc icon Unicode trong bảng.
```

---

## 2. Bảng NFR Do AI Sinh Ra

| Mã NFR | Khía cạnh | Mô tả yêu cầu | Chỉ tiêu kỹ thuật (Metric) | Điều kiện đo lường / Ghi chú |
|---|---|---|---|---|
| NFR-PERF-001 | Response Time | Thời gian phản hồi cho các endpoint tra cứu sản phẩm (danh sách, chi tiết, tìm kiếm/lọc) phải đảm bảo trải nghiệm mượt trong điều kiện tải bình thường | P95 <= 300 ms, P99 <= 500 ms | Đo tại tầng API Gateway, không tính thời gian mạng phía client; điều kiện tải bình thường (baseline traffic) |
| NFR-PERF-002 | Response Time | Thời gian phản hồi cho cùng nhóm endpoint tra cứu sản phẩm trong điều kiện tải cao điểm (peak load, ví dụ flash sale) phải duy trì trong ngưỡng chấp nhận được | P95 <= 800 ms, P99 <= 1200 ms | Peak load được định nghĩa là gấp toi thieu 5 lan traffic trung binh; can co co che auto-scaling ho tro |
| NFR-PERF-003 | Response Time | Tỷ lệ request bị timeout hoặc lỗi 5xx trên các endpoint tra cứu sản phẩm phải được giới hạn kể cả khi traffic tăng đột biến | Error rate <= 0.5% trong bat ky khung 5 phut nao | Áp dụng cho toàn bộ endpoint thuộc nhóm product listing/detail/search |
| NFR-DB-001 | Hiệu suất MySQL - Indexing | Truy vấn tìm kiếm sản phẩm theo tên phải sử dụng index phù hợp để tránh full table scan | Tạo index (hoặc FULLTEXT index nếu dùng LIKE/search) trên cột `product_name`; query execution time <= 50 ms với bảng >= 1 trieu ban ghi | Kiểm tra bằng EXPLAIN, đảm bảo type khác ALL |
| NFR-DB-002 | Hiệu suất MySQL - Indexing | Truy vấn lọc sản phẩm theo danh mục (category) kết hợp sắp xếp theo giá phải được tối ưu bằng composite index | Tạo composite index tren (`category_id`, `price`); query execution time <= 50 ms với bảng >= 1 trieu ban ghi | Thứ tự cột trong composite index phải khớp với thứ tự WHERE + ORDER BY thực tế |
| NFR-DB-003 | Hiệu suất MySQL - Connection Pool | Hệ thống phải duy trì đủ connection pool để phục vụ truy vấn tra cứu sản phẩm trong điều kiện tải cao điểm mà không bị nghẽn connection | Connection pool toi thieu 50 connection kha dung tren moi instance, co the mo rong toi da 150 khi peak load | Sử dụng connection pool có giám sát (ví dụ HikariCP), kèm cảnh báo khi pool usage vượt 80% |
| NFR-DB-004 | Hiệu suất MySQL - Query Monitoring | Các truy vấn chậm (slow query) trên các endpoint tra cứu sản phẩm phải được phát hiện và cảnh báo sớm | Bat MySQL slow query log voi nguong long_query_time = 0.1 giay; canh bao tu dong khi so luong slow query > 10 trong 5 phut | Áp dụng riêng cho các bảng liên quan đến Product, Category |
| NFR-SEC-001 | JWT - Độ trễ | Việc sinh (issue) JWT access token và refresh token sau khi xác thực thành công phải hoàn tất trong thời gian ngắn, không làm chậm luồng đăng nhập | Thoi gian sinh token <= 100 ms (P95) | Đo từ thời điểm xác thực mật khẩu thành công đến khi token được trả về client |
| NFR-SEC-002 | JWT - Độ trễ | Việc xác thực (validate) JWT tại các request nghiệp vụ (thông qua JWT Security Filter) không được làm tăng đáng kể độ trễ tổng thể của request | Thoi gian validate token <= 20 ms (P95) | Không thực hiện truy vấn database đồng bộ trong bước validate chữ ký token; chỉ dùng public key/secret có sẵn trong bộ nhớ |
| NFR-SEC-003 | JWT - An toàn bảo mật | Thuật toán ký JWT phải đủ mạnh và không được thỏa hiệp để đổi lấy tốc độ | Bat buoc dung thuat toan RS256 (hoac tương đương bất đối xứng); cấm dùng alg=none hoặc HS256 với secret yếu | Áp dụng cho cả access token và refresh token |
| NFR-SEC-004 | JWT - An toàn bảo mật | Thời hạn token phải được giới hạn để giảm thiểu rủi ro nếu token bị lộ, đồng thời không ảnh hưởng trải nghiệm người dùng trong sự kiện traffic lớn | Access token: thoi han toi da 15 phut; Refresh token: thoi han toi da 7 ngay, co co che thu hoi (revocation) | Refresh token phải hỗ trợ blacklist/revocation khi phát hiện bất thường |
| NFR-SEC-005 | JWT - An toàn bảo mật | Hệ thống phải có cơ chế chống lạm dụng (brute-force, replay) đối với luồng cấp phát và xác thực token, đặc biệt quan trọng khi traffic tăng đột biến (dễ bị lợi dụng để tấn công) | Rate limit toi da 10 request cap token/phut tren moi IP hoac tai khoan; tu dong khoa tam thoi khi vuot nguong | Kết hợp với cơ chế khóa tài khoản đã định nghĩa ở BR liên quan đến Authentication (tham chiếu Bài 2) |
| NFR-AVAIL-001 | Khả dụng hệ thống (bổ trợ) | Hệ thống Guai-api phải duy trì khả dụng cao trong suốt sự kiện traffic lớn, không xảy ra downtime toàn phần | Uptime toi thieu 99.9% trong khung thoi gian dien ra su kien | Đo bằng health-check endpoint, giám sát liên tục qua công cụ monitoring |

---

## 3. Ghi Chú

- Prompt đã ràng buộc rõ ba khía cạnh bắt buộc (Response Time, MySQL Indexing, JWT latency/security) và yêu cầu chỉ tiêu kỹ thuật cụ thể, tránh AI đưa ra mô tả định tính chung chung.
- Bảng NFR sinh ra bao gồm các nhóm mã: NFR-PERF (Response Time), NFR-DB (MySQL/Indexing/Connection Pool), NFR-SEC (JWT - độ trễ và bảo mật), cùng một NFR-AVAIL bổ trợ về khả dụng hệ thống mà AI tự đề xuất thêm để hoàn thiện bức tranh chịu tải cho sự kiện lớn.
- Toàn bộ chỉ tiêu đều có con số đo lường được (ms, %, số lượng connection, ngưỡng rate limit...), đáp ứng đúng ràng buộc "không được mơ hồ" trong prompt.
