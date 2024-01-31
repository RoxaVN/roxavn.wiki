Bắt đầu tạo 1 module cho RoxaVN

```
mkdir test-app
cd test-app
npx @roxavn/cli gen module
```

Lúc này script đã tạo sẵn code base và cài đặt các thư viện cần thiết. Bạn muốn chuẩn hóa code base với prettier, commitlint, ... thì chạy thêm câu lệnh sau

```
npx roxavn gen module convention
```

Tiếp theo, bạn tạo file .env với nội dung sau để cấu hình môi trường

```
# thông tin kết nối đến postgresql
DATABASE_URL = 'postgresql://admin:admin@localhost:5434/roxavn'
# log các câu truy vấn sql
DATABASE_LOGGING = 1
```

Tạo các bảng cho database mới

```
npx roxavn migration run
```

Tạo user admin và các quyền cần thiết

```
# khởi chạy REPL để tương tác với module
npx roxavn repl

# chạy các install hooks để tạo user admin và thêm quyền cho user admin
> await runInstallHooks()
```

Chạy server ở môi trường dev

```
npm run dev
```

Mở đường dẫn `http://localhost:3000/admin/apps` trên trình duyệt, đăng nhập với user `admin` mật khẩu `admin`
