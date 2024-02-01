# Tạo API

1. Trước khi tạo api, cần tạo permissions, roles để xác định những ai có quyền gọi api

```bash
npx roxavn gen access
```

2. Tạo template api cho đối tượng `job`

```bash
npx roxavn gen api

✔ What's your api source name (in camelCase)? · job
```

3. Tạo api create cho đối tượng `job` (dùng api này để tạo mới các đối tượng `job`)

```bash
npx roxavn gen api create

✔ What's your api source name (in camelCase)? · job
```

Script sẽ tự tạo thêm permission `CreateJob` và gán vào api create. Ngoài ra script cũng tự tạo thêm `CreateJobApiService` ở `src/server/services/job.ts`

4. Cập nhật `JobResponse` interface ở `src/base/apis/job.ts` tương ứng với Job entity như sau

```ts
export interface JobResponse {
  id: string;
  name: string;
  description: string;
  metadata?: Record<string, any>;
  createdDate: Date;
  updatedDate: Date;
}
```

Đồng thời cập nhật `CreateJobRequest` để cho phép user có thể tạo mới với thuộc tính `name`, `description` của `job`

```ts
export class CreateJobRequest extends ExactProps<CreateJobRequest> {
  @MinLength(1)
  public readonly name: string;

  @MinLength(1)
  public readonly description: string;
}
```

5. Tạo api getMany cho đối tượng `job` (dùng api này để lấy các đối tượng `job` trong database theo từng trang)

```bash
npx roxavn gen api getMany

✔ What's your api source name (in camelCase)? · job
```

6. Cập nhật lại import để sửa lỗi `Cannot find name 'PaginationRequest'`

```ts
import {
  ApiSource,
  ExactProps,
  MinLength,
  PaginationRequest,
} from "@roxavn/core/base";
```

Bạn có thể tự khám phá thêm chế độ tạo các loại api khác `delete`, `update`, `getOne`, `upsert`
