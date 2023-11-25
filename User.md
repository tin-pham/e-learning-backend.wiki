# Lưu user
Tạo và lưu thông tin user

|   |   |
|---|---|
| URL  | /user/store |
| HTTP  | POST  |
| ROLE CONTROLLER  |   |

## Bảng sử dụng

| Tên bảng  | Thêm  | Sữa  | Xóa  | Tìm  | Ghi chú  |
|:---:|:---:|:---:|:---:|:---:|:---:|
| user  | x  |   |   |   |   |


## Body
| Parameters  | Kiểu  | Bắt buộc | Ghi chú  |
|:---:|:---:|:---:|:---:|
| username  |  string | x |   |
| password  | string  | x  |   |
| displayName  |  string | x  |   |
| email  | string  |   | email hợp lệ  |
| phone  | string  |   |  number string |

### Ví dụ
```
{
  "username": "tinpham",
  "password": "123456",
  "email": "tinpham@example.com",
  "phone": "0987654321",
  "displayName": "Tin Pham"
}
```

## Response
### Ví dụ
```
{
  "username": "tinpham",
  "email": "tinpham@example.com",
  "phone": "0987654321",
  "displayName": "Tin Pham"
}
```
