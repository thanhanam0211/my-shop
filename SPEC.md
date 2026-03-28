# SPEC.md — Cửa Hàng Sản Phẩm Số

## 1. Concept & Vision

**Số Shop** — Cửa hàng trực tuyến chuyên bán tài khoản số như ChatGPT, Netflix, Spotify, Veo3, Disney+, YouTube và các khóa học trực tuyến. Giao diện sáng, hiện đại, thân thiện với người Việt. Trải nghiệm mua hàng nhanh chóng, thanh toán dễ dàng. Admin panel mạnh mẽ để quản lý toàn diện.

## 2. Design Language

### Aesthetic Direction
Phong cách **Clean Modern Vietnamese** — sáng, rộng rãi, thân thiện. Lấy cảm hứng từ các sàn thương mại điện tử lớn nhưng tối giản hơn. Thoáng, dễ đọc, nhấn mạnh vào sản phẩm.

### Color Palette
```
--color-primary:      #4F46E5   (Indigo chủ đạo - nút, link, nhấn mạnh)
--color-primary-light:#818CF8   (Indigo nhạt - hover)
--color-primary-dark: #3730A3   (Indigo đậm - active)
--color-secondary:    #F59E0B   (Amber - khuyến mãi, nổi bật)
--color-accent:       #10B981   (Emerald - thành công, đã bán)
--color-background:   #F8FAFC   (Slate-50 - nền chính)
--color-surface:      #FFFFFF   (White - card, panel)
--color-border:       #E2E8F0   (Slate-200 - viền)
--color-text:         #1E293B   (Slate-800 - text chính)
--color-text-muted:   #64748B  (Slate-500 - text phụ)
--color-danger:       #EF4444   (Red - lỗi, xóa)
```

### Typography
- **Headings**: `'Plus Jakarta Sans'`, sans-serif — hiện đại, rõ ràng
- **Body**: `'Plus Jakarta Sans'`, sans-serif — nhất quán
- **Mono**: `'JetBrains Mono'`, monospace — code, mã license
- Scale: 12/14/16/18/20/24/30/36/48px

### Spatial System
- Spacing: 4/8/12/16/24/32/48/64px
- Border radius: 6px (nhỏ), 10px (card), 16px (modal), 9999px (pill)
- Shadow: `0 1px 3px rgba(0,0,0,0.08), 0 1px 2px rgba(0,0,0,0.06)`
- Shadow hover: `0 10px 25px rgba(79,70,229,0.15), 0 4px 10px rgba(0,0,0,0.05)`

### Motion Philosophy
- Micro-interactions: 150ms ease-out cho hover
- Page transitions: 250ms ease
- Modal/Drawer: 300ms cubic-bezier(0.4, 0, 0.2, 1)
- Stagger animations cho danh sách: 50ms delay mỗi item

## 3. Layout & Structure

### Customer Store (`/`)
```
┌─────────────────────────────────────────────────┐
│  HEADER: Logo | Nav | Cart | Auth              │
├─────────────────────────────────────────────────┤
│  HERO: Banner khuyến mãi + search              │
├─────────────────────────────────────────────────┤
│  CATEGORY TABS: Tất cả | Tài khoản | Khóa học         │
├─────────────────────────────────────────────────┤
│  PRODUCT GRID: 4 columns (responsive)          │
│  - Card: Ảnh, Tên, Giá, Nút mua                │
├─────────────────────────────────────────────────┤
│  FOOTER: Liên hệ, Chính sách                   │
└─────────────────────────────────────────────────┘
```

### Product Detail (`/product/:id`)
- Modal full-width hoặc page riêng
- Hình ảnh sản phẩm lớn
- Mô tả chi tiết, giá gốc / giá sale
- Nút "Mua ngay" → checkout

### Cart (`/cart`)
- Danh sách sản phẩm đã chọn
- Tổng tiền, mã giảm giá
- Nút "Thanh toán"

### Checkout (`/checkout`)
- Form thông tin người mua
- Phương thức thanh toán (Chuyển khoản / Ví điện tử)
- Xác nhận đơn hàng

### Auth (`/login`, `/register`)
- Form đăng nhập / đăng ký đơn giản
- Validation real-time

### Admin Panel (`/admin`)
```
┌──────────────────────────────────────────────────┐
│  ADMIN SIDEBAR | HEADER                          │
├──────────────┬───────────────────────────────────┤
│  Dashboard   │  CONTENT AREA                    │
│  Sản phẩm    │  (Bảng / Form / Stats)           │
│  Đơn hàng    │                                   │
│  Người dùng  │                                   │
│  Cài đặt     │                                   │
└──────────────┴───────────────────────────────────┘
```

## 4. Features & Interactions

### Customer Features
- **Xem sản phẩm**: Grid, filter theo danh mục, sort theo giá/tên
- **Tìm kiếm**: Real-time search với debounce 300ms
- **Giỏ hàng**: Thêm/bớt/sửa số lượng, xóa sản phẩm
- **Thanh toán**: Chọn phương thức, nhập thông tin, xác nhận
- **Đăng ký/Đăng nhập**: Email + mật khẩu, JWT token

### Admin Features
- **Dashboard**: Thống kê tổng quan (doanh thu, đơn hàng, sản phẩm, người dùng)
- **Quản lý sản phẩm**: CRUD đầy đủ, upload ảnh, phân loại
- **Quản lý đơn hàng**: Trạng thái (chờ/xử lý/hoàn thành/hủy)
- **Quản lý người dùng**: Danh sách, vai trò (user/admin), trạng thái

