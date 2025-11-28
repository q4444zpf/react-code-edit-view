<template>
  <div class="editor-shell" ref="editorRoot"></div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'
import { EditorState } from '@codemirror/state'
import { EditorView } from '@codemirror/view'
import { javascript } from '@codemirror/lang-javascript'
import { oneDark } from '@codemirror/theme-one-dark'
import { basicSetup } from 'codemirror'

const props = defineProps({
  modelValue: {
    type: String,
    default: '',
  },
  tabSize: {
    type: Number,
    default: 2,
  },
  ariaLabel: {
    type: String,
    default: 'React code editor',
  },
})

const emit = defineEmits(['update:modelValue'])

const editorRoot = ref(null)
let view

const createState = (value) =>
  EditorState.create({
    doc: value,
    extensions: [
      basicSetup,
      javascript({ jsx: true, typescript: false }),
      oneDark,
      EditorState.tabSize.of(props.tabSize),
      EditorView.updateListener.of((update) => {
        if (update.docChanged) {
          emit('update:modelValue', update.state.doc.toString())
        }
      }),
      EditorView.contentAttributes.of({
        'aria-label': props.ariaLabel,
        spellcheck: 'false',
        autocomplete: 'off',
      }),
      EditorView.theme({
        '&': {
          height: '100%',
          fontSize: '14px',
          backgroundColor: '#0f172a',
        },
        '.cm-content': {
          fontFamily: "'JetBrains Mono', 'Fira Code', monospace",
          caretColor: '#38bdf8',
        },
        '.cm-cursor': { borderLeftColor: '#38bdf8' },
        '.cm-selectionBackground, ::selection': {
          backgroundColor: 'rgba(56, 189, 248, 0.35)',
        },
      }),
    ],
  })

onMounted(() => {
  view = new EditorView({
    state: createState(props.modelValue),
    parent: editorRoot.value ?? undefined,
  })
})

watch(
  () => props.modelValue,
  (value) => {
    if (!view) return
    const current = view.state.doc.toString()
    if (value !== current) {
      view.dispatch({
        changes: { from: 0, to: current.length, insert: value },
      })
    }
  }
)

onBeforeUnmount(() => {
  if (view) {
    view.destroy()
    view = undefined
  }
})
</script>

<style scoped>
.editor-shell {
  height: 100%;
  width: 100%;
  border-radius: 0.75rem;
  overflow: hidden;
  border: 1px solid rgba(148, 163, 184, 0.2);
  background: radial-gradient(circle at top, rgba(56, 189, 248, 0.1), transparent);
}

.editor-shell :deep(.cm-editor) {
  height: 100%;
}

.editor-shell :deep(.cm-gutters) {
  background: #0b1324;
  border-right: 1px solid rgba(148, 163, 184, 0.2);
  color: #cbd5f5;
}

.editor-shell :deep(.cm-activeLine) {
  background-color: rgba(148, 163, 184, 0.08);
}
</style>
