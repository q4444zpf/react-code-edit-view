<script setup>
import { ref, watch, onBeforeUnmount } from 'vue'
import { transform } from '@babel/standalone'

import CodeEditor from './components/CodeEditor.vue'

const CDN_REACT = 'https://unpkg.com/react@18/umd/react.development.js'
const CDN_REACT_DOM = 'https://unpkg.com/react-dom@18/umd/react-dom.development.js'

const DEFAULT_SNIPPET = `const { useState, useEffect } = React;

function App() {
  const [count, setCount] = useState(0);
  const [time, setTime] = useState(new Date());

  useEffect(() => {
    const timer = setInterval(() => setTime(new Date()), 1000);
    return () => clearInterval(timer);
  }, []);

  return (
    <div style={{
      minHeight: '100vh',
      display: 'flex',
      flexDirection: 'column',
      gap: '1rem',
      padding: '2rem',
      borderRadius: '1rem',
      background: 'linear-gradient(145deg,#0f172a,#111936)',
      color: '#e2e8f0'
    }}>
      <header>
        <p style={{ letterSpacing: '0.25rem', fontSize: '0.75rem', textTransform: 'uppercase', color: '#38bdf8' }}>React Sandbox</p>
        <h1 style={{ margin: 0 }}>Hello from React {React.version}</h1>
        <p style={{ color: '#94a3b8' }}>使用自定义 Hooks 与状态组合。</p>
      </header>

      <section style={{ display: 'flex', gap: '1rem', flexWrap: 'wrap' }}>
        <button
          onClick={() => setCount((prev) => prev + 1)}
          style={{
            padding: '0.75rem 1.5rem',
            borderRadius: '999px',
            background: '#38bdf8',
            border: 'none',
            color: '#0f172a',
            fontWeight: 600,
            cursor: 'pointer',
            boxShadow: '0 15px 30px rgba(56, 189, 248, 0.35)'
          }}
        >
          点我增加计数：{count}
        </button>

        <div
          style={{
            padding: '1rem 1.5rem',
            borderRadius: '1rem',
            border: '1px solid rgba(148,163,184,0.35)',
            background: 'rgba(15,23,42,0.65)'
          }}
        >
          <p style={{ margin: 0, fontSize: '0.75rem', letterSpacing: '0.1rem', color: '#94a3b8' }}>当前时间</p>
          <strong style={{ fontSize: '1.35rem' }}>{time.toLocaleTimeString()}</strong>
        </div>
      </section>
    </div>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
`

const code = ref(DEFAULT_SNIPPET)
const iframeCode = ref('')
const errorMessage = ref('')
const isCompiling = ref(false)
let compileTimer

const buildSandbox = (jsCode) => `<!doctype html>
<html lang=\"zh-CN\">
  <head>
    <meta charset=\"UTF-8\" />
    <style>
      * { box-sizing: border-box; }
      body {
        margin: 0;
        font-family: 'Inter', 'Helvetica Neue', system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
        background: #020617;
        color: #e2e8f0;
        min-height: 100vh;
      }
      #root { min-height: 100vh; }
      pre {
        background: rgba(15, 23, 42, 0.85);
        padding: 1rem;
        border-radius: 0.5rem;
        color: #f87171;
        font-family: 'JetBrains Mono', monospace;
        word-break: break-word;
      }
    </style>
  </head>
  <body>
    <div id=\"root\"></div>
    <script crossorigin src=\"${CDN_REACT}\"><\\/script>
    <script crossorigin src=\"${CDN_REACT_DOM}\"><\\/script>
    <script>
      try {
        ${jsCode}
      } catch (error) {
        document.body.innerHTML = '<pre>' + error + '</pre>'
      }
    <\\/script>
  </body>
</html>`

const scheduleCompile = () => {
  clearTimeout(compileTimer)
  const timerHost = typeof window === 'undefined' ? globalThis : window
  compileTimer = timerHost.setTimeout(() => {
    try {
      isCompiling.value = true
      const result = transform(code.value, {
        presets: ['env', 'react'],
        filename: 'preview.jsx',
      })
      iframeCode.value = buildSandbox(result.code)
      errorMessage.value = ''
    } catch (error) {
      errorMessage.value = error.message
    } finally {
      isCompiling.value = false
    }
  }, 350)
}

watch(
  code,
  () => {
    scheduleCompile()
  },
  { immediate: true }
)

