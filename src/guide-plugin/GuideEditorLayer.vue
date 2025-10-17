<script setup>
import { computed } from 'vue'
import { useGuide } from './useGuide'

const { state, actions, hotkeyDisplay, capabilities } = useGuide()

const sortedSteps = computed(() => state.steps)

const captureMessage = computed(() => {
  if (!state.captureNext) return ''
  return '捕获元素中：点击页面任意元素以生成新步骤，Esc 取消。'
})

const hasSteps = computed(() => state.steps.length > 0)
const canSave = computed(() => capabilities.canSave)
const canLoad = computed(() => capabilities.canLoad)
const editorEnabled = computed(() => capabilities.enableEditor !== false)
const defaultLocale = computed(() => capabilities.defaultLocale || '')

const sideOptions = [
  { label: '自动', value: '' },
  { label: '顶部', value: 'top' },
  { label: '底部', value: 'bottom' },
  { label: '左侧', value: 'left' },
  { label: '右侧', value: 'right' },
  { label: '覆盖', value: 'over' },
]

const alignOptions = [
  { label: '自动', value: '' },
  { label: '开始', value: 'start' },
  { label: '居中', value: 'center' },
  { label: '末尾', value: 'end' },
]

const findStep = (id) => state.steps.find((item) => item.id === id)

const handleTextInput = (id, field, value) => {
  const trimmed = (value ?? '').toString().trim()
  actions.updateStep(id, { [field]: trimmed ? trimmed : undefined })
}

const handleNumberInput = (id, field, value) => {
  const num = Number(value)
  if (Number.isFinite(num)) {
    actions.updateStep(id, { [field]: num })
  } else {
    actions.updateStep(id, { [field]: undefined })
  }
}

const handleSelectInput = (id, field, value, fallback) => {
  if (value) {
    actions.updateStep(id, { [field]: value })
  } else if (fallback) {
    actions.updateStep(id, { [field]: fallback })
  } else {
    actions.updateStep(id, { [field]: undefined })
  }
}

const handleScrollToggle = (id, checked) => {
  actions.updateStep(id, { scrollIntoView: checked })
}

const handleMediaField = (id, field, value) => {
  const step = findStep(id)
  const media = { ...(step?.media || {}) }
  const text = (value ?? '').toString().trim()
  if (text) {
    media[field] = text
  } else {
    delete media[field]
  }
  if (!media.type && !media.src) {
    actions.updateStep(id, { media: undefined })
  } else {
    actions.updateStep(id, { media })
  }
}
</script>

