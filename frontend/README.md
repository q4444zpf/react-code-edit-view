# React 代码编辑器（Vue 3 驱动）

该应用提供“所写即所见”的 React 演练场体验：左侧基于 CodeMirror 6 的 JSX 编辑器，右侧通过 Babel Standalone 编译并在沙箱 iframe 中加载 React 18 UMD 运行时进行实时预览。

## 功能概述
- CodeMirror 6：支持 JSX/TSX 语法高亮、快捷键、行号等常用特性。
- Babel Standalone：实时将用户输入的 JSX 转译为浏览器可执行代码。
- React 18 预览：使用 `ReactDOM.createRoot` 渲染至 iframe，互不干扰。
- 错误提示：转译或运行异常会覆盖在预览层中，便于快速定位。

## 本地运行
```bash
npm install
npm run dev
```
访问终端输出的本地地址（默认 `http://localhost:5173`）。

## 构建与预览
```bash
npm run build
npm run preview
```

## 核心技术
- Vue 3 `<script setup>`
- Vite 7
- CodeMirror 6
- Babel Standalone
- React 18 UMD

可以在 `src/App.vue` 中调整默认 React 示例，在 `src/components/CodeEditor.vue` 调整编辑器行为。
