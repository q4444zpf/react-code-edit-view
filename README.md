# React 代码编辑器 - 实时预览

使用 Vue3 构建的 React 代码编辑器，支持实时编辑和同步预览功能。

## 功能特性

- ✨ **实时编辑**: 使用 Monaco Editor 提供专业的代码编辑体验
- 🚀 **实时预览**: 编辑 React 代码时实时预览效果
- 🎨 **语法高亮**: 支持 JavaScript/JSX 语法高亮
- 🔄 **自动编译**: 使用 Babel 自动编译 JSX 代码
- ⚡ **快速响应**: 基于 Vite 构建，开发体验流畅
- 🛡️ **安全隔离**: 使用 iframe 隔离预览环境

## 技术栈

- **Vue 3**: 前端框架
- **Monaco Editor**: 代码编辑器（VS Code 编辑器核心）
- **Babel Standalone**: 浏览器端 JSX 编译
- **React**: 预览环境使用的 UI 库
- **Vite**: 构建工具

## 快速开始

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npm run dev
```

应用将在 `http://localhost:3000` 启动

### 构建生产版本

```bash
npm run build
```

### 预览生产构建

```bash
npm run preview
```

## 使用说明

1. 在左侧代码编辑器中编写 React 代码
2. 代码会自动编译并在右侧预览区域显示结果
3. 支持 React Hooks、JSX 语法等所有 React 特性
4. 如果代码有错误，会在预览区域显示错误信息

## 项目结构

```
.
├── src/
│   ├── components/
│   │   ├── CodeEditor.vue    # 代码编辑器组件
│   │   └── CodePreview.vue   # 预览组件
│   ├── App.vue               # 主应用组件
│   ├── main.js               # 应用入口
│   └── style.css             # 全局样式
├── index.html                # HTML 入口
├── vite.config.js            # Vite 配置
└── package.json              # 项目配置
```

## 示例代码

编辑器默认包含一个示例 React 组件，展示了一个简单的计数器应用。

## 注意事项

- 预览环境运行在 iframe 中，确保代码安全性
- 使用 CDN 加载 React 和 ReactDOM，需要网络连接
- 支持 ES6+ 语法和 React Hooks

## License

MIT