<template>
  <teleport v-if="editorEnabled" to="body">
    <div class="guide-layer" aria-live="polite">
      <button
        v-if="!state.isEditing"
        type="button"
        class="guide-toggle"
        @click="actions.toggleEditing(true)"
      >
        🎯 引导编辑器
        <span class="hotkey">{{ hotkeyDisplay }}</span>
      </button>

      <section v-else class="guide-panel">
        <header>
          <div>
            <h2>引导编辑器</h2>
            <p>当前路由：{{ state.activeRouteKey || '未知' }}</p>
          </div>
          <button type="button" class="close" @click="actions.toggleEditing(false)">
            退出
          </button>
        </header>

        <div class="panel-body">
          <aside class="controls">
            <p class="status" v-if="state.statusMessage">{{ state.statusMessage }}</p>
            <p class="status" v-if="state.lastSavedAt">
              上次保存：{{ state.lastSavedAt }}
            </p>
            <div class="control-row">
              <button
                type="button"
                @click="state.captureNext ? actions.cancelCapture() : actions.enterCapture()"
              >
                {{ state.captureNext ? '取消捕获' : '添加步骤' }}
              </button>
              <button
                type="button"
                @click="actions.play('editor')"
                :disabled="!hasSteps || state.captureNext"
              >
                播放
              </button>
              <button type="button" @click="actions.stop" :disabled="!state.isPlaying">
                停止
              </button>
            </div>
            <div class="control-row">
              <button
                type="button"
                @click="actions.save"
                :disabled="state.captureNext || !state.dirty || !canSave"
                :title="canSave ? '' : '未配置 saveSteps，当前只保存在内存中'"
              >
                保存
              </button>
              <button
                type="button"
                @click="actions.reload"
                :disabled="state.captureNext || !canLoad"
                :title="canLoad ? '' : '未配置 loadSteps，无法重新加载'"
              >
                重新加载
              </button>
            </div>
            <p class="hint">热键 {{ hotkeyDisplay }} 可快速开关编辑器。</p>
            <p class="hint">捕获时可按 Esc 取消。</p>
            <p class="hint" v-if="!canSave">提示：未配置保存函数，步骤仅保存在内存中。</p>
            <p class="hint" v-if="!canLoad">提示：未配置加载函数，刷新页面时需要手动恢复步骤。</p>
          </aside>

          <section class="steps">
            <header>
              <h3>步骤列表 ({{ state.steps.length }})</h3>
              <p v-if="!hasSteps">暂无步骤，点击“添加步骤”后选择页面元素。</p>
            </header>

            <ul v-if="hasSteps">
              <li
                v-for="step in sortedSteps"
                :key="step.id"
                :class="{ active: state.selectedStepId === step.id }"
              >
                <div class="step-header">
                  <button type="button" class="step-select" @click="actions.selectStep(step.id)">
                    {{ step.title || '未命名步骤' }}
                  </button>
                  <div class="step-actions">
                    <button type="button" @click="actions.moveStep(step.id, -1)">上移</button>
                    <button type="button" @click="actions.moveStep(step.id, 1)">下移</button>
                    <button type="button" class="danger" @click="actions.removeStep(step.id)">
                      删除
                    </button>
                  </div>
                </div>
                <label>
                  标题
                  <input
                    type="text"
                    :value="step.title"
                    @input="actions.updateStep(step.id, { title: $event.target.value })"
                    placeholder="步骤标题"
                  />
                </label>
                <label>
                  描述
                  <textarea
                    rows="2"
                    :value="step.description"
                    @input="actions.updateStep(step.id, { description: $event.target.value })"
                    placeholder="为气泡提示添加描述"
                  />
                </label>
                <details class="advanced">
                  <summary>高级设置</summary>
                  <div class="advanced-grid">
                    <div class="read-only-field">
                      <span class="label">引导类型</span>
                      <span class="value">Popover</span>
                    </div>
                    <label>
                      Popover Side
                      <select
                        :value="step.side || ''"
                        @change="handleSelectInput(step.id, 'side', $event.target.value)"
                      >
                        <option
                          v-for="option in sideOptions"
                          :key="option.value || 'auto'"
                          :value="option.value"
                        >
                          {{ option.label }}
                        </option>
                      </select>
                    </label>
                    <label>
                      Popover Align
                      <select
                        :value="step.align || ''"
                        @change="handleSelectInput(step.id, 'align', $event.target.value)"
                      >
                        <option
                          v-for="option in alignOptions"
                          :key="option.value || 'auto'"
                          :value="option.value"
                        >
                          {{ option.label }}
                        </option>
                      </select>
                    </label>
                    <label class="checkbox">
                      <input
                        type="checkbox"
                        :checked="step.scrollIntoView !== false"
                        @change="handleScrollToggle(step.id, $event.target.checked)"
                      />
                      自动滚动到目标元素
                    </label>
                    <label>
                      延迟 (ms)
                      <input
                        type="number"
                        min="0"
                        :value="typeof step.delay === 'number' ? step.delay : ''"
                        @input="handleNumberInput(step.id, 'delay', $event.target.value)"
                        placeholder="0"
                      />
                    </label>
                    <label>
                      高亮边距 (px)
                      <input
                        type="number"
                        min="0"
                        :value="typeof step.highlightPadding === 'number' ? step.highlightPadding : ''"
                        @input="handleNumberInput(step.id, 'highlightPadding', $event.target.value)"
                        placeholder="默认"
                      />
                    </label>
                    <label>
                      遮罩透明度 (0-1)
                      <input
                        type="number"
                        step="0.05"
                        min="0"
                        max="1"
                        :value="typeof step.overlayOpacity === 'number' ? step.overlayOpacity : ''"
                        @input="handleNumberInput(step.id, 'overlayOpacity', $event.target.value)"
                        placeholder="默认"
                      />
                    </label>
                    <label>
                      下一步按钮
                      <input
                        type="text"
                        :value="step.nextBtnText || ''"
                        @input="handleTextInput(step.id, 'nextBtnText', $event.target.value)"
                        placeholder="默认文案"
                      />
                    </label>
                    <label>
                      上一步按钮
                      <input
                        type="text"
                        :value="step.prevBtnText || ''"
                        @input="handleTextInput(step.id, 'prevBtnText', $event.target.value)"
                        placeholder="默认文案"
                      />
                    </label>
                    <label>
                      完成按钮
                      <input
                        type="text"
                        :value="step.doneBtnText || ''"
                        @input="handleTextInput(step.id, 'doneBtnText', $event.target.value)"
                        placeholder="默认文案"
                      />
                    </label>
                    <label>
                      自动操作
                      <input
                        type="text"
                        :value="step.action || ''"
                        @input="handleTextInput(step.id, 'action', $event.target.value)"
                        placeholder="如 click / focus"
                      />
                    </label>
                    <label>
                      语言
                      <input
                        type="text"
                        :value="step.locale || ''"
                        @input="handleTextInput(step.id, 'locale', $event.target.value)"
                        :placeholder="defaultLocale || 'zh-CN'"
                      />
                    </label>
                    <div class="media-fields">
                      <label>
                        媒体类型
                        <input
                          type="text"
                          :value="step.media?.type || ''"
                          @input="handleMediaField(step.id, 'type', $event.target.value)"
                          placeholder="image / video"
                        />
                      </label>
                      <label>
                        媒体地址
                        <input
                          type="text"
                          :value="step.media?.src || ''"
                          @input="handleMediaField(step.id, 'src', $event.target.value)"
                          placeholder="/assets/guide/demo.png"
                        />
                      </label>
                    </div>
                    <p class="hint-inline">显示条件已固定为元素存在 (when.exists)。</p>
                  </div>
                </details>
                <p class="selector">定位：<code>{{ step.selector }}</code></p>
              </li>
            </ul>
          </section>
        </div>
      </section>

      <div v-if="captureMessage" class="capture-banner">{{ captureMessage }}</div>
    </div>
  </teleport>
