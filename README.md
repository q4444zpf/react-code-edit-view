# React 代码编辑器和预览工具

使用 Vue3 构建的 React 代码编辑器，支持实时预览功能。

## 功能特点

✨ **实时编辑和预览** - 在左侧编辑器中编写 React 代码，右侧即时预览运行结果

🎨 **Monaco Editor** - 使用 VS Code 同款编辑器，提供语法高亮、智能提示等功能

⚡ **即时编译** - 使用 Babel Standalone 在浏览器中实时编译 JSX 代码

🎯 **可调节布局** - 拖动中间分隔条调整编辑器和预览区域的大小

🔧 **错误提示** - 当代码有错误时，在预览区域显示详细的错误信息

## 技术栈

- **Vue 3** - 前端框架
- **Vite** - 构建工具
- **Monaco Editor** - 代码编辑器
- **Babel Standalone** - JSX 编译器
- **React & React-DOM** - 用于预览区域渲染

## 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

访问 http://localhost:3000 查看应用

### 生产构建

```bash
npm run build
```

构建产物将生成在 `dist` 目录下

### 预览生产构建

```bash
npm run preview
```

## 使用示例

默认提供了一个 React 计数器示例，展示了基本的 React Hooks 用法：

```jsx
function App() {
  const [count, setCount] = React.useState(0);

  return (
    <div style={{ textAlign: 'center', padding: '20px' }}>
      <h1>React 计数器示例</h1>
      <div style={{ fontSize: '48px', margin: '20px 0' }}>
        {count}
      </div>
      <button onClick={() => setCount(count + 1)}>增加</button>
      <button onClick={() => setCount(count - 1)}>减少</button>
      <button onClick={() => setCount(0)}>重置</button>
    </div>
  );
}
```

## 项目结构

```
/workspace
├── src/
│   ├── components/
│   │   ├── CodeEditor.vue      # Monaco 编辑器组件
│   │   └── ReactPreview.vue    # React 预览组件
│   ├── App.vue                 # 主应用组件
│   ├── main.js                 # 应用入口
│   └── style.css               # 全局样式
├── index.html                  # HTML 模板
├── vite.config.js              # Vite 配置
└── package.json                # 项目配置
```

## 功能说明

### 代码编辑器

- 基于 Monaco Editor 实现
- 支持 JavaScript/JSX 语法高亮
- 深色主题
- 自动调整大小
- 代码自动换行

### 预览功能

- 实时编译 React 代码
- 自动刷新预览
- 错误信息展示
- 支持 React Hooks
- 延迟渲染（500ms）避免频繁更新

### 界面功能

- 点击"重置示例"按钮恢复默认示例代码
- 拖动中间分隔条调整编辑器和预览区域的大小
- 编辑器占比 30%-70%，预览区域占比 30%-70%

## 注意事项

1. 编写的 React 代码中，函数名必须是 `App`
2. 使用 React Hooks 时，直接通过 `React.useState`、`React.useEffect` 等方式调用
3. 代码会在编辑停止 500ms 后自动编译预览，避免频繁更新
4. 如果代码有错误，会在预览区域显示错误信息

## 许可证

MIT