### Interactions
- **Hover card**: Scale 1.02, shadow tăng, transition 150ms
- **Nút bấm**: Scale 0.97 khi active
- **Toast notification**: Slide in từ trên phải, auto-dismiss 3s
- **Loading state**: Skeleton placeholder cho card
- **Empty state**: Icon + message + action button
- **Form validation**: Real-time, error message bên dưới field

## 5. Component Inventory

### ProductCard
- Default: Ảnh, tên, giá gốc (gạch ngang) + giá sale, badge "Hot"/"Sale"
- Hover: Shadow tăng, nút "Thêm vào giỏ" hiện ra
- Out of stock: Opacity 0.6, nút disabled

### Button
- Primary: Nền indigo, chữ trắng, hover indigo-light
- Secondary: Nền trắng, viền indigo
- Danger: Nền đỏ, chữ trắng
- Ghost: Không nền, chỉ text
- States: loading (spinner), disabled (opacity 0.5)

### Input
- Default: Border slate, focus ring indigo
- Error: Border đỏ, helper text
- Success: Border xanh, check icon

### Modal
- Overlay backdrop-blur
- Animate: scale + opacity từ 0.95 → 1
- Close: X button + click outside + Escape key

### Sidebar (Admin)
- Fixed left, 240px width
- Active item: Nền indigo nhạt, text indigo
- Collapse trên mobile → hamburger menu

### Toast
- Success: Border-left emerald
- Error: Border-left red
- Info: Border-left indigo
- Auto-dismiss: 3 giây

## 6. Technical Approach

### Stack
- **Frontend**: React 18 + Vite, React Router v6
- **Styling**: Tailwind CSS v3
- **State**: React Context + useReducer (cart, auth)
- **Icons**: Lucide React
- **Backend**: Node.js + Express
- **Database**: JSON file (mock DB cho đơn giản)
- **Auth**: JWT token (stored in localStorage)
- **Payment**: Mock payment gateway (simulate VNPay/MoMo flow)

### API Design

**Auth**
- `POST /api/auth/register` — { email, password, name } → { user, token }
- `POST /api/auth/login` — { email, password } → { user, token }
- `GET /api/auth/me` — (auth) → { user }

**Products**
- `GET /api/products` — ?category, ?search, ?sort → [products]
- `GET /api/products/:id` → product
- `POST /api/products` — (admin) { name, price, category, description, image, stock } → product
- `PUT /api/products/:id` — (admin) { ...updates } → product
- `DELETE /api/products/:id` — (admin) → { success }

**Orders**
- `POST /api/orders` — { items, total, customer, paymentMethod } → order
- `GET /api/orders` — (admin) → [orders]
- `PUT /api/orders/:id/status` — (admin) { status } → order

**Users**
- `GET /api/users` — (admin) → [users]
- `PUT /api/users/:id/role` — (admin) { role } → user

### Data Models

**User**
```json
{ "id": "uuid", "email": "string", "name": "string", "password": "hashed", "role": "user|admin", "createdAt": "ISO" }
```

**Product**
```json
{ "id": "uuid", "name": "string", "price": "number", "originalPrice": "number", "category": "string", "description": "string", "image": "string", "stock": "number", "sold": "number", "createdAt": "ISO" }
```

**Order**
```json
{ "id": "uuid", "userId": "string|null", "items": [{ "productId": "string", "name": "string", "price": "number", "quantity": "number" }], "total": "number", "customer": { "name": "string", "email": "string", "phone": "string" }, "paymentMethod": "string", "status": "pending|processing|completed|cancelled", "createdAt": "ISO" }
```

### File Structure
```
/workspace/
├── SPEC.md
├── README.md
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── index.html
├── server/
│   ├── package.json
│   ├── index.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── products.js
│   │   ├── orders.js
│   │   └── users.js
│   ├── middleware/
│   │   └── auth.js
│   └── data/
│       ├── products.json
│       ├── users.json
│       └── orders.json
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── index.css
    ├── components/
    │   ├── layout/
    │   │   ├── Header.jsx
    │   │   ├── Footer.jsx
    │   │   └── Sidebar.jsx
    │   ├── ui/
    │   │   ├── Button.jsx
    │   │   ├── Input.jsx
    │   │   ├── Modal.jsx
    │   │   ├── Toast.jsx
    │   │   ├── Badge.jsx
    │   │   └── Skeleton.jsx
    │   ├── ProductCard.jsx
    │   ├── ProductGrid.jsx
    │   ├── CartItem.jsx
    │   ├── CategoryTabs.jsx
    │   └── SearchBar.jsx
    ├── pages/
    │   ├── Home.jsx
    │   ├── ProductDetail.jsx
    │   ├── Cart.jsx
    │   ├── Checkout.jsx
    │   ├── Login.jsx
    │   ├── Register.jsx
    │   ├── Orders.jsx
    │   └── admin/
    │       ├── Dashboard.jsx
    │       ├── AdminProducts.jsx
    │       ├── AdminOrders.jsx
    │       └── AdminUsers.jsx
    ├── context/
    │   ├── AuthContext.jsx
    │   ├── CartContext.jsx
    │   └── ToastContext.jsx
    └── utils/
        └── api.js
```
