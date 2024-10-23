# Tạo module

1. Bắt đầu tạo 1 module cho RoxaVN

```bash
mkdir test-module
cd test-module
npx @roxavn/cli gen module
```

2. Lúc này script đã tạo sẵn code base và cài đặt các thư viện cần thiết. Bạn muốn chuẩn hóa code base với prettier, commitlint, ... thì chạy thêm câu lệnh sau

```bash
npx roxavn gen module convention
```

3. Tiếp theo, tạo file .env với nội dung sau để cấu hình môi trường

```bash
# thông tin kết nối đến postgresql
DATABASE_URL = 'postgresql://admin:admin@localhost:5432/roxavn'
# log các câu truy vấn sql
DATABASE_LOGGING = 1
```

4. Tạo các bảng cho database

```bash
npx roxavn migration run
```

5. Tạo user admin và cập nhật các quyền cần thiết

```bash
# khởi chạy REPL để tương tác với module
npx roxavn repl

# chạy các install hooks để tạo user admin và thêm quyền cho user admin
> await runInstallHooks()
```

6. Chạy server ở môi trường dev

```bash
npm run dev
```

7. Mở đường dẫn `http://localhost:3000/admin/apps` trên trình duyệt, đăng nhập với user `admin` mật khẩu `admin`

8. Bạn có thể thêm các module có sẵn từ RoxaVN hay từ các nhà phát triển khác. Ở đây ví dụ sẽ thêm module `@roxavn/module-project`

```bash
npm i @roxavn/module-project

# đồng bộ module mới với môi trường dev hiện tại
npx roxavn sync

```

9. Bạn cần chạy lại migration để tạo bảng cho module `@roxavn/module-project`

```bash
npx roxavn migration run
```

10. Khởi động lại server dev

```bash
npm run dev
```

11. Lúc này bạn vào trang `http://localhost:3000/admin/apps` thì sẽ chưa thấy module mới. Vì module `@roxavn/module-project` có thêm những permissions mới, nên cần cập nhật những permissions này cho user admin. Module `@roxavn/module-project` đã export sẵn script để cập nhật quyền cho admin qua install hook, nên chỉ cần chạy lại `runInstallHooks()` trong REPL

```bash
# khởi chạy REPL để tương tác với module
npx roxavn repl

# chạy các install hooks để  thêm quyền cho user admin
> await runInstallHooks()
```

12. Refresh lại trang `http://localhost:3000/admin/apps` thì sẽ thấy module mới `@roxavn/module-project`. Có thể xem các permissions mới tại `http://localhost:3000/admin/apps/@roxavn@module-user/roles`
