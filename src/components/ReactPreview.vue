<template>
  <div class="preview-container">
    <div class="preview-header">
      <h3>预览</h3>
      <button @click="refreshPreview" class="refresh-btn">刷新</button>
    </div>
    <div class="preview-content">
      <div v-if="error" class="error-message">
        <h4>错误:</h4>
        <pre>{{ error }}</pre>
      </div>
      <div v-else ref="previewContainer" class="react-container"></div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'
import * as Babel from '@babel/standalone'
import React from 'react'
import ReactDOM from 'react-dom/client'

const props = defineProps({
  code: {
    type: String,
    default: ''
  }
})

const previewContainer = ref(null)
const error = ref(null)
let reactRoot = null

const transformCode = (code) => {
  try {
    // 使用Babel转换JSX代码
    const transformed = Babel.transform(code, {
      presets: ['react', 'es2015']
    }).code

    return transformed
  } catch (err) {
    throw new Error(`代码转换错误: ${err.message}`)
  }
}

const renderReactComponent = () => {
  if (!previewContainer.value) return

  error.value = null

  try {
    // 清理之前的渲染
    if (reactRoot) {
      reactRoot.unmount()
    }

    if (!props.code.trim()) {
      return
    }

    // 转换代码
    const transformedCode = transformCode(props.code)

    // 创建一个函数来执行转换后的代码
    const executeCode = new Function('React', 'ReactDOM', `
      ${transformedCode}
      return App;
    `)

    // 执行代码获取组件
    const AppComponent = executeCode(React, ReactDOM)

    // 渲染React组件
    reactRoot = ReactDOM.createRoot(previewContainer.value)
    reactRoot.render(React.createElement(AppComponent))

  } catch (err) {
    error.value = err.message
    console.error('预览错误:', err)
  }
}

const refreshPreview = () => {
  renderReactComponent()
}

// 监听代码变化，延迟渲染以避免频繁更新
let timer = null
watch(() => props.code, () => {
  if (timer) clearTimeout(timer)
  timer = setTimeout(() => {
    renderReactComponent()
  }, 500)
})

onMounted(() => {
  renderReactComponent()
})
</script>

<style scoped>
.preview-container {
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  background: #fff;
}

.preview-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 20px;
  background: #f5f5f5;
  border-bottom: 1px solid #e0e0e0;
}

.preview-header h3 {
  margin: 0;
  font-size: 16px;
  color: #333;
}

.refresh-btn {
  padding: 6px 16px;
  background: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.3s;
}

.refresh-btn:hover {
  background: #0056b3;
}

.preview-content {
  flex: 1;
  overflow: auto;
  padding: 20px;
}

.react-container {
  width: 100%;
  height: 100%;
}

.error-message {
  background: #fee;
  border: 1px solid #fcc;
  border-radius: 4px;
  padding: 16px;
  color: #c33;
}

.error-message h4 {
  margin: 0 0 8px 0;
  color: #a00;
}

.error-message pre {
  margin: 0;
  white-space: pre-wrap;
  word-wrap: break-word;
  font-family: 'Courier New', monospace;
  font-size: 13px;
}
</style>
