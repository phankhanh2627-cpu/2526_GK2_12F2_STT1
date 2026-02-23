# 🎮 MetaFV Store - Website Bán FV FC Mobile

## 📋 Thông Tin Dự Án

**Chủ Đề:** Website thương mại điện tử bán FC Points (FV) cho game EA Sports FC Mobile

**Tên Shop:** MetaFV Store

**Ngày Tạo:** Tháng 2 năm 2026

---

## 👥 Danh Sách Thành Viên

- **Thành viên 1:** Header + Banner
- **Thành viên 2:** Feature Section (4 ô đặc điểm)
- **Thành viên 3:** Product Section (8 sản phẩm chính)
- **Thành viên 4:** Small Banner + New Products + Newsletter
- **Thành viên 5:** Footer + CSS tối ưu

---

## 📊 Phân Công Chi Tiết

### 👤 Thành Viên 1: Header + Banner
**Nội dung:**
- Header có logo "MetaFV Store" với hiệu ứng glow
- Menu điều hướng: Trang chủ | Sản phẩm | Khuyến mãi | Liên hệ
- Menu có hover effect (đổi màu xanh neon + glow)
- Banner hero với tiêu đề lớn, mô tả, nút CTA "Mua Ngay"

**File liên quan:** `index.html` (lines 1-46), `style.css` (.header, .banner)

---

### 👤 Thành Viên 2: Feature Section
**Nội dung:**
- 4 ô feature:
  - ☁️ Nạp Nhanh 24/7
  - 🔐 Bảo Mật Cao
  - 💰 Giá Tốt Nhất
  - 🎁 Ưu Đãi Hàng Tuần
- Layout Grid 4 cột, căn giữa, có hover nổi lên

**File liên quan:** `index.html` (lines 47-72), `style.css` (.features, .feature-card)

---

### 👤 Thành Viên 3: Product Section (8 Sản Phẩm)
**Nội dung - Các gói FV:**
- 100 FV - 15.000₫
- 250 FV - 35.000₫
- 500 FV - 65.000₫
- 1000 FV - 120.000₫
- 1500 FV - 175.000₫
- 2000 FV - 230.000₫
- 3000 FV - 340.000₫
- 5000 FV - 550.000₫

**Yêu cầu:**
- 4 cột responsive
- Mỗi card có ảnh, tên, giá, nút mua
- Hover: nổi lên, đổi border sang xanh neon
- Ảnh placeholder: `assets/img/fv-100.jpg`, `fv-250.jpg`... v.v.

**File liên quan:** `index.html` (lines 73-131), `style.css` (.products, .product-card)

---

### 👤 Thành Viên 4: Small Banner + New Products + Newsletter
**Nội dung:**

**1. Small Banner (Flash Sale):**
- Dải ngang màu cam-đỏ
- Text: "⚡ FLASH SALE 10% - Tất cả gói FV hôm nay ⚡"
- Animation pulse nhẹ

**2. New Products (4 gói mới):**
- Combo 150FV + Thẻ Đặc Biệt - 45.000₫
- Combo 300FV + Skin Hiếm - 85.000₫
- Premium 600FV + Quà Tặng - 150.000₫
- VIP 1200FV + Bonus - 280.000₫
- Layout 4 cột, tương tự main products

**3. Newsletter:**
- Input email
- Button "Đăng Ký"
- Gradient background

**File liên quan:** `index.html` (lines 132-175), `style.css` (.small-banner, .new-products, .newsletter)

---

### 👤 Thành Viên 5: Footer + CSS Tối Ưu
**Nội dung:**
- Tên Shop: MetaFV Store
- Email: support@metafv.com
- Hotline: 0912 345 678
- Social: Facebook | Zalo | TikTok
- Copyright footer

**CSS:**
- Toàn bộ dùng class (không inline style)
- Hover của menu, button, card
- Padding/margin hài hòa
- Màu xác nhân: #0a0e27 (nền), #00ffc8 (xanh neon), #1a1f3a (card)
- Font: Arial toàn trang
- Responsive: 768px, 480px

**File liên quan:** `index.html` (lines 176-202), `style.css` (.footer + responsive)

---

## 📁 Cấu Trúc Thư Mục

