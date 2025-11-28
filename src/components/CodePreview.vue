<template>
  <div class="preview-container">
    <div class="preview-header">
      <span class="preview-title">实时预览</span>
      <button 
        v-if="error" 
        @click="clearError"
        class="clear-error-btn"
      >
        清除错误
      </button>
    </div>
    <div class="preview-content">
      <div v-if="error" class="error-display">
        <h3>编译错误</h3>
        <pre>{{ error }}</pre>
      </div>
      <div 
        v-else
        ref="previewFrame" 
        class="preview-frame"
      ></div>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, onMounted, onBeforeUnmount } from 'vue'
import { transform } from '@babel/standalone'

const props = defineProps({
  code: {
    type: String,
    default: ''
  }
})

const previewFrame = ref(null)
const error = ref('')

let iframe = null

const compileAndRender = (code) => {
  if (!previewFrame.value) return

  try {
    error.value = ''

    // 使用 Babel 转换 JSX 代码
    const transformedCode = transform(code, {
      presets: ['react']
    }).code

    // 创建 iframe 用于安全隔离
    if (!iframe) {
      iframe = document.createElement('iframe')
      iframe.style.width = '100%'
      iframe.style.height = '100%'
      iframe.style.border = 'none'
      previewFrame.value.appendChild(iframe)
    }

    // 构建完整的 HTML 内容
    const htmlContent = `
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Preview</title>
  <script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"><\/script>
  <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"><\/script>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
        'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
        sans-serif;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      background: #ffffff;
    }
    #root {
      width: 100%;
      min-height: 100vh;
    }
  </style>
</head>
<body>
  <div id="root"></div>
  <script>
    try {
      // 创建模块系统模拟
      const module = { exports: {} };
      const exports = module.exports;
      const require = (name) => {
        if (name === 'react') return React;
        if (name === 'react-dom') return ReactDOM;
        return {};
      };
      
      // 执行转换后的代码
      (function(module, exports, require, React, ReactDOM) {
        ${transformedCode}
      })(module, exports, require, React, ReactDOM);
      
      // 获取导出的组件
      const Component = module.exports.default || module.exports;
      
      if (Component && typeof Component === 'function') {
        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(React.createElement(Component));
      } else if (typeof App !== 'undefined') {
        // 如果代码中定义了 App 变量
        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(React.createElement(App));
      } else {
        document.getElementById('root').innerHTML = '<div style="padding: 20px; color: #666; text-align: center;">请确保导出一个 React 组件</div>';
      }
    } catch (err) {
      document.getElementById('root').innerHTML = \`
        <div style="padding: 20px; color: #d32f2f;">
          <h3 style="margin-bottom: 10px;">运行时错误</h3>
          <pre style="margin-top: 10px; white-space: pre-wrap; background: #f5f5f5; padding: 10px; border-radius: 4px;">\${err.toString()}</pre>
          <pre style="margin-top: 10px; font-size: 12px; color: #666; background: #f5f5f5; padding: 10px; border-radius: 4px; overflow-x: auto;">\${err.stack || ''}</pre>
        </div>
      \`;
    }
  <\/script>
</body>
</html>
    `

    // 写入 iframe
    iframe.contentDocument.open()
    iframe.contentDocument.write(htmlContent)
    iframe.contentDocument.close()

  } catch (err) {
    error.value = err.toString() + '\n' + (err.stack || '')
    console.error('编译错误:', err)
  }
}

watch(() => props.code, (newCode) => {
  if (newCode) {
    compileAndRender(newCode)
  }
}, { immediate: true })

const clearError = () => {
  error.value = ''
}

onMounted(() => {
  if (props.code) {
    compileAndRender(props.code)
  }
})

onBeforeUnmount(() => {
  if (iframe) {
    previewFrame.value?.removeChild(iframe)
    iframe = null
  }
})
</script>

<style scoped>
.preview-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  background: #1e1e1e;
}

.preview-header {
  background: #252526;
  padding: 10px 15px;
  border-bottom: 1px solid #3e3e42;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.preview-title {
  color: #cccccc;
  font-size: 13px;
  font-weight: 500;
}

.clear-error-btn {
  padding: 5px 12px;
  background: #0e639c;
  color: white;
  border: none;
  border-radius: 3px;
  cursor: pointer;
  font-size: 12px;
}

.clear-error-btn:hover {
  background: #1177bb;
}

.preview-content {
  flex: 1;
  overflow: auto;
  background: #ffffff;
}

.preview-frame {
  width: 100%;
  height: 100%;
  background: #ffffff;
}

.error-display {
  padding: 20px;
  background: #1e1e1e;
  color: #f48771;
  height: 100%;
  overflow: auto;
}

.error-display h3 {
  color: #f48771;
  margin-bottom: 15px;
  font-size: 18px;
}

.error-display pre {
  white-space: pre-wrap;
  word-wrap: break-word;
  font-family: 'Courier New', monospace;
  font-size: 13px;
  line-height: 1.6;
  color: #cccccc;
}
</style>
