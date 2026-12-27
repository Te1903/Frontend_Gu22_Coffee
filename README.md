# GU22 Coffee – QR Ordering System

GU22 Coffee là dự án xây dựng hệ thống gọi món trực tuyến dành cho quán cà phê. Khách hàng có thể quét mã QR tại bàn để truy cập thực đơn, xem thông tin món ăn và thực hiện đặt món trực tiếp trên website.

Dự án tập trung vào việc đơn giản hóa quy trình gọi món, hạn chế thao tác thủ công và hỗ trợ nhân viên quản lý đơn hàng theo từng bàn.

## Giới thiệu

- **Tên dự án:** GU22 Coffee
- **Loại dự án:** Web Application
- **Lĩnh vực:** Coffee Shop Management / QR Ordering
- **Đối tượng sử dụng:** Khách hàng và nhân viên quán
- **Địa điểm áp dụng:** 701B–701C, phường An Khánh, quận Ninh Kiều, TP. Cần Thơ.

## Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| HTML5 | Xây dựng cấu trúc giao diện |
| CSS3 | Thiết kế và định dạng giao diện |
| JavaScript | Xử lý chức năng và tương tác |
| LocalStorage | Lưu trữ dữ liệu phía trình duyệt |
| QR Code | Truy cập thực đơn theo từng bàn |

## Chức năng chính

### 1. Customer – Khách hàng
- Truy cập thực đơn thông qua mã QR tại bàn.
- Hiển thị danh sách món ăn và thông tin giá.
- Phân loại món theo từng danh mục.
- Thêm món vào giỏ hàng và thực hiện đặt món.
- Xác định bàn thông qua tham số `table` trên URL.

### 2. Menu Management – Quản lý thực đơn
- Hiển thị danh sách món ăn.
- Phân loại sản phẩm.
- Quản lý thông tin món ăn được lưu trữ trên trình duyệt.

### 3. Table Management – Quản lý bàn
- Theo dõi thông tin bàn.
- Liên kết mã QR với từng bàn.
- Phân biệt đơn hàng theo vị trí bàn.

### 4. Order Management – Quản lý đơn hàng
- Tiếp nhận thông tin đơn hàng.
- Lưu trữ dữ liệu đơn hàng.
- Theo dõi thông tin món được khách hàng lựa chọn.

## Danh mục thực đơn

- Cà phê (Cafe)
- Trà (Tea)
- Trà sữa (Milk Tea)
- Nước ép (Juice)
- Bánh (Cake)
- Món no (Meals)
- Đồ ăn nhẹ (Snacks)

## Cấu trúc dự án

```text
GU22-Coffee/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   ├── images/
│   └── icons/
└── README.md
```

> Lưu ý: Đây là cấu trúc tham khảo để trình bày README. Hãy đối chiếu với thư mục thực tế của dự án trước khi sử dụng.

## Cách chạy dự án

1. Clone repository:

```bash
git clone https://github.com/Te1903/fe.git
```

2. Mở thư mục dự án bằng Visual Studio Code.
3. Cài đặt extension Live Server nếu chưa có.
4. Nhấn chuột phải vào file `index.html` và chọn **Open with Live Server**.
5. Truy cập website trên trình duyệt.

## Cơ chế hoạt động QR Code

Mỗi bàn được liên kết với một đường dẫn riêng thông qua tham số URL.

Ví dụ:

```text
http://localhost:5500/?table=01
http://localhost:5500/?table=02
http://localhost:5500/?table=03
```

Khi khách hàng truy cập, JavaScript đọc tham số `table` để xác định bàn và gắn thông tin bàn vào đơn hàng.

## Định hướng phát triển

- Xây dựng Backend và cơ sở dữ liệu tập trung.
- Tích hợp API để đồng bộ dữ liệu giữa các thiết bị.
- Hoàn thiện hệ thống quản lý đơn hàng.
- Phát triển giao diện quản trị dành cho nhân viên.
- Tích hợp thanh toán trực tuyến.
- Cải thiện khả năng bảo mật và quản lý người dùng.

## Tác giả

**Tuấn Em**

GitHub: [@Te1903](https://github.com/Te1903)

---

*GU22 Coffee – A QR-based ordering system for a better coffee shop experience.*
