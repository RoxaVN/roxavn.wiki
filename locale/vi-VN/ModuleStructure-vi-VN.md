# Cấu trúc module

<pre>
test-module/
├── src/
│   ├── base/             # chứa code dùng chung cho cả server/ và web/
│   │   ├── module.ts     # khai báo module
│   │   ├── access.ts     # khai báo scopes, permissions, và roles
│   │   ├── errors.ts     # khai báo các errors
│   │   └── apis          # chứa file khai báo api
│   │       ├── task.ts   # khai báo api cho đối tượng `task`
│   │       └── group.ts  # khai báo api cho đối tượng `group`
│   │
|   ├── server/           # chứa code cho phía backend
│   │   ├── module.ts     # khai báo module backend
│   │   ├── migrations/   # chứa file chạy migrations cho database
│   │   └── services/     # chứa file service thực thi api hay job
│   │
|   ├── hook/             # chứa file hook service, khi user chạy `npx roxavn hook`
│   │
|   └── web/                  # chứa code cho phía web
│       ├── admin/            # chứa page cho admin app
│       ├── me/               # chứa page cho me app
│       ├── pages/            # chứa file khai báo web page, <a href="https://remix.run/docs/en/1.19.3/file-conventions/routes-files">chi tiết</a>
│       │   └── abc.tsx       # link page http://localhost:3000/abc
│       └── export/           # chứa page cho me app
│           ├── module.ts     # khai báo module web
│           └── components/   # chứa file React components dùng chung
|
├── static/            # chứa các file static
│   ├── locales/       # chứa các file dịch cho các ngôn ngữ
│   │   ├── en.json    # file dịch cho ngôn ngữ tiếng anh
│   │   └── vi.json    # file dịch cho ngôn ngữ tiếng việt
|   ├── icon.svg       # icon cho module
|   ├── abc.txt        # có thể thêm bất cứ file vào trong folder này
|   └── test/
|       └── a.png      # link file http://localhost:3000/static/test-module/test/a.png
|
├── dist/              # để publish module, được tạo ra sau khi chạy `npx roxavn build`
├── .web/              # cho quá trình dev, được tạo ra sau khi chạy `npx roxavn sync`
└── package.json
</pre>
