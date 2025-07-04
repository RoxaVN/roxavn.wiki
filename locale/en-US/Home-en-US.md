# Introduction

### What is RoxaVN?

RoxaVN is a full-stack web framework designed with a modular architecture. Each module can run independently (like in microservices architecture), or multiple modules can run together (like in monolith architecture). RoxaVN follows the KISS principle (Keep it simple, stupid). Each module includes only the most essential features so it can operate independently and be reused across many domains.

### Why use RoxaVN?

- RoxaVN is written in TypeScript, which ensures type synchronization (similar to [tRPC](https://trpc.io/)) and **authorization synchronization** between backend and frontend
- RoxaVN provides many reusable modules for various domains such as gaming, social networks, ERP, e-commerce, blockchain, etc.
- The `@roxavn/cli` tool helps automatically generate code with predefined templates, making development faster and more standardized
- Cross-platform application development
    - Web: supports server-side rendering (for SEO), single-page apps, and progressive web apps
    - Mobile (Android, iOS): build the web app as an SPA, then use [Capacitor](https://capacitorjs.com/) to package it into a mobile app
    - Desktop: using [Electron](https://www.electronjs.org/)

### Tech Stack

RoxaVN uses RESTful APIs and [Socket.IO](https://socket.io/) to enable communication between backend and frontend.

##### Backend

- [React Router](https://reactrouter.com/) to build SEO-friendly web pages with [React](https://react.dev/)
- [Vite](https://vitejs.dev/) for fast development and production builds
- [PostgreSQL](https://www.postgresql.org/) for data storage
- [Kysely](https://kysely.dev/) for building type-safe SQL queries in TypeScript

##### Frontend

- [React](https://react.dev/) for creating components and web pages with state
- [Mantine](https://mantine.dev/) a comprehensive UI library for React components
- [Tabler Icons](https://tabler.io/icons) an icon set used in the frontend
- [I18next](https://www.i18next.com/) for multilingual support

##### Utils

- [ES-toolkit](https://es-toolkit.slash.page/) utility function library
