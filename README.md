# gby-blog-fe

博客系统前端项目，基于 [UmiJS](https://umijs.org/) + React + TypeScript 构建。

## 技术栈

- **框架**: [UmiJS 4](https://umijs.org/) - 企业级前端开发框架
- **视图层**: [React 18](https://react.dev/)
- **语言**: [TypeScript 5](https://www.typescriptlang.org/)
- **包管理**: npm

## 项目结构

```
gby-blog-fe/
├── src/
│   ├── assets/          # 静态资源（图片等）
│   ├── layouts/         # 全局布局组件
│   │   ├── index.tsx    # 主布局（导航栏 + 页面出口）
│   │   └── index.less   # 布局样式
│   └── pages/           # 页面组件
│       ├── index.tsx    # 首页
│       └── docs.tsx     # 文档页
├── .umirc.ts            # Umi 配置文件（路由等）
├── tsconfig.json        # TypeScript 配置
├── typings.d.ts         # 全局类型声明
└── package.json         # 项目依赖与脚本
```

## 快速开始

### 环境要求

- Node.js >= 14
- npm >= 6

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npm run dev
```

启动后访问 http://localhost:8000 查看页面。

### 构建生产版本

```bash
npm run build
```

构建产物输出到 `dist/` 目录。

## 路由配置

路由在 `.umirc.ts` 中配置：

| 路径    | 组件         | 说明   |
| ------- | ------------ | ------ |
| `/`     | `pages/index` | 首页   |
| `/docs` | `pages/docs`  | 文档页 |

## 常用命令

| 命令              | 说明                     |
| ----------------- | ------------------------ |
| `npm run dev`     | 启动开发服务器           |
| `npm run build`   | 构建生产版本             |
| `npm run setup`   | 初始化 Umi 配置          |
| `npm start`       | 等同于 `npm run dev`     |

## 参考文档

- [UmiJS 官方文档](https://umijs.org/)
- [React 官方文档](https://react.dev/)
- [TypeScript 官方文档](https://www.typescriptlang.org/)
