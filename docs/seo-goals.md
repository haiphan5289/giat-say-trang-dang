# SEO Goals — Giặt Sấy 24h Gò Vấp

## Mục tiêu cuối cùng

> Traffic chỉ là chỉ số phụ. Doanh thu mới là mục tiêu.

- Tăng số cuộc gọi từ Google Search & Maps
- Tăng tin nhắn Zalo từ khách mới
- Tăng đơn hàng tự nhiên (organic), không tốn tiền quảng cáo
- Xây dựng thương hiệu địa phương lâu dài tại Gò Vấp

---

## KPI 3 Tháng Đầu

| Hạng mục | Mục tiêu | Hiện tại |
|---|---|---|
| Landing Pages | 6 trang dịch vụ hoàn chỉnh | 5/6 ✅ (thiếu rèm cửa/giặt hấp, chưa có dịch vụ) + 6 trang phường ✅ |
| Blog | 20 bài (1000–2000 từ/bài) | 30/20 ✅ (2026-08-18) |
| Google Maps Reviews | 20+ reviews thật | 20 ✅ |
| Google Business Posts | 1–2 bài/tuần | 2 bài tuần 1 ✅ |
| PageSpeed Mobile | > 90 điểm | 94 ✅ production (LCP 2.2s, TBT 110ms, CLS 0 — 2026-10-09, Lighthouse CLI chạy máy local, chưa đối chiếu pagespeed.web.dev); trước khi sửa hero: 75 (LCP 5.7s, 2026-09-19) |
| PageSpeed Desktop | > 90 điểm | 98 ✅ production (LCP 1.0s — 2026-10-09, Lighthouse CLI); A11y / Best Practices / SEO đều 100 |

---

## Việc cần làm — Tuần này (cập nhật 2026-06-17)

- [x] Hoàn thiện Landing Page "Giặt Sấy Gò Vấp" ✅
- [x] Thêm Schema LocalBusiness + FAQ vào website ✅
- [x] Đăng 2 bài lên Google Business Profile (quần áo + giày) ✅
- [x] Xin review khách cũ → đạt 20 reviews ✅
- [x] Deploy lên Vercel (reviewCount: 20) ✅ — đã có trong code, đã push main
- [x] Thêm Negative Keywords vào Google Ads ✅ 2026-06-17 — 13 từ khóa (list "Giặt-sấy")
- [ ] Liên hệ Google Support — fix Map ad 404 (script: docs/google-ads-map-404-issue.md)
- [x] Xác minh Google Ads ✅ (user xác nhận 2026-10-26, trước hạn 22/10/2026)
- [x] Viết blog — 30 bài đã có trong `data/news.ts` ✅ 2026-08-18

---

## Landing Pages cần có (theo thứ tự ưu tiên)

- [x] Giặt Sấy Gò Vấp ✅
- [x] Giặt Chăn Mền Gò Vấp ✅
- [x] Giặt Giày Gò Vấp ✅
- [x] Giặt Sấy Giao Nhận Tận Nơi Gò Vấp ✅
- [x] Giặt Gấu Bông Gò Vấp ✅ (2026-08-18)
- [ ] Giặt Rèm Cửa Gò Vấp ⏸ chưa có dịch vụ thật
- [ ] Giặt Hấp Quần Áo Gò Vấp ⏸ chưa có dịch vụ thật

---

## Blog Topics (Content Cluster)

### Chăn mền
- [ ] Bao lâu nên giặt chăn mền một lần?
- [ ] Cách xử lý chăn bị mốc
- [ ] Giặt chăn lông cừu đúng cách
- [ ] Giá giặt chăn mền hiện nay ở Gò Vấp

### Giặt giày
- [ ] Giày trắng bị ố vàng phải làm sao?
- [ ] Có nên giặt giày bằng máy giặt không?
- [ ] Cách bảo quản giày sau khi giặt

### Chăm sóc quần áo
- [ ] Cách phân loại quần áo trước khi giặt
- [ ] Ý nghĩa ký hiệu giặt trên nhãn quần áo
- [ ] Tại sao quần áo vẫn có mùi sau khi giặt?

---

## Google Reviews — Nguyên tắc

**Nên:**
- Review thật từ khách thật
- 30–80 từ, mô tả dịch vụ cụ thể
- Có ảnh thật kèm theo

