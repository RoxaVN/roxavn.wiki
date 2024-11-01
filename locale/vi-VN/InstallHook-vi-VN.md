# Install hook

1. Sau khi thêm admin page, chạy lại server dev

```
npm run dev
```

Khi vào trang `http://localhost:3000/admin/apps` với tài khoản `admin` vẫn chưa thấy `module test` vì chưa cập nhật permission mới cho `admin`

2. Tạo script để thêm permission mới cho `admin` bằng cách tạo install hook

```bash
npx roxavn gen hook
```

Xem nội dung file `src/hook/install.ts`

```ts
import { BaseInstallHook } from '@roxavn/core/server';

import { roles } from '../base/index.js';
import { serverModule } from '../server/index.js';

@serverModule.injectable()
export class InstallHook extends BaseInstallHook {
  async handle() {
    await this.createRolesService.handle(roles);
    await this.setAdminRoleService.handle(roles.Admin);
  }
}
```

3. Chạy install hook qua REPL để cập nhật role mới

```bash
npx roxavn repl

> await runInstallHooks()
```

4. Vào lại trang `http://localhost:3000/admin/apps` sẽ thấy module mới. Click vào module có thể thêm mới và xem các `job` được tạo
