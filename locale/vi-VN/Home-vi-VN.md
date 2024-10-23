# Giới thiệu

### RoxaVN là gì?

RoxaVN là full stack web framework, được thiết kế theo kiến trúc module hóa. Mỗi module có thể chạy độc lập như trong kiến trúc Microservices, hoặc chạy cùng lúc nhiều module như trong kiến trúc Monoliths. RoxaVN được thiết kế theo nguyên lý KISS (Keep it simple, stupid). Mỗi module được thiết kế với những tính năng cơ bản nhất, để có thể hoạt động độc lập và tái sử dụng ở nhiều lĩnh vực

### Tại sao nên dùng RoxaVN?

- RoxaVN được viết bằng Typescript nên kiểu dữ liệu sẽ được đồng bộ giữa backend và frontend (giống như [tRPC](https://trpc.io/))
- RoxaVN có nhiều module có sẵn để tái sử dụng trong tất cả các lĩnh vực như game, mạng xã hội, erp, thương mại điện tử, blockchain, ...
- Tool `@roxavn/cli` giúp tự động tạo code với template sẵn có, giúp quá trình phát triển nhanh gọn, chuẩn hóa

### Tech stack

RoxaVN sử dụng Restful API, [Socket-IO](https://socket.io/) để backend và frontend giao tiếp với nhau

##### Backend

- [Remix](https://remix.run/) để tạo các trang web hỗ trợ SEO với [React](https://react.dev/)
- [Vite](https://vitejs.dev/) hỗ trợ cho việc phát triển và build khi triển khai production
- [PostgreSQL](https://www.postgresql.org/) lưu trữ data
- [Kysely](https://kysely.dev/) tạo các truy vấn với database (type-safe SQL cho typescript)
- [Typeorm](https://typeorm.io/) thư viện orm hỗ trợ định nghĩa các entity và quản lý các migration

##### Frontend

- [React](https://react.dev/) tạo các component hay web page với state
- [Mantine](https://mantine.dev/) thư viện ui với đầy đủ các React component
- [Tabler Icons](https://tabler.io/icons) bộ icon dùng cho frontend
- [I18next](https://www.i18next.com/) hỗ trợ đa ngôn ngữ

##### Utils

- [ES-toolkit](https://es-toolkit.slash.page/) thư viện hỗ trợ các hàm hữu ích
