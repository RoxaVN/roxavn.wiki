# Web Page

1. To create an SEO-friendly web page (server-side rendered), run the command:

```bash
npx roxavn gen web route
```

Enter the following when prompted:

```
✔ What's page name? · jobs
✔ What's page path (starts with / or empty)? · /jobs
```

2. Update `src/base/apis/route.ts`:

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

3. Update `src/server/services/route.ts`:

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

4. Complete the web page:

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

5. RoxaVN is built on top of [Remix](https://remix.run/). Remix stores web pages in the `app/routes` directory, while RoxaVN uses `src/web/pages`. RoxaVN follows the Remix v1 route naming convention. Learn more about web pages [here](https://remix.run/docs/en/1.19.3/file-conventions/routes-files).