</template>

<style scoped>
.guide-layer {
  position: fixed;
  right: 1.5rem;
  bottom: 1.5rem;
  z-index: 9999;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  pointer-events: none;
}

.guide-toggle {
  pointer-events: auto;
  padding: 0.75rem 1.25rem;
  border-radius: 999px;
  background: rgba(79, 70, 229, 0.9);
  color: #fff;
  border: none;
  font-weight: 600;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  box-shadow: 0 12px 24px rgba(67, 56, 202, 0.35);
}

.hotkey {
  font-size: 0.85rem;
  padding: 0.15rem 0.5rem;
  border-radius: 6px;
  background: rgba(255, 255, 255, 0.2);
}

.guide-panel {
  pointer-events: auto;
  width: min(420px, calc(100vw - 2rem));
  border-radius: 20px;
  background: #ffffff;
  box-shadow: 0 24px 65px rgba(15, 23, 42, 0.25);
  padding: 1.5rem;
  display: grid;
  gap: 1.25rem;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 1rem;
}

header h2 {
  font-size: 1.2rem;
  margin-bottom: 0.35rem;
}

header p {
  font-size: 0.85rem;
  color: rgba(15, 23, 42, 0.65);
}

.close {
  background: rgba(148, 163, 184, 0.25);
  border: none;
  border-radius: 999px;
  padding: 0.35rem 0.9rem;
  cursor: pointer;
}

.panel-body {
  display: grid;
  gap: 1.25rem;
}

.controls {
  border-radius: 14px;
  background: rgba(219, 234, 254, 0.45);
  padding: 1rem;
  display: grid;
  gap: 0.75rem;
}

.control-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.controls button {
  padding: 0.45rem 0.9rem;
  border-radius: 10px;
  border: none;
  cursor: pointer;
  background: rgba(59, 130, 246, 0.9);
  color: #fff;
  font-weight: 600;
}

.controls button:disabled {
  cursor: not-allowed;
  opacity: 0.6;
}

.hint {
  font-size: 0.75rem;
  color: rgba(37, 99, 235, 0.7);
}

