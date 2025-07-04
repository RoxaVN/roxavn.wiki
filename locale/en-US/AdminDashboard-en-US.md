# Admin Dashboard

From the `create` and `getMany` APIs for the `job` entity, we will create an admin management page with features to create and view a list of `jobs`.

1. Create an admin page for `job`

```bash
npx roxavn gen web admin

✔ What's your name of page? · jobs
```

2. Edit the file `src/web/admin/jobs.tsx` as follows:

```ts
import { Textarea, TextInput } from "@mantine/core";
import { formatDateTime, formatRelativeTime } from "@roxavn/core";
import { ResourceAction, ResourceList } from "@roxavn/core/web";
import { IconBriefcase } from "@tabler/icons-react";
import { jobApi } from "../../base/index.js";
import { webModule } from '../export/index.js';

export const jobPage = webModule.addAdminPage({
  icon: IconBriefcase,
  element: (
    <ResourceList
      api={jobApi.getMany}
      columns={{
        name: {},
        description: {},
        createdDate: { render: formatDateTime },
        updatedDate: { render: formatRelativeTime },
      }}
      filters={{
        renderForm: ({ field }) => [
          field(TextInput, { name: "name" })
        ],
      }}
      renderHeaderActions={() => [
        ResourceAction.createForm({
          api: userApi.create,
          renderForm: ({ field }) => [
            field(TextInput, { name: 'name' }),
            field(Textarea, { name: 'description' }),
          ],
        })
      ]}
    />
  ),
});
```

3. Run `npx roxavn i18n` to update the English translation file `static/locales/en.json` with the new keys. See more at [react-i18next](https://react.i18next.com/):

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

4. Update the module icon to display it in the admin dashboard by editing the `static/icon.png` file.

