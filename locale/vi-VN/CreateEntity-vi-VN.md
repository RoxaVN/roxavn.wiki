# Tạo entity

RoxaVN dùng thư viện [Typeorm](https://typeorm.io/) để map các bảng trong database sang các entity để thuận tiện cho việc query dữ liệu (vui lòng đọc thêm tài liệu của [Typeorm](https://typeorm.io/))

1. Tạo entity `job` với câu lệnh

```bash
npx roxavn gen entity

✔ What's your entity name (in camelCase)? · job
```

Thay đổi entity ở file `src/server/entities/job.entity.ts` như sau

```ts
@Entity()
export class Job {
  @PrimaryGeneratedColumn("uuid")
  id: string;

  @Column("text")
  name: string;

  @Column("text")
  description: string;

  @Column({ type: "jsonb", nullable: true })
  metadata?: Record<string, any>;

  @CreateDateColumn({ type: "timestamptz" })
  createdDate: Date;

  @UpdateDateColumn({ type: "timestamptz" })
  updatedDate: Date;
}
```

2. Tạo migration cho entity `job`

```bash
npx roxavn migration
```

Migration được tạo ở thư mục `src/server/migrations`

3. Chạy migration để tạo bảng cho entity ở database

```bash
npx roxavn migration run
```

4. Có thể xóa migration gần nhất nếu lỗi

```bash
npx roxavn migration revert
```
