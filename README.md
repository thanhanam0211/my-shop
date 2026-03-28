# Số Shop - Cửa Hàng Sản Phẩm Số

Cửa hàng trực tuyến bán sản phẩm số với giao diện sáng, thân thiện bằng tiếng Việt. Tích hợp thanh toán và admin panel để quản lý.

## Tính Năng

### Cửa Hàng (Người Mua)
- Xem và tìm kiếm sản phẩm theo danh mục
- Lọc và sắp xếp sản phẩm
- Giỏ hàng (thêm, sửa, xóa sản phẩm)
- Thanh toán với nhiều phương thức (Chuyển khoản, MoMo)
- Đăng ký / Đăng nhập tài khoản
- Xem lịch sử đơn hàng

### Admin Panel (Người Quản Lý)
- Dashboard với thống kê tổng quan
- Quản lý sản phẩm (CRUD đầy đủ)
- Quản lý đơn hàng (theo dõi và cập nhật trạng thái)
- Quản lý người dùng (phân vai trò admin/user)

## Công Nghệ Sử Dụng

### Frontend
- React 18 + Vite
- React Router v6
- Tailwind CSS v3
- Lucide React Icons

### Backend
- Node.js + Express
- JWT Authentication
- JSON File Database

## Cài Đặt

### 1. Cài đặt dependencies

```bash
# Cài đặt frontend
npm install

# Cài đặt backend
cd server && npm install
```

### 2. Khởi chạy ứng dụng

```bash
# Terminal 1: Chạy backend (port 3001)
cd server
npm start

# Terminal 2: Chạy frontend (port 5173)
npm run dev
```

### 3. Truy cập

- **Cửa hàng**: http://localhost:5173
- **Admin Panel**: http://localhost:5173/admin

## Tài Khoản Demo

Khi server khởi động lần đầu, bạn cần tạo tài khoản admin:

1. Truy cập http://localhost:5173/register
2. Đăng ký tài khoản mới
3. Sử dụng tool như Postman hoặc cURL để nâng cấp lên admin:

```bash
curl -X PUT http://localhost:3001/api/users/{userId}/role \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer {adminToken}" \
  -d '{"role":"admin"}'
```

Hoặc chỉnh sửa trực tiếp file `server/data/users.json` và thay đổi `"role":"user"` thành `"role":"admin"`.

## Danh Mục Sản Phẩm

- **Tài Khoản**: Netflix, Spotify, YouTube Premium...
- **Thẻ Game**: Garena, Liên Quân, FIFA...
- **Phần Mềm**: Kaspersky, Adobe, Microsoft...
- **Khóa Học**: Python, Marketing, Thiết kế đồ họa...

## API Endpoints

### Auth
- `POST /api/auth/register` - Đăng ký
- `POST /api/auth/login` - Đăng nhập
- `GET /api/auth/me` - Lấy thông tin user hiện tại

### Products
- `GET /api/products` - Danh sách sản phẩm
- `GET /api/products/:id` - Chi tiết sản phẩm
- `POST /api/products` - Thêm sản phẩm (admin)
- `PUT /api/products/:id` - Cập nhật sản phẩm (admin)
- `DELETE /api/products/:id` - Xóa sản phẩm (admin)

### Orders
- `POST /api/orders` - Tạo đơn hàng
- `GET /api/orders` - Danh sách đơn hàng (admin)
- `GET /api/orders/my` - Đơn hàng của tôi
- `PUT /api/orders/:id/status` - Cập nhật trạng thái (admin)

### Users
- `GET /api/users` - Danh sách người dùng (admin)
- `PUT /api/users/:id/role` - Cập nhật vai trò (admin)
- `GET /api/users/stats` - Thống kê (admin)

## Phương Thức Thanh Toán

Hiện tại hỗ trợ:
- **Chuyển khoản ngân hàng**: MB Bank, VietinBank, ACB
- **Ví MoMo**

## License

MIT
