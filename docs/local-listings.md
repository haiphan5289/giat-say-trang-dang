# Local Listings — Thông tin chuẩn & việc còn lại

> Tạo 2026-09-29. Mọi nơi (Google, Bing, Apple, Facebook, Zalo, website) phải ghi **giống hệt** bảng dưới.

## Thông tin chuẩn (NAP)

| Mục | Giá trị |
|---|---|
| Tên | **Giặt sấy Gò Vấp** (tên trên Google Business — website dùng "Giặt Sấy 24h Gò Vấp" + `alternateName`) |
| Địa chỉ | Số 1 Đường Số 8, Phường Thông Tây Hội, TP. Hồ Chí Minh |
| Địa chỉ (Apple/Bing dạng EN) | 1 Street No. 8, Thông Tây Hội, Thong Tay Hoi, Ho Chi Minh City, Vietnam |
| SĐT | 0938 432 178 (+84938432178) |
| Website | https://www.giatsay24hgovap.com |
| Giờ mở cửa | **09:00 – 20:00, Thứ 2 → Chủ nhật** |
| Danh mục | Laundry service / Dry Cleaning and Laundry Service |
| Tọa độ | 10.8370625, 106.6645925 |

## Trạng thái từng nơi

| Nơi | Link quản lý | Trạng thái (29/9) |
|---|---|---|
| Google Business Profile | https://business.google.com | ✅ Verified — nguồn gốc, Bing tự sync theo |
| Bing Places | https://www.bingplaces.com | ✅ Import từ Google, đã xác minh, chờ publish 7–12 ngày, sync hàng tuần |
| Apple Business | https://business.apple.com | 🟡 Đang claim địa điểm "Giặt sấy Gò Vấp" (account freelancerios0502@gmail.com) |
| Facebook page | https://www.facebook.com/profile.php?id=61551799042694 | 🟡 (9/10) Đã có link website + SĐT đúng; 16 followers; bài gần nhất 19/6. Cần sửa địa chỉ "kế bên số 1, đường số 8…" → khớp NAP, kiểm tra giờ mở cửa 09:00–20:00 |
| Zalo OA | — | ⬜ Chưa thêm link website |

## ⏳ Việc cần làm lại SAU KHI SỬA DNS (website vào được)

Apple báo *"The website has a domain that cannot be resolved"* vì DNS Mắt Bão đang sập → tạm để trống. Khi web chạy lại:

1. **Apple Business → Brands → Brand Profiles → Giặt sấy Gò Vấp → Brand Website:** `https://www.giatsay24hgovap.com`
2. **Apple Business → Brands → Locations → Giặt sấy Gò Vấp → Website:** kiểm tra còn `https://www.giatsay24hgovap.com/` không (nếu đã xoá thì điền lại)
3. **Apple Business → Locations → Hours:** sửa từ "T2–T6 09:00–17:00, T7–CN đóng" → **09:00–20:00 cả tuần** (nếu chưa sửa được trong lúc claim)
3b. **Apple Business → xác minh tổ chức (Verify Now / bước 4 khi claim):** cần 2 phương thức, không có gọi điện/SMS. Chọn:
   - Method 1: **Domain Validation** — Apple cho 1 TXT record → thêm vào Vercel → Domains → giatsay24hgovap.com → DNS Records
   - Method 2: **Utility Bill** (hoá đơn điện/nước/internet ghi địa chỉ Số 1 Đường Số 8) hoặc **Lease or Property Agreement**
   - (Business ID / Business Licence / Tax Document: chưa có — cần đăng ký hộ kinh doanh)
4. **Search Console:** Request Indexing ~10 URL/ngày (5 trang dịch vụ → 6 trang phường → blog), gửi lại `sitemap.xml` — 🟡 đã gửi 21/44 URL, xem mục "Search Console — Request Indexing" bên dưới
5. **Facebook / Zalo OA:** thêm link website vào phần giới thiệu

## Search Console — Request Indexing (ghi nhận 2026-10-09)

Website đã vào lại được (nameserver vẫn ở Mắt Bão). Đã gửi Request Indexing **21/44 URL** trong sitemap:

- ✅ 5 trang dịch vụ: `/giat-say-go-vap`, `/giat-giay-go-vap`, `/giat-chan-men-go-vap`, `/giat-ui-tan-noi-go-vap`, `/giat-gau-bong-go-vap`
- ✅ 6 trang phường: `thong-tay-hoi`, `phuong-go-vap`, `hanh-thong`, `an-nhon`, `an-hoi-dong`, `an-hoi-tay`
- ✅ `/tin-tuc` + 9 bài blog: `gia-giat-say-theo-kg-go-vap-2026`, `giat-do-mua-mua-o-chung-cu-khong-co-ban-cong`, `gia-giat-chan-men-hien-nay-o-go-vap`, `giat-ui-tan-noi-go-vap`, `giat-ui-tan-noi-co-dat-hon-tu-giat-khong`, `bao-lau-nen-giat-chan-men-mot-lan`, `giay-trang-bi-o-vang-phai-lam-sao`, `tai-sao-quan-ao-van-co-mui-sau-khi-giat`, `bao-lau-nen-giat-gau-bong-mot-lan`

