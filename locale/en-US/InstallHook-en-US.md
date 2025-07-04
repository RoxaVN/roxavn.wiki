# Install Hook

1. After adding the admin page, restart the dev server:

```bash
npm run dev
```

When visiting `http://[DEV_SERVER]/admin/apps` using the `admin` account, the `test module` might not appear because the new permissions have not been updated for `admin` yet.

2. Create a script to add the new permissions to the `admin` user by generating an install hook:

```bash
npx roxavn gen hook
```

See the contents of the file `src/hook/install.ts`:

```ts
import { BaseInstallHook } from '@roxavn/core/server';

import { roles } from '../base/index.js';
import { serverModule } from '../server/index.js';

@serverModule.injectable()
export class InstallHook extends BaseInstallHook {
  async handle() {
    await this.upsertRolesService.handle(roles);
    await this.setAdminRoleService.handle(roles.Admin);
  }
}
```

3. Run the install hook to update the roles:

```bash
npx roxavn hook
```

4. Go back to `http://[DEV_SERVER]/admin/apps`, and you will now see the new module. Click the module to add and view the created `jobs`.

