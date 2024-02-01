# Admin Dashboard

Từ những api create và getMany cho đối tượng `job`, ta sẽ tạo trang quản lý cho admin user với những tính năng là tạo mới và xem danh sách các `job`

1. Tạo trang quản lý `job`

```bash
npx roxavn gen web admin

✔ What's your name of page? · jobs
```

2. Sửa file `src/web/admin/jobs.tsx` như sau

```ts
const Page = () => {
  const { t } = webModule.useTranslation();
  const tCore = coreWebModule.useTranslation().t;
  return (
    <ApiTable
      api={jobApi.getMany}
      header={t("jobs")}
      columns={{
        name: { label: tCore("name") },
        description: { label: t("description") },
        createdDate: {
          label: tCore("createdDate"),
          render: utils.Render.datetime,
        },
        updatedDate: {
          label: tCore("updatedDate"),
          render: utils.Render.relativeTime,
        },
      }}
    />
  );
};
```

3. Cập nhật file dịch ngôn ngữ tiếng anh `static/locales/en.json` cho các key mới. Xem thêm [react-i18next](https://react.i18next.com/)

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
