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

Script sẽ tự tạo thêm permission `CreateJob` và gán vào api create. Ngoài ra script cũng tự tạo thêm `CreateJobService` ở `src/server/services/job.ts`

4. Cập nhật schema cho Job ở `src/base/access.ts` tương ứng với Job entity như sau

```ts
import { accessManager, Scope, Type } from "@roxavn/core/base";

import { baseModule } from "./module.js";

export const scopes = accessManager.makeScopes(baseModule, {
  Job: new Scope({
    name: "job",
    schema: Type.Object({
      id: Type.String(),
      name: Type.String(),
      description: Type.String(),
      metadata: Type.Metadata(),
      createdDate: Type.Date(),
      updatedDate: Type.Date(),
    }),
  }),
});

export const permissions = accessManager.makePermissions(scopes, {
  CreateJob: {},
});

export const roles = accessManager.makeRoles(scopes, permissions, {});
```

Đồng thời cập nhật `request` cho api `create` để user có thể tạo mới với thuộc tính `name`, `description` của `job`

```ts
create: jobSource.create({
    request: Type.Object({
      name: Type.String({ minLength: 1 }),
      description: Type.String(),
    }),
    authorization: {
      policies: [
        accessManager.policies.Module(baseModule, permissions.CreateJob),
      ],
    },
  }),
```

5. Tạo api getMany cho đối tượng `job` (dùng api này để lấy các đối tượng `job` trong database theo từng trang)

```bash
npx roxavn gen api getMany

✔ What's your api source name (in camelCase)? · job
```

6. Cập nhật request của `getMany` api để tìm kiếm với `name` của `job`

```ts
getMany: jobSource.getMany({
    request: Type.PaginationRequest({
      name: Type.Optional(Type.String()),
    }),
    authorization: {
      policies: [
        accessManager.policies.Module(baseModule, permissions.ReadJobs),
      ],
    },
  }),
```

7. Cập nhật file `src/server/services/job.ts` như sau 

```ts
import { InferApiRequest } from '@roxavn/core/base';
import { CreateEntityService, GetManyEntitiesService } from '@roxavn/core/server';

import { jobApi } from '../../base/index.js';
import { Job } from '../entities/index.js';
import { serverModule } from '../module.js';

@serverModule.useApi(jobApi.create)
export class CreateJobService extends CreateEntityService<
  InferApiRequest<typeof jobApi.create>
> {
  entity = Job;
}

@serverModule.useApi(jobApi.getMany)
export class GetJobsService extends GetManyEntitiesService<
  InferApiRequest<typeof jobApi.getMany>,
  Job
> {
  entity = Job;
}
```

Bạn có thể tự khám phá thêm chế độ tạo các loại api khác `delete`, `update`, `getOne`, `upsert`