Không gửi lại các URL trên (gửi lặp không nhanh hơn). Còn lại 23 URL — kiểm tra URL trước, chỉ gửi nếu báo "URL không nằm trên Google":

- [x] Trang chủ `https://www.giatsay24hgovap.com` — đã có trên Google (kiểm tra 2026-10-26, đoạn trích đánh giá hợp lệ), không cần gửi
- 2026-10-26: Search Console báo 22 bài blog bên dưới ở trạng thái "Đã phát hiện thấy – hiện chưa được lập chỉ mục" (Google chưa thu thập lần nào) → gửi tay ~8 bài/ngày
- ✅ 2026-10-26 đã gửi 7 bài: `co-nen-giat-giay-bang-may-giat-khong`, `cach-xu-ly-chan-bi-moc`, `khu-mui-chan-mua-mua`, `cach-phoi-do-mua-mua-nhanh-kho`, `dau-hieu-chan-men-can-thay-moi`, `cach-khu-mui-hoi-giay-the-thao`, `quy-trinh-dong-goi-do-sau-khi-giat-ui-tan-noi` — còn 15 bài
- [ ] 22 bài blog `/tin-tuc/…`: `bi-quyet-giat-quan-ao-ben-mau`, `tai-sao-can-giat-chan-men-dinh-ky`, `dich-vu-giat-say-theo-yeu-cau`, `co-nen-giat-giay-bang-may-giat-khong`, `cach-phan-loai-quan-ao-truoc-khi-giat`, `khu-mui-chan-mua-mua`, `cach-xu-ly-chan-bi-moc`, `giat-chan-long-cuu-dung-cach`, `cach-bao-quan-giay-sau-khi-giat`, `cach-phoi-do-mua-mua-nhanh-kho`, `y-nghia-ky-hieu-giat-tren-nhan-quan-ao`, `quan-ao-bi-phai-mau-khi-giat`, `cach-ve-sinh-gau-bong-tai-nha-an-toan-cho-be`, `chan-ga-goi-nem-nen-giat-cung-luc-hay-rieng`, `dau-hieu-chan-men-can-thay-moi`, `cach-khu-mui-hoi-giay-the-thao`, `ve-sinh-giay-da-dung-cach-khong-can-giat-nuoc`, `dong-phuc-hoc-sinh-giat-sao-cho-trang-ben`, `giat-do-the-thao-do-tap-gym-dung-cach`, `cach-giat-khan-tam-khong-bi-cung`, `rut-ngan-thoi-gian-giat-do-cuoi-tuan`, `quy-trinh-dong-goi-do-sau-khi-giat-ui-tan-noi`
- [x] `sitemap.xml` — đã gửi 3/9/2026, Google đọc lần cuối 5/10/2026, Thành công, 44 trang (kiểm tra 2026-10-26). Không cần gửi lại trừ khi thêm trang mới
- [ ] Sau 3–7 ngày: xem **Lập chỉ mục → Trang**, trang nào "Đã thu thập dữ liệu – hiện chưa lập chỉ mục" thì cần sửa nội dung

## Apple Business — tạm gác (2026-10-02)

- Đang ở Step 4 of 4 (Verify), cần 2 phương thức.
- ✅ Method 1 Domain Validation: đã thêm TXT `apple-domain-verification=oxrPnDyPRyidcVwp` ở Mắt Bão (host `@`). **Khi chuyển nameserver sang Vercel phải chép bản ghi này sang.**
- ⛔ Method 2: hoá đơn điện và hợp đồng thuê đều ghi địa chỉ cũ **32/16 Thống Nhất**, không khớp "Số 1 Đường Số 8".
- Cách gỡ khi quay lại: thử nộp hợp đồng thuê kèm ghi chú đổi số nhà; nếu bị từ chối thì cập nhật địa chỉ với EVNHCMC, xin giấy chứng nhận số nhà ở UBND phường, hoặc ký phụ lục hợp đồng thuê.
- Còn phải sửa giờ Chủ nhật trên Apple: đang "Closed" → 09:00–20:00.
- Không đổi địa chỉ trên Apple về địa chỉ cũ (phải khớp Google Business).

## DNS (đang xử lý)

- Registrar: Mắt Bão (xem `docs/domain-setup.md`)
- Vấn đề: `ns1/ns2.matbao.com` không phản hồi → domain không truy cập được
- Hướng xử lý: đổi nameserver sang `ns1.vercel-dns.com`, `ns2.vercel-dns.com`
- ⚠️ Trước khi đổi: chụp tab **Bản ghi DNS** ở Mắt Bão để chép TXT `google-site-verification` (+ MX nếu có) sang Vercel
