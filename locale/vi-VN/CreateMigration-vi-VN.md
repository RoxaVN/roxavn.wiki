# Tạo migration

1. Tự động tạo migration từ scope `job`

```bash
npx roxavn-ts migration
```

Migration được tạo ở thư mục `src/server/migrations`

2. Chạy migration để tạo bảng cho entity ở database

```bash
npx roxavn-ts migration -u
```

Sau khi chạy xong, script sẽ tự động đồng bộ kiểu với các bảng trong database. Bạn có thể kiểm tra ở thư mục `.web/schemas`

3. Nếu database có thay đổi, bạn có thể tự chạy lại đồng bộ kiểu

```bash
npx roxavn-ts migration -s
```

4. Có thể xóa migration gần nhất nếu lỗi

```bash
npx roxavn-ts migration -r
```