**Không nên:**
- Spam review hoặc nội dung giống nhau
- Tài khoản Google mới tạo hàng loạt

---

## Trạng thái hiện tại

- [x] Google Business Profile — verified
- [x] Website live — giatsay24hgovap.com
- [x] Schema LocalBusiness cơ bản
- [x] Google reviews — 20 reviews 5.0 ⭐ (cập nhật 2026-06-16)
- [x] Search Console verified — 2026-06-05
- [x] Sitemap submitted — 2026-06-05 (6 URLs, Status: Success)
- [x] Landing pages dịch vụ — 5 trang: /giat-say-go-vap, /giat-giay-go-vap, /giat-chan-men-go-vap, /giat-ui-tan-noi-go-vap, /giat-gau-bong-go-vap
- [x] 6 trang phường (2026-09-03 → 09-14): phuong-go-vap, hanh-thong, an-nhon, an-hoi-dong, an-hoi-tay, thong-tay-hoi
- [x] Giờ mở cửa đồng bộ 09:00–20:00 mỗi ngày (cả Chủ nhật, khớp Google Business) toàn project — 2026-09-29
- [x] Meta title + description cập nhật emoji + USP
- [x] Icon máy giặt — thay "GS" ở Header, Footer, Location
- [x] GTM + GA4 live — track click_hotline + click_zalo
- [x] Google Ads campaign chạy — PMax, 200k/ngày, 5km radius Gò Vấp
- [x] Google Business Posts — 2 bài tuần 1 (quần áo + giày), 2 bài tuần 2 (máy sấy + máy giặt) ✅ 2026-06-17
- [x] Deploy changes lên Vercel (reviewCount: 20) ✅ — đã push main 2026-06-17
- [ ] Negative Keywords trong Google Ads 🔴
- [ ] Liên hệ Google Support — Map ad 404 (script: docs/google-ads-map-404-issue.md)
- [x] Xác minh Google Ads ✅ 2026-10-26
- [x] Blog content — 30/20 bài ✅ 2026-08-18

# SEO Audit Notes — Giặt Sấy 24h Gò Vấp

**Ngày đánh giá:** 2026-06-05

Website:
https://www.giatsay24hgovap.com

---

# Đánh Giá Tổng Quan

## Điểm mạnh

### Technical SEO

- ✅ Sitemap.xml
- ✅ Robots.txt
- ✅ Canonical URLs
- ✅ FAQ Schema
- ✅ LocalBusiness Schema
- ✅ Next.js Static Pages
- ✅ Mobile CTA
- ✅ Dynamic Import
- ✅ Search Console Verified
- ✅ Sitemap Submitted

Đánh giá:

**9/10**

---

### Landing Pages

Đã có:

- ✅ /giat-say-go-vap
- ✅ /giat-giay-go-vap
- ✅ /giat-chan-men-go-vap
- ✅ /giat-ui-tan-noi-go-vap

Đánh giá:

**8/10**

---

### Conversion Optimization

Đã có:

- ✅ Hotline
- ✅ Zalo
- ✅ Sticky Mobile CTA
- ✅ Floating CTA
- ✅ Google Maps

Đánh giá:

**8.5/10**

---

# Các Vấn Đề SEO Quan Trọng

## Issue #1 — Content Authority Thấp

### Hiện trạng

Website hiện có:

- 4 Landing Pages
- 3 bài viết mẫu

Google chưa có đủ dữ liệu để xác định website là chuyên gia trong lĩnh vực giặt sấy.

---

### Hành động

Tạo tối thiểu:

- 20 bài blog

Mỗi bài:

- 1000–1500 từ
- Có internal link
- Tập trung vào nhu cầu thực tế của khách hàng

---

### Priority

⭐⭐⭐⭐⭐ Critical

---

## Issue #2 — Aggregate Rating Không Đồng Bộ

### Hiện trạng

JSON-LD:

```json
{
  "ratingValue": "4.9",
  "reviewCount": "500"
}
```

Trong khi:

Google Reviews thực tế:

- 11 reviews

---

### Rủi ro

Google có thể đánh giá dữ liệu không đáng tin cậy.

---

### Hành động

Một trong hai:

#### Option A

Xóa AggregateRating khỏi JSON-LD