const resetCode = () => {
  code.value = DEFAULT_SNIPPET
}

onBeforeUnmount(() => {
  clearTimeout(compileTimer)
})
</script>

<template>
  <div class="app">
    <header class="app__header">
      <div>
        <p class="eyebrow">Vue + React 实时演练场</p>
        <h1>React 代码编辑器</h1>
        <p class="subtitle">左侧输入 JSX，右侧立即预览 React 18 运行结果。</p>
      </div>

      <div class="header__actions">
        <button class="btn btn--ghost" type="button" @click="resetCode">恢复示例</button>
        <span class="status" :data-active="isCompiling">
          <span class="status__dot" />
          {{ isCompiling ? '编译中…' : '预览就绪' }}
        </span>
      </div>
    </header>

    <main class="workspace">
      <section class="panel">
        <div class="panel__header">
          <h2>React JSX 编辑器</h2>
          <p>支持 Hooks、JSX 与 ESNext 语法。</p>
        </div>
        <CodeEditor v-model="code" aria-label="React JSX 编辑器" />
      </section>

      <section class="panel">
        <div class="panel__header">
          <h2>实时预览</h2>
          <p>使用 Babel Standalone + ReactDOM.createRoot。</p>
        </div>

        <div class="preview-wrapper">
          <iframe
            title="React preview"
            class="preview-frame"
            sandbox="allow-scripts"
            :srcdoc="iframeCode"
          />

          <div v-if="errorMessage" class="preview-error">
            <span>编译错误：</span>
            <pre>{{ errorMessage }}</pre>
          </div>
        </div>
      </section>
    </main>
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.app__header {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 1rem;
  align-items: center;
}

.eyebrow {
  margin: 0;
  color: #38bdf8;
  font-size: 0.85rem;
  letter-spacing: 0.2rem;
  text-transform: uppercase;
}

.app__header h1 {
  margin: 0.2rem 0;
  font-size: clamp(1.5rem, 4vw, 2.25rem);
}

.subtitle {
  margin: 0;
  color: #94a3b8;
}

.header__actions {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.btn {
  appearance: none;
  border: none;
  border-radius: 999px;
  padding: 0.65rem 1.5rem;
  font-weight: 600;
  cursor: pointer;
  transition: opacity 200ms ease;
}

.btn--ghost {
  background: rgba(15, 23, 42, 0.5);
  border: 1px solid rgba(148, 163, 184, 0.35);
  color: #e2e8f0;
}

.btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.status {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.85rem;
  color: #cbd5f5;
}

.status__dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: #22c55e;
  box-shadow: 0 0 10px rgba(34, 197, 94, 0.65);
  animation: pulse 1.8s ease-in-out infinite;
}

.status[data-active='true'] .status__dot {
  background: #f59e0b;
  box-shadow: 0 0 10px rgba(245, 158, 11, 0.65);
}

@keyframes pulse {
  0% {
    transform: scale(0.9);
    opacity: 0.7;
  }
  50% {
    transform: scale(1.1);
    opacity: 1;
  }
  100% {
    transform: scale(0.9);
    opacity: 0.7;
  }
}

.workspace {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 1.5rem;
}

.panel {
  background: rgba(15, 23, 42, 0.85);
  border: 1px solid rgba(148, 163, 184, 0.2);
  border-radius: 1.25rem;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  min-height: 28rem;
}

.panel__header h2 {
  margin: 0;
  font-size: 1rem;
  text-transform: uppercase;
  letter-spacing: 0.1rem;
  color: #94a3b8;
}

.panel__header p {
  margin: 0.35rem 0 0;
  color: #cbd5f5;
  font-size: 0.9rem;
}

.preview-wrapper {
  position: relative;
  flex: 1;
  border-radius: 0.75rem;
  overflow: hidden;
  border: 1px solid rgba(148, 163, 184, 0.2);
  background: #020617;
}

.preview-frame {
  width: 100%;
  height: 100%;
  border: none;
  background: #020617;
}

.preview-error {
  position: absolute;
  inset: 1rem;
  margin: 0;
  border-radius: 0.75rem;
  background: rgba(15, 23, 42, 0.95);
  border: 1px solid rgba(248, 113, 113, 0.5);
  color: #fecaca;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  pointer-events: none;
}

.preview-error pre {
  margin: 0;
  font-family: 'JetBrains Mono', monospace;
  white-space: pre-wrap;
}
</style>