```
2526_GK2_12F2_STT1/
├── index.html          (HTML chính)
├── style.css           (CSS ngoài)
├── README.md           (File này)
└── assets/
    └── img/            (Thư mục hình ảnh)
        ├── fv-100.jpg
        ├── fv-250.jpg
        ├── fv-500.jpg
        ├── fv-1000.jpg
        ├── fv-1500.jpg
        ├── fv-2000.jpg
        ├── fv-3000.jpg
        ├── fv-5000.jpg
        ├── fv-new-1.jpg
        ├── fv-new-2.jpg
        ├── fv-new-3.jpg
        └── fv-new-4.jpg
```

---

## 📸 Hướng Dẫn Thêm Hình Ảnh

**Nguồn hình ảnh khuyên:**
1. **Pixabay** (https://pixabay.com) - Miễn phí
2. **Unsplash** (https://unsplash.com) - Miễn phí
3. **Pexels** (https://pexels.com) - Miễn phí
4. **Football/Gaming images:** Tìm "football game", "fifa", "soccer game"

**Cách thêm:**
1. Tải ảnh về folder `assets/img/`
2. Đặt tên theo chuẩn: `fv-100.jpg`, `fv-250.jpg`... v.v.
3. Size tối thiểu: 300x300px
4. Format: JPG hoặc PNG

---

## ✅ Checklist Trước Khi Nộp

- [ ] Có đủ 8 sản phẩm chính
- [ ] Có 4 sản phẩm mới
- [ ] Có small banner flash sale 10%
- [ ] Có newsletter subscription
- [ ] Có footer đầy đủ
- [ ] Có hover effect ít nhất 2 chỗ
- [ ] Có logo + tên shop
- [ ] Thư mục `assets/img/` tồn tại
- [ ] Không dùng inline style, chỉ class
- [ ] Responsive được kiểm tra (768px, 480px)
- [ ] Mở index.html trên trình duyệt chạy được
- [ ] README.md ghi đầy đủ

---

## 🎨 Quy Tắc Giao Diện

### Màu Sắc (Game Neon Style)
- **Nền chính:** `#0a0e27` (đen xanh đậm)
- **Nền phụ:** `#1a1f3a`, `#0f1228` (tối)
- **Accent:** `#00ffc8` (xanh neon sáng)
- **Text:** `#ffffff` (trắng), `#b0b0b0` (xám nhạt)
- **Banner:** Gradient cam-đỏ cho flash sale

### Font
- Font chính: **Arial** (hoặc tương tự sans-serif)
- Không dùng serif

### Khoảng Cách
- Padding sections: **80px 20px**
- Gap giữa cards: **25px - 30px**
- Margin logo/title: **20px - 50px**

### Animation
- Transition default: **0.3s ease**
- Hover button: scale hoặc translateY(-3px)
- Hover card: translateY(-10px)
- Banner text: pulse animation (xung)

---

## 🔥 Mẹo Để Được Điểm Cao

1. ✔ **Khoảng cách đều:** Tất cả section padding 80px nhất quán
2. ✔ **Card bo góc:** Dùng `border-radius: 12px`
3. ✔ **Hover mượt:** Tất cả hover dùng transition 0.3s
4. ✔ **Không copy 100%:** Thêm hiệu ứng glow cho text neon
5. ✔ **Ảnh liên quan:** Chọn ảnh về bóng đá/game FC
6. ✔ **Text rõ ràng:** Dùng emoji, tiêu đề dễ đọc
7. ✔ **Layout sạch:** Dùng Grid/Flex, không table

---

## 🚀 Cách Chạy Website

1. **Mở file:**
   - Chuột phải vào `index.html`
   - Select "Open with" → Browser (Chrome, Firefox, Edge...)

2. **Hoặc dùng Live Server (VS Code):**
   - Extension: Live Server
   - Right-click `index.html` → "Open with Live Server"

3. **Kiểm tra responsive:**
   - Bấm F12 (DevTools)
   - Chọn mobile view (iPhone 12, iPad...)

---

## 📞 Liên Hệ & Hỗ Trợ

Nếu có vấn đề:
- Kiểm tra tên file ảnh trong `index.html` khớp với folder `assets/img/`
- Kiểm tra đường dẫn CSS: `<link rel="stylesheet" href="style.css">`
- Kiểm tra viewport meta tag để responsive

---

**🏁 Chúc nhóm hoàn thành dự án thành công! ⚽🔥**
