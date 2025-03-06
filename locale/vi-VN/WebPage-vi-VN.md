# Web page

1. Để tạo 1 web page hỗ trợ SEO (cần server side render) chạy lệnh `npx roxavn gen web route`. Nhập thông tin như sau

```
✔ What's page name? · jobs
✔ What's page path (starts with / or empty)? · /jobs
```

2. Cập nhật `src/base/apis/route.ts`

```ts
import { accessManager, ApiSource, Type } from "@roxavn/core/base";
import { baseModule } from "../export/index.js";
import { scopes } from "../access.js";

const routeSource = new ApiSource(accessManager.scopes.Route, baseModule);

export const routeApi = {
  jobs: routeSource.api({
    method: "GET",
    path: routeSource.apiPath() + "/jobs",
    request: Type.Object({}),
    response: Type.PaginationResponse(scopes.Job.schema),
  }),
};
```

3. Cập nhật `src/server/services/route.ts`

```ts
import { InferApiRequest } from "@roxavn/core/base";
import { BaseService, inject } from "@roxavn/core/server";

import { routeApi } from "../../base/index.js";
import { serverModule } from "../module.js";
import { GetJobsService } from "./job.js";

@serverModule.useApi(routeApi.jobs)
export class JobsService extends BaseService {
  constructor(
    @inject(GetJobsService)
    private getJobsService: GetJobsService
  ) {
    super();
  }

  async handle(request: InferApiRequest<typeof routeApi.jobs>) {
    return this.getJobsService.handle(request);
  }
}
```

4. Hoàn thiện web page

```ts
import { useApiQuery } from "@roxavn/core/web";
import { apiLoader } from "@roxavn/core/server";

import { routeApi } from "../../base/index.js";

export default function Jobs() {
  const { data } = useApiQuery(routeApi.jobs);

  return (
    <ul>{data?.items.map((item) => <li key={item.id}>{item.name}</li>)}</ul>
  );
}

export const loader = apiLoader(routeApi.jobs);
```

5. RoxaVN được xây dựng trên [Remix](https://remix.run/). Với Remix tạo 1 web page ở trong thư mục `app/routes`, còn với RoxaVN thêm ở trong thư mục `src/web/pages`. RoxaVN sử dụng chuẩn đặt tên web page từ Remix version 1, nên tìm hiểu thêm về web page tham khảo [tại đây](https://remix.run/docs/en/1.19.3/file-conventions/routes-files)
