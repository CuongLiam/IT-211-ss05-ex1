# Bài 1: Nguyên tắc cơ bản của REST

## 1. REST dùng danh từ số nhiều cho URL

Đúng. REST khuyến khích dùng danh từ số nhiều để biểu diễn tài nguyên, không dùng động từ.

### Ví dụ đúng

* `GET /students`
* `POST /products`

### Ví dụ sai

* `GET /getStudents`
* `POST /createProduct`

---

## 2. Ví dụ đúng và sai cho API quản lý sinh viên

### 2 ví dụ đúng

* `GET /students`
* `DELETE /students/1`

### 2 ví dụ sai

* `GET /getAllStudents`
* `POST /createStudent`

---

## 3. Các phương thức HTTP

| Method | Mục đích chính            | Có body không? (thường) |
| ------ | ------------------------- | ----------------------- |
| GET    | Lấy dữ liệu               | Không                   |
| POST   | Tạo mới dữ liệu           | Có                      |
| PUT    | Cập nhật toàn bộ dữ liệu  | Có                      |
| PATCH  | Cập nhật một phần dữ liệu | Có                      |
| DELETE | Xóa dữ liệu               | Không                   |

---

## 4. Phân biệt PUT và PATCH

Sản phẩm ban đầu:

```json
{
  "id": 1,
  "name": "Bút bi",
  "price": 5000
}
```

### PUT

Request:

```http
PUT /products/1
```

Body:

```json
{
  "name": "Bút mực"
}
```

Kết quả:

```json
{
  "id": 1,
  "name": "Bút mực",
  "price": null
}
```

PUT yêu cầu gửi đầy đủ dữ liệu. Nếu thiếu trường thì có thể bị ghi đè thành null hoặc giá trị mặc định.

---

### PATCH

Request:

```http
PATCH /products/1
```

Body:

```json
{
  "name": "Bút mực"
}
```

Kết quả:

```json
{
  "id": 1,
  "name": "Bút mực",
  "price": 5000
}
```

PATCH chỉ cập nhật các trường được gửi lên, các trường khác giữ nguyên.

---

## 5. HTTP Status Codes

| Mã  | Ý nghĩa                                         | Tình huống ví dụ                       |
| --- | ----------------------------------------------- | -------------------------------------- |
| 200 | OK - Thành công                                 | GET lấy danh sách sinh viên thành công |
| 201 | Created - Tạo mới thành công                    | POST thêm sinh viên mới                |
| 204 | No Content - Thành công nhưng không trả dữ liệu | DELETE xóa sinh viên thành công        |
| 400 | Bad Request - Request không hợp lệ              | Thiếu dữ liệu khi gửi POST             |
| 404 | Not Found - Không tìm thấy tài nguyên           | Không tồn tại sinh viên id = 10        |
| 500 | Internal Server Error - Lỗi phía server         | Lỗi database hoặc lỗi code backend     |
