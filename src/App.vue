<template>
  <div class="app-container">
    <header class="app-header">
      <h1>React 代码编辑器和预览</h1>
      <div class="header-actions">
        <button @click="resetCode" class="action-btn">重置示例</button>
      </div>
    </header>
    
    <div class="main-content">
      <div class="editor-panel">
        <div class="panel-header">
          <h3>代码编辑器</h3>
          <span class="language-tag">JSX</span>
        </div>
        <CodeEditor 
          v-model="code" 
          language="javascript"
        />
      </div>
      
      <div class="resize-handle" @mousedown="startResize"></div>
      
      <div class="preview-panel" :style="{ width: previewWidth + '%' }">
        <ReactPreview :code="code" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import CodeEditor from './components/CodeEditor.vue'
import ReactPreview from './components/ReactPreview.vue'

const defaultCode = `function App() {
  const [count, setCount] = React.useState(0);

  return (
    <div style={{
      display: 'flex',
      flexDirection: 'column',
      alignItems: 'center',
      justifyContent: 'center',
      minHeight: '300px',
      fontFamily: 'Arial, sans-serif'
    }}>
      <h1 style={{ color: '#333', marginBottom: '20px' }}>
        React 计数器示例
      </h1>
      <div style={{
        fontSize: '48px',
        fontWeight: 'bold',
        color: '#007bff',
        margin: '20px 0'
      }}>
        {count}
      </div>
      <div style={{ display: 'flex', gap: '10px' }}>
        <button 
          onClick={() => setCount(count + 1)}
          style={{
            padding: '10px 20px',
            fontSize: '16px',
            backgroundColor: '#28a745',
            color: 'white',
            border: 'none',
            borderRadius: '5px',
            cursor: 'pointer'
          }}
        >
          增加
        </button>
        <button 
          onClick={() => setCount(count - 1)}
          style={{
            padding: '10px 20px',
            fontSize: '16px',
            backgroundColor: '#dc3545',
            color: 'white',
            border: 'none',
            borderRadius: '5px',
            cursor: 'pointer'
          }}
        >
          减少
        </button>
        <button 
          onClick={() => setCount(0)}
          style={{
            padding: '10px 20px',
            fontSize: '16px',
            backgroundColor: '#6c757d',
            color: 'white',
            border: 'none',
            borderRadius: '5px',
            cursor: 'pointer'
          }}
        >
          重置
        </button>
      </div>
    </div>
  );
}`

const code = ref(defaultCode)
const previewWidth = ref(50)
const isResizing = ref(false)

const resetCode = () => {
  code.value = defaultCode
}

const startResize = (e) => {
  isResizing.value = true
  const startX = e.clientX
  const startWidth = previewWidth.value

  const onMouseMove = (e) => {
    if (!isResizing.value) return
    
    const deltaX = e.clientX - startX
    const containerWidth = window.innerWidth
    const deltaPercent = (deltaX / containerWidth) * 100
    
    let newWidth = startWidth - deltaPercent
    newWidth = Math.max(30, Math.min(70, newWidth))
    
    previewWidth.value = newWidth
  }

  const onMouseUp = () => {
    isResizing.value = false
    document.removeEventListener('mousemove', onMouseMove)
    document.removeEventListener('mouseup', onMouseUp)
  }

  document.addEventListener('mousemove', onMouseMove)
  document.addEventListener('mouseup', onMouseUp)
}
</script>

<style scoped>
.app-container {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #f8f9fa;
}

.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 24px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.app-header h1 {
  margin: 0;
  font-size: 24px;
  font-weight: 600;
}

.header-actions {
  display: flex;
  gap: 12px;
}

.action-btn {
  padding: 8px 16px;
  background: rgba(255, 255, 255, 0.2);
  color: white;
  border: 1px solid rgba(255, 255, 255, 0.3);
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
  backdrop-filter: blur(10px);
}

.action-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: translateY(-1px);
}

.main-content {
  flex: 1;
  display: flex;
  overflow: hidden;
  gap: 0;
}

.editor-panel {
  flex: 1;
  display: flex;
  flex-direction: column;
  background: #1e1e1e;
  overflow: hidden;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 20px;
  background: #2d2d2d;
  border-bottom: 1px solid #404040;
}

.panel-header h3 {
  margin: 0;
  font-size: 14px;
  color: #ccc;
  font-weight: 500;
}

.language-tag {
  padding: 4px 12px;
  background: #007bff;
  color: white;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 600;
}

.resize-handle {
  width: 4px;
  background: #dee2e6;
  cursor: col-resize;
  transition: background 0.2s;
  position: relative;
}

.resize-handle:hover {
  background: #007bff;
}

.resize-handle::before {
  content: '';
  position: absolute;
  left: -4px;
  right: -4px;
  top: 0;
  bottom: 0;
}

.preview-panel {
  display: flex;
  flex-direction: column;
  min-width: 30%;
  max-width: 70%;
  box-shadow: -2px 0 8px rgba(0, 0, 0, 0.1);
}
</style>
