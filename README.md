# React Code Edit View

使用 Vue 3 + Vite 构建的 React 代码在线演练场，提供 JSX 编辑与实时预览体验。左侧借助 CodeMirror 打造现代化的 React 代码编辑器，右侧通过 Babel Standalone 编译代码并在独立 iframe 中加载 React 18 运行时，从而确保所写即所得。

## 功能亮点
- 💡 CodeMirror 6 编辑体验，支持 JSX 语法高亮、行号、Tab 缩进等常用能力。
- ⚡ Babel Standalone + ReactDOM.createRoot 动态编译并挂载 React 组件，实现毫秒级同步预览。
- 🛡️ 预览区域运行在沙箱 iframe 中，并对编译错误进行即时提示，保证主应用稳定。
- 🧼 内置示例代码与重置按钮，方便快速体验或回到初始状态。

## 项目结构
- `frontend/`：主应用（Vue 3 + Vite），包含编辑器与预览逻辑。

## 本地运行
1. 安装依赖  
   `npm install --prefix frontend`
2. 启动开发服务  
   `npm run dev --prefix frontend`
3. 打开终端输出的本地地址（默认为 `http://localhost:5173`）即可开始使用。

## 构建与预览
- 生产构建：`npm run build --prefix frontend`
- 构建产物预览：`npm run preview --prefix frontend`

## 技术栈
- Vue 3 组合式 API
- Vite 7
- CodeMirror 6
- Babel Standalone + React 18 UMD

欢迎根据需要扩展功能，例如代码保存、主题切换或多文件管理等。
