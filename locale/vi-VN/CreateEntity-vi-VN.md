# Tạo entity

RoxaVN dùng thư viện [Typeorm](https://typeorm.io/) để map các bảng trong database sang các entity, và [Kysely](https://kysely.dev/) để thuận tiện cho việc query dữ liệu (vui lòng đọc thêm tài liệu của [Typeorm](https://typeorm.io/), và [Kysely](https://kysely.dev/))

1. Tạo entity `job` với câu lệnh

```bash
npx roxavn gen entity

✔ What's your entity name? · job
```

Thay đổi entity ở file `src/server/entities/job.entity.ts` như sau

```ts
@Entity()
export class Job extends BaseEntity {
  @PrimaryGeneratedColumn('uuid')
  id: Generated<string>;

  @Column("text")
  name: string;

  @Column("text")
  description: string;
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
