<div align="center">

# ☕ Coffee Landing Page

**Trang giới thiệu quán cà phê — HTML & CSS thuần**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

</div>

---

## 📝 Giới thiệu

Một landing page một trang (one-page) cho thương hiệu cà phê giả định **"Coffee By Nimbid"**, xây dựng bằng **HTML và CSS thuần** (không JavaScript, không framework). Dự án phù hợp để luyện tập layout với Flexbox, phối màu theo theme, và dựng các section thường gặp trong một trang landing: hero banner, giới thiệu, sản phẩm, footer.

> Nội dung văn bản hiện tại (phần "Our Story", "About Us", "Contact Us", "Opening Hours"...) đang dùng **Lorem Ipsum** làm placeholder — phù hợp để demo bố cục, cần thay bằng nội dung thực tế trước khi dùng cho mục đích thật.

## 🖼️ Các phần trong trang

- **Navbar** — logo "Nimbids_are_Nimbides" và menu Home / About / Menu / Contact.
- **Hero section** — ảnh nền full màn hình, tiêu đề lớn theo font *Playfair Display SC*, nút "Shop Now".
- **Our Story** — ảnh tròn/vuông kèm đoạn giới thiệu và nút "Learn More".
- **Coffee showcase** — section giới thiệu trải nghiệm thưởng thức cà phê kèm hình ảnh minh hoạ.
- **Products** — 3 thẻ sản phẩm (card) dạng "Mocha" với danh sách thành phần (Espresso, Chocolate, Steamed Milk) và icon hình tròn nổi phía trên card.
- **Footer** — 3 cột thông tin: About Us, Contact Us, Opening Hours, kèm dòng copyright.

## 🌟 Đặc điểm thiết kế

- 🎨 Theme tối (nền `#100e0f`) kết hợp màu vàng nâu cà phê (`#deab5f`) làm điểm nhấn.
- ✍️ Font tiêu đề **Playfair Display SC** (Google Fonts) cho phong cách sang trọng, cổ điển.
- 📐 Layout dùng **Flexbox** cho toàn bộ các section (nav, hero, story, products, footer).
- 🖼️ Card sản phẩm có icon hình ảnh đặt nổi (absolute position) phía trên khung viền.

## 🔧 Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| HTML5 | Cấu trúc nội dung trang (`index.html`) |
| CSS3 (Flexbox, CSS Variables) | Toàn bộ giao diện, màu sắc, bố cục (`style.css`) |
| Google Fonts | Font chữ *Playfair Display SC* cho tiêu đề |

> Dự án không dùng JavaScript, build tool hay package manager — chỉ cần mở file HTML là xem được ngay.

## 🚀 Cách sử dụng

```bash
# 1. Clone dự án
git clone https://github.com/vohuynhdatpy/coffee.git
cd coffee

# 2. Mở trực tiếp file index.html trên trình duyệt
```

Hoặc dùng tiện ích **Live Server** (VS Code extension) để có tính năng tự tải lại khi sửa code.

## 📂 Cấu trúc thư mục

```
coffee/
├── index.html        # Toàn bộ cấu trúc nội dung trang
├── style.css         # Style cho tất cả section
├── image/            # Ảnh nền, ảnh sản phẩm, icon
│   ├── pexels-nao-triponez-129207.jpg   # Ảnh nền hero
│   ├── cf2.jpeg / cf2.jpg               # Ảnh section "Our Story" & showcase
│   ├── img1.jpg, img2.jpg, img3.jpg     # Icon 3 thẻ sản phẩm
│   └── ...                              # Ảnh dự phòng/tham khảo khác
└── README.md
```

## ⚠️ Hạn chế hiện tại

- Nội dung văn bản còn là Lorem Ipsum, chưa có nội dung thật về quán/sản phẩm.
- Các liên kết menu (Home, About, Menu, Contact) và nút ("Shop Now", "Learn More") đang là anchor `#`, **chưa được gắn chức năng hoặc điều hướng**.
- Chưa có media query — giao diện chưa được tối ưu cho màn hình điện thoại/tablet.
- 3 thẻ sản phẩm hiện đều dùng tên "Mocha" giống nhau, cần cập nhật riêng cho từng loại cà phê.

## 📚 Hướng phát triển tiếp theo

- [ ] Thay nội dung Lorem Ipsum bằng thông tin thật của quán (giới thiệu, địa chỉ, giờ mở cửa...).
- [ ] Gắn chức năng cho nav menu (cuộn mượt tới từng section) và các nút CTA.
- [ ] Đa dạng hoá 3 thẻ sản phẩm với tên, mô tả, hình ảnh riêng biệt.
- [ ] Thêm responsive design bằng media query cho mobile/tablet.
- [ ] Thêm form liên hệ hoặc tích hợp đặt hàng đơn giản.

## 👤 Tác giả

**Võ Huỳnh Đạt**

🔗 [github.com/vohuynhdatpy](https://github.com/vohuynhdatpy)

---

<div align="center">

Nếu thấy dự án hữu ích, hãy cho một ⭐ trên GitHub nhé!

</div>
