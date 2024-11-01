# Admin Dashboard

Từ những api create và getMany cho đối tượng `job`, ta sẽ tạo trang quản lý cho admin user với những tính năng là tạo mới và xem danh sách các `job`

1. Tạo trang quản lý `job`

```bash
npx roxavn gen web admin

✔ What's your name of page? · jobs
```

2. Sửa file `src/web/admin/jobs.tsx` như sau

```ts
import { Textarea, TextInput } from "@mantine/core";
import { formatDateTime, formatRelativeTime } from "@roxavn/core";
import {
  ApiCardTable,
  ApiFilterModalButton,
  CreateFormModalButton,
  PageItem,
} from "@roxavn/core/web";
import { IconBriefcase } from "@tabler/icons-react";

import { jobApi } from "../../base/index.js";

export const jobPage = PageItem.make({
  icon: IconBriefcase,
  element: (
    <ApiCardTable
      api={jobApi.getMany}
      columns={{
        name: {},
        description: {},
        createdDate: { render: formatDateTime },
        updatedDate: { render: formatRelativeTime },
      }}
      renderHeaderActions={({ apiFilter }) => [
        <ApiFilterModalButton
          initialValues={apiFilter(["name"])}
          renderForm={({ field }) => [field(TextInput, { name: "name" })]}
        />,
        <CreateFormModalButton
          formProps={{
            api: jobApi.create,
            renderForm: ({ field }) => [
              field(TextInput, { name: "name" }),
              field(Textarea, { name: "description" }),
            ],
          }}
          size="xl"
        />,
      ]}
    />
  ),
});
```

3. Chạy lệnh `npx roxavn i18n -g` để cập nhật file ngôn ngữ tiếng anh `static/locales/en.json` cho các key mới. Xem thêm [react-i18next](https://react.i18next.com/)

```json
{
  "description": "Description",
  "jobs": "Jobs",
  "Meta": {
    "name": "Test module",
    "description": "Module for test"
  }
}
```

4. Cập nhật icon cho module để hiện thị trong admin dashboard bằng cách cập nhật file `static/icon.svg`
