<template>
  <div class="app-container">
    <header class="app-header">
      <h1>React 代码编辑器</h1>
      <p class="subtitle">实时编辑并预览 React 组件</p>
    </header>
    <div class="main-content">
      <CodeEditor 
        v-model="code" 
        @update:model-value="handleCodeChange"
      />
      <CodePreview :code="code" />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import CodeEditor from './components/CodeEditor.vue'
import CodePreview from './components/CodePreview.vue'

const code = ref(`import React, { useState } from 'react';

function App() {
  const [count, setCount] = useState(0);
  const [message, setMessage] = useState('Hello React!');

  return (
    <div style={{ 
      padding: '40px', 
      textAlign: 'center',
      fontFamily: 'Arial, sans-serif'
    }}>
      <h1 style={{ color: '#61dafb', marginBottom: '20px' }}>
        {message}
      </h1>
      <div style={{ marginBottom: '20px' }}>
        <button 
          onClick={() => setCount(count + 1)}
          style={{
            padding: '10px 20px',
            fontSize: '16px',
            backgroundColor: '#61dafb',
            color: '#282c34',
            border: 'none',
            borderRadius: '5px',
            cursor: 'pointer',
            marginRight: '10px'
          }}
        >
          点击次数: {count}
        </button>
        <button 
          onClick={() => setCount(0)}
          style={{
            padding: '10px 20px',
            fontSize: '16px',
            backgroundColor: '#ff6b6b',
            color: 'white',
            border: 'none',
            borderRadius: '5px',
            cursor: 'pointer'
          }}
        >
          重置
        </button>
      </div>
      <input
        type="text"
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="输入消息..."
        style={{
          padding: '10px',
          fontSize: '16px',
          borderRadius: '5px',
          border: '2px solid #61dafb',
          width: '300px'
        }}
      />
    </div>
  );
}

export default App;`)

const handleCodeChange = (newCode) => {
  code.value = newCode
}
</script>

<style scoped>
.app-container {
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #1e1e1e;
}

.app-header {
  background: #252526;
  padding: 20px 30px;
  border-bottom: 1px solid #3e3e42;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
}

.app-header h1 {
  color: #ffffff;
  font-size: 24px;
  margin-bottom: 5px;
}

.subtitle {
  color: #cccccc;
  font-size: 14px;
}

.main-content {
  flex: 1;
  display: flex;
  overflow: hidden;
  gap: 2px;
}
</style>
