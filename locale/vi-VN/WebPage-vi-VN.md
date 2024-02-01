# Web page

1. Để tạo 1 web page để bất kỳ user nào cũng có thể truy cập để xem danh sách các `job`, tạo file `src/web/pages/jobs.tsx` với nội dung như sau. Ở đây chúng ta có thể sử dụng lại `GetJobsApiService` để lấy danh sách các `job`

```ts
import { LoaderFunctionArgs } from "@remix-run/node";
import { servicesLoader } from "@roxavn/core/server";
import { PaginationLinks, useLoaderData } from "@roxavn/core/web";

import { GetJobsApiService } from "../../server/index.js";
import { jobApi } from "../../index.js";

export default function () {
  const data = useLoaderData<typeof loader>();

  return (
    <div>
      <ul>
        {data.jobs.items.map((item) => (
          <li key={item.id}>
            <b>{item.name}</b> {item.description}
          </li>
        ))}
      </ul>
      <PaginationLinks data={data.jobs.pagination} locationKey="jobs" />
    </div>
  );
}

export function loader(args: LoaderFunctionArgs) {
  return servicesLoader.load(
    args,
    {
      jobs: {
        service: GetJobsApiService,
      },
    },
    { api: jobApi.getMany }
  );
}
```

2. RoxaVN được xây dựng trên [Remix](https://remix.run/). Với Remix tạo 1 web page ở trong thư mục `app/routes`, còn với RoxaVN thêm ở trong thư mục `src/web/pages`. RoxaVN sử dụng chuẩn đặt tên web page từ Remix version 1, nên tìm hiểu thêm về web page tham khảo [tại đây](https://remix.run/docs/en/1.19.3/file-conventions/routes-files)