.status {
  font-size: 0.8rem;
  color: rgba(37, 99, 235, 0.85);
}

.steps {
  display: grid;
  gap: 0.75rem;
}

.steps header h3 {
  font-size: 1rem;
}

.steps ul {
  display: grid;
  gap: 0.75rem;
  max-height: 320px;
  overflow: auto;
  padding-right: 0.25rem;
}

li {
  border-radius: 12px;
  border: 1px solid rgba(203, 213, 225, 0.9);
  padding: 0.75rem;
  background: rgba(248, 250, 252, 0.95);
  display: grid;
  gap: 0.5rem;
}

li.active {
  border-color: rgba(79, 70, 229, 0.6);
  box-shadow: 0 0 0 2px rgba(129, 140, 248, 0.4);
}

.advanced {
  border: 1px solid rgba(148, 163, 184, 0.35);
  border-radius: 10px;
  background: rgba(226, 232, 240, 0.35);
  padding: 0.35rem 0.6rem;
}

.advanced summary {
  cursor: pointer;
  font-weight: 600;
  color: rgba(30, 41, 59, 0.75);
}

.advanced-grid {
  display: grid;
  gap: 0.6rem;
  margin-top: 0.6rem;
}

.advanced-grid label {
  display: grid;
  gap: 0.35rem;
  font-size: 0.8rem;
  color: rgba(15, 23, 42, 0.75);
}

.advanced-grid input,
.advanced-grid select {
  border-radius: 8px;
  border: 1px solid rgba(148, 163, 184, 0.7);
  padding: 0.35rem 0.5rem;
  font-size: 0.85rem;
}

.checkbox {
  display: flex;
  align-items: center;
  gap: 0.45rem;
}

.checkbox input[type='checkbox'] {
  width: 16px;
  height: 16px;
}

.media-fields {
  display: grid;
  gap: 0.5rem;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
}

.hint-inline {
  font-size: 0.75rem;
  color: rgba(37, 99, 235, 0.7);
}

.read-only-field {
  display: grid;
  gap: 0.25rem;
  font-size: 0.8rem;
  color: rgba(15, 23, 42, 0.75);
}

.read-only-field .value {
  padding: 0.35rem 0.5rem;
  border-radius: 8px;
  background: rgba(226, 232, 240, 0.6);
  border: 1px solid rgba(148, 163, 184, 0.4);
  font-weight: 600;
}

.step-header {
  display: flex;
  justify-content: space-between;
  gap: 0.75rem;
  align-items: center;
}

.step-select {
  text-align: left;
  flex: 1;
  border: none;
  background: transparent;
  font-weight: 600;
  cursor: pointer;
}

.step-actions {
  display: flex;
  gap: 0.35rem;
}

.step-actions button {
  background: rgba(148, 163, 184, 0.35);
  border: none;
  border-radius: 8px;
  padding: 0.2rem 0.6rem;
  font-size: 0.75rem;
  cursor: pointer;
}

.step-actions .danger {
  background: rgba(248, 113, 113, 0.25);
  color: #b91c1c;
}

label {
  display: grid;
  gap: 0.35rem;
  font-size: 0.8rem;
  color: rgba(15, 23, 42, 0.75);
}

input,
textarea {
  border-radius: 8px;
  border: 1px solid rgba(148, 163, 184, 0.7);
  padding: 0.4rem 0.6rem;
  font-size: 0.85rem;
  font-family: inherit;
}

.selector {
  font-size: 0.75rem;
  color: rgba(71, 85, 105, 0.8);
  word-break: break-all;
}

.capture-banner {
  pointer-events: none;
  align-self: flex-end;
  background: rgba(59, 130, 246, 0.15);
  border: 1px solid rgba(59, 130, 246, 0.35);
  padding: 0.5rem 1rem;
  border-radius: 12px;
  font-size: 0.85rem;
  color: rgba(30, 64, 175, 0.95);
}

@media (max-width: 640px) {
  .guide-layer {
    right: 0.75rem;
    bottom: 0.75rem;
  }

  .guide-panel {
    width: calc(100vw - 1.5rem);
    max-height: calc(100vh - 3rem);
    overflow: auto;
  }

  .media-fields {
    grid-template-columns: 1fr;
  }
}
</style>
