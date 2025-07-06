# Create API

1. Before creating an API, create permissions and roles to define who can call the API:

```bash
npx roxavn gen access
```

2. Generate the API template for the `job` entity:

```bash
npx roxavn gen api

✔ What's your api source name (in camelCase)? · job
```

3. Generate the create API for `job` (used to create new `job` entries):

```bash
npx roxavn gen api create

✔ What's your api source name (in camelCase)? · job
```

This script will automatically create the `CreateJob` permission and attach it to the create API. It will also generate a `CreateJobService` in `src/server/services/job.ts`.

4. Update the Job schema in `src/base/access.ts` to match the `Job` entity:

```ts
import { accessManager, Type } from "@roxavn/core/base";
import { baseModule } from "./module.js";

export const scopes = accessManager.makeScopes(baseModule, {
  Job: {
    schema: Type.Resource({
      name: Type.String(),
      description: Type.String(),
    }),
  },
});

export const permissions = accessManager.makePermissions(scopes, {
  CreateJob: {},
});

export const roles = accessManager.makeRoles(scopes, permissions, {});
```

Also update the `create` API request to allow users to create jobs with `name` and `description` fields:

```ts
create: jobSource.create({
    request: Type.Object({
      name: Type.String({ minLength: 1 }),
      description: Type.String(),
    }),
    authorization: {
      policies: [
        policies.Module(baseModule, permissions.CreateJob),
      ],
    },
  }),
```

5. Generate the `getMany` API for `job` (used to fetch paginated lists of jobs):

```bash
npx roxavn gen api getMany

✔ What's your api source name (in camelCase)? · job
```

6. Update the `getMany` API request to support filtering by job name:

```ts
getMany: jobSource.getMany({
    request: Type.PaginationRequest({
      name: Type.Optional(Type.String()),
    }),
    authorization: {
      policies: [
        policies.Module(baseModule, permissions.ReadJobs),
      ],
    },
  }),
```

7. Update the file `src/server/services/job.ts`:

```ts
import { InferApiRequest } from '@roxavn/core/base';
import { CreateResourceService, GetManyResourcesService } from '@roxavn/core/server';
import { jobApi, scopes } from '../../base/index.js';
import { serverModule } from '../module.js';

@serverModule.useApi(jobApi.create)
export class CreateJobService extends CreateResourceService<
  InferApiRequest<typeof jobApi.create>
> {
  scope = scopes.Job;
}

@serverModule.useApi(jobApi.getMany)
export class GetJobsService extends GetManyResourcesService<
  InferApiRequest<typeof jobApi.getMany>,
  typeof scopes.Job
> {
  scope = scopes.Job;
}
```

You can also explore other API generation modes like `delete`, `update`, `getOne`, etc.

```bash
npx roxavn gen api all
```

