# Introduction

### What is RoxaVN?

RoxaVN is a full-stack web framework designed with a modular architecture. Each module can run independently (like in microservices architecture), or multiple modules can run together (like in monolith architecture). RoxaVN follows the KISS principle (Keep it simple, stupid). Each module includes only the most essential features so it can operate independently and be reused across many domains.

### Why use RoxaVN?

- Both the server and client use TypeScript => API **request/response types** and **authorization policies** are shared across the stack.
- RoxaVN provides many reusable modules for various domains such as gaming, social networks, ERP, e-commerce, blockchain, etc.
- The `@roxavn/cli` tool helps automatically generate code with predefined templates, making development faster and more standardized
- Cross-platform application development
    - Web: supports server-side rendering (for SEO), single-page apps, and progressive web apps
    - Mobile (Android, iOS): build the web app as an SPA, then use [Capacitor](https://capacitorjs.com/) to package it into a mobile app
    - Desktop: using [Electron](https://www.electronjs.org/)
