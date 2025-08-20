# Giới thiệu

### RoxaVN là gì?

RoxaVN là full stack web framework, được thiết kế theo kiến trúc module hóa. Mỗi module có thể chạy độc lập như trong kiến trúc Microservices, hoặc chạy cùng lúc nhiều module như trong kiến trúc Monoliths. RoxaVN được thiết kế theo nguyên lý KISS (Keep it simple, stupid). Mỗi module được thiết kế với những tính năng cơ bản nhất, để có thể hoạt động độc lập và tái sử dụng ở nhiều lĩnh vực

### Tại sao nên dùng RoxaVN?

- RoxaVN được viết bằng Typescript nên đảm bảo đồng bộ kiểu dữ liệu (giống như [tRPC](https://trpc.io/)) và **đồng bộ uỷ quyền** giữa backend với frontend 
- RoxaVN có nhiều module có sẵn để tái sử dụng trong tất cả các lĩnh vực như game, mạng xã hội, erp, thương mại điện tử, blockchain, ...
- Tool `@roxavn/cli` giúp tự động tạo code với template sẵn có, giúp quá trình phát triển nhanh gọn, chuẩn hóa
- Phát triển ứng dụng đa nền tảng
    - Web: hỗ trợ server side rendering (cho SEO), single page app, progressive web app
    - Mobile (Android, IOS): từ ứng dụng web build thành SPA, rồi dùng [Capacitor](https://capacitorjs.com/) để build thành mobile app
    - Desktop: với [Electron](https://www.electronjs.org/)
