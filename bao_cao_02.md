# Bài tập 2: Thiết kế REST API hệ thống mượn sách

## I. Mục tiêu
Thiết kế các endpoint RESTful cho chức năng quản lý Sách (Book) và Thẻ mượn (Loan).
- **Mỗi sách gồm:** id, title, author, year, quantity.
- **Mỗi thẻ mượn gồm:** id, bookId, borrowerName, borrowDate, returnDate.

## II. Yêu cầu

### Bảng thiết kế API

| Chức năng | Method | URL | Query params (nếu có) | Status thành công | Status lỗi (ví dụ) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Lấy danh sách sách (có phân trang & lọc theo tác giả) | **GET** | `/books` | `?page=1&limit=10&author=...` | 200 OK | 400 (sai tham số) |
| Thêm sách mới | **POST** | `/books` | | 201 Created | 400 (thiếu dữ liệu) |
| Cập nhật số lượng sách (chỉ 1 trường) | **PATCH** | `/books/{id}` | | 200 OK | 404 (không tìm thấy sách) |
| Xóa sách | **DELETE** | `/books/{id}` | | 204 No Content | 404 (không tìm thấy sách) |
| Lấy danh sách thẻ mượn của một sách (sub-resource) | **GET** | `/books/{id}/loans`| | 200 OK | 404 (không tìm thấy sách) |
| Tạo thẻ mượn mới | **POST** | `/loans` | | 201 Created | 400 (bookId không tồn tại) |
| Trả sách (cập nhật ngày trả) | **PATCH** | `/loans/{id}` | | 200 OK | 404 (không tìm thấy thẻ mượn)|
| Lấy thông tin chi tiết một cuốn sách | **GET** | `/books/{id}` | | 200 OK | 404 (không tìm thấy sách) |