#### Option B

Đồng bộ với dữ liệu thực tế

---

### Priority

⭐⭐⭐⭐⭐ Critical

---

## Issue #3 — Internal Linking Chưa Tối Ưu

### Hiện trạng

Landing Pages đang hoạt động tương đối độc lập.

---

### Hành động

#### Blog → Landing Page

Ví dụ:

Bài:
"Bao lâu nên giặt chăn mền một lần?"

Link:

/giat-chan-men-go-vap

---

Bài:
"Giày trắng bị ố vàng phải làm sao?"

Link:

/giat-giay-go-vap

---

#### Landing Page → Landing Page

Ví dụ:

Giặt Chăn Mền

→ Giặt Sấy Gò Vấp

→ Giặt Ủi Tận Nơi

---

#### Trang Chủ → Landing Pages

Link đến tất cả trang dịch vụ.

---

### Priority

⭐⭐⭐⭐⭐ Critical

---

# Backlog 7 Ngày Tới

## Priority 1 — Deploy Production

### Việc cần làm

- [ ] Deploy icon mới
- [ ] Deploy giờ mở cửa 08:00–20:00

Priority:

⭐⭐⭐⭐⭐

---

## Priority 2 — Landing Page Giặt Rèm Cửa

### URL

```text
/giat-rem-cua-go-vap
```

Keyword:

- giặt rèm cửa gò vấp
- giặt màn cửa gò vấp

Priority:

⭐⭐⭐⭐⭐

---

## Priority 3 — Landing Page Giặt Hấp

### URL

```text
/giat-hap-go-vap
```

Keyword:

- giặt hấp gò vấp
- giặt hấp quần áo gò vấp
- giặt hấp vest gò vấp

Priority:

⭐⭐⭐⭐⭐

---

## Priority 4 — Viết 5 Bài Blog Đầu Tiên

### Bài 1

Bao lâu nên giặt chăn mền một lần?

→ Link về:

/giat-chan-men-go-vap

---

### Bài 2

Giày trắng bị ố vàng phải làm sao?

→ Link về:

/giat-giay-go-vap

---

### Bài 3

Tại sao quần áo vẫn có mùi sau khi giặt?

→ Link về:

/giat-say-go-vap

---

### Bài 4

Có nên giặt giày bằng máy giặt không?

→ Link về:

/giat-giay-go-vap

---

### Bài 5

Cách bảo quản vest sau khi giặt hấp

→ Link về:

/giat-hap-go-vap

Priority:

⭐⭐⭐⭐⭐

---

## Priority 5 — Tăng Review Google Maps

### Hiện tại

- 11 Reviews

### Mục tiêu

- 20 Reviews

### Nguyên tắc

- Review thật
- 30–80 từ
- Có ảnh nếu có thể
- Nội dung khác nhau

Priority:

⭐⭐⭐⭐⭐

---

# Chưa Cần Làm Trong 60 Ngày Đầu

Không ưu tiên:

- ❌ Mua backlink
- ❌ PBN
- ❌ Guest Post
- ❌ Entity SEO
- ❌ Traffic user giả
- ❌ SEO diễn đàn

Lý do:

Website còn mới.

Hiệu quả cao nhất hiện tại đến từ:

- Content
- Internal Links
- Reviews
- Google Business Profile

---

# Đánh Giá SEO Hiện Tại

| Hạng mục | Điểm |
|----------|-------|
| Technical SEO | 9/10 |
| Landing Pages | 8/10 |
| Google Business | 7/10 |
| Reviews | 6/10 |
| Content Authority | 2/10 |
| Internal Linking | 4/10 |
| Backlinks | 0/10 |

---

# Kết Luận

Hiện tại website không thiếu kỹ thuật SEO.

Nút thắt lớn nhất là:

1. Content Authority
2. Internal Linking
3. Reviews
4. Thời gian để Google thu thập dữ liệu

Ưu tiên cao nhất trong tháng này:

- Hoàn thiện 2 landing pages còn thiếu
- Viết 5 bài blog đầu tiên
- Tăng từ 11 → 20 reviews
- Đồng bộ AggregateRating với dữ liệu thực tế
- Xây dựng hệ thống internal links giữa Homepage ↔ Landing Pages ↔ Blog