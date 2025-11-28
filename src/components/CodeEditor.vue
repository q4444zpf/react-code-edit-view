<template>
  <div class="code-editor-container">
    <div class="editor-header">
      <span class="editor-title">代码编辑器</span>
    </div>
    <div ref="editorContainer" class="editor-wrapper"></div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, onBeforeUnmount } from 'vue'
import loader from '@monaco-editor/loader'

const props = defineProps({
  modelValue: {
    type: String,
    default: ''
  }
})

const emit = defineEmits(['update:modelValue'])

const editorContainer = ref(null)
let editor = null
let monaco = null

onMounted(async () => {
  monaco = await loader.init()
  
  editor = monaco.editor.create(editorContainer.value, {
    value: props.modelValue,
    language: 'javascript',
    theme: 'vs-dark',
    automaticLayout: true,
    minimap: {
      enabled: true
    },
    fontSize: 14,
    lineNumbers: 'on',
    roundedSelection: false,
    scrollBeyondLastLine: false,
    readOnly: false,
    cursorStyle: 'line',
    wordWrap: 'on',
    formatOnPaste: true,
    formatOnType: true
  })

  // 监听编辑器内容变化
  editor.onDidChangeModelContent(() => {
    const value = editor.getValue()
    emit('update:modelValue', value)
  })
})

watch(() => props.modelValue, (newValue) => {
  if (editor && editor.getValue() !== newValue) {
    editor.setValue(newValue)
  }
})

onBeforeUnmount(() => {
  if (editor) {
    editor.dispose()
  }
})
</script>

<style scoped>
.code-editor-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  background: #1e1e1e;
  border-right: 1px solid #3e3e42;
}

.editor-header {
  background: #252526;
  padding: 10px 15px;
  border-bottom: 1px solid #3e3e42;
}

.editor-title {
  color: #cccccc;
  font-size: 13px;
  font-weight: 500;
}

.editor-wrapper {
  flex: 1;
  overflow: hidden;
}
</style>
