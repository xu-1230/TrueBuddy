<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { Collection, Document, EditPen, Monitor } from '@element-plus/icons-vue'

const features = [
  { name: '教案模板', detail: '沿用熟悉的模板，生成一份新教案。', icon: Document },
  { name: '作业批改', detail: '逐题评分，为每份作业写下反馈。', icon: EditPen },
  { name: '课程知识库', detail: '汇集课程资料，提问时追溯原文。', icon: Collection },
  { name: '演讲与会议', detail: '从演示文稿到讲稿，衔接课堂表达。', icon: Monitor },
]

const active = ref(0)
const current = computed(() => features[active.value])
const showcase = ref(null)
let timer
let motionQuery

function schedule() {
  clearTimeout(timer)
  if (
    !showcase.value || document.hidden || motionQuery?.matches ||
    showcase.value?.matches(':focus-within, :hover')
  ) return
  timer = setTimeout(() => select((active.value + 1) % features.length), 6800)
}

function select(index) {
  active.value = index
  schedule()
}

function focusTab(event, index) {
  let target
  if (event.key === 'ArrowRight') target = Math.min(index + 1, features.length - 1)
  else if (event.key === 'ArrowLeft') target = Math.max(index - 1, 0)
  else return
  event.preventDefault()
  select(target)
  event.currentTarget.parentElement.children[target].focus()
}

function stop() {
  clearTimeout(timer)
}

function onFocusOut(event) {
  if (!showcase.value.contains(event.relatedTarget)) {
    // focusout 回调执行时，:focus-within 可能仍为真，等焦点迁移后再恢复轮播。
    queueMicrotask(schedule)
  }
}

onMounted(() => {
  motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
  motionQuery.addEventListener('change', schedule)
  document.addEventListener('visibilitychange', schedule)
  schedule()
})

onBeforeUnmount(() => {
  stop()
  motionQuery?.removeEventListener('change', schedule)
  document.removeEventListener('visibilitychange', schedule)
})
</script>

<template>
  <section
    ref="showcase"
    class="cover"
    aria-label="教学工作台功能预览"
    @mouseenter="stop"
    @mouseleave="schedule"
    @focusin="stop"
    @focusout="onFocusOut"
  >
    <div class="cover__sheet">
      <header class="cover__title">
        <p class="cover__imprint" lang="en"><i aria-hidden="true" /> TEACHING STUDIO</p>
        <h2>让灵感，<br /><em>走进课堂。</em></h2>
        <p class="cover__summary">从备课到授课，你的 AI 教学搭档。</p>
      </header>
      <i class="cover__cross" aria-hidden="true" />
      <div class="cover__art" aria-hidden="true"></div>
    </div>
    <div class="cover__index">
      <div
        id="feature-preview"
        class="feature"
        role="tabpanel"
        :aria-labelledby="`feature-tab-${active}`"
      >
        <span class="feature__icon"><el-icon :size="20"><component :is="current.icon" /></el-icon></span>
        <div class="feature__copy">
          <div class="feature__heading"><h3>{{ current.name }}</h3><span>0{{ active + 1 }} / 04</span></div>
          <p>{{ current.detail }}</p>
        </div>
      </div>
      <div class="feature-tabs" role="tablist" aria-label="选择功能预览">
        <button
          v-for="(item, index) in features"
          :id="`feature-tab-${index}`"
          :key="item.name"
          type="button"
          role="tab"
          :aria-label="item.name"
          :aria-selected="index === active"
          aria-controls="feature-preview"
          :tabindex="index === active ? 0 : -1"
          @click="select(index)"
          @keydown="focusTab($event, index)"
        ><span /></button>
      </div>
    </div>
  </section>
</template>

<style scoped>
.cover {
  --cover-ink: #271e64;
  --cover-cream: #fffdf0;
  --cover-yellow: #e9ec9f;
  display: flex;
  flex-direction: column;
  min-width: 0;
  overflow: hidden;
  isolation: isolate;
  color: var(--cover-cream);
  background: var(--cover-ink);
  border-radius: 16px;
}
.cover__sheet {
  position: relative;
  flex: 1;
  display: flex;
  flex-direction: column;
  isolation: isolate;
  min-height: clamp(440px, 65vh, 740px);
  overflow: hidden;
  background-image:
    linear-gradient(#d4d7ff08 1px, transparent 1px),
    linear-gradient(90deg, #d4d7ff08 1px, transparent 1px);
  background-size: 38px 38px;
}
.cover__title {
  position: relative;
  z-index: 1;
  padding: clamp(24px, 3vw, 48px) clamp(25px, 3.25vw, 60px) 0;
}
.cover__imprint {
  display: flex;
  align-items: center;
  gap: 9px;
  color: #eeeec9;
  font: 500 10px/1.5 var(--font-mono);
  letter-spacing: .19em;
}
.cover__imprint i {
  width: 7px;
  height: 7px;
  background: var(--cover-yellow);
  border-radius: 2px;
  transform: rotate(45deg);
}
.cover__title h2 {
  margin: clamp(17px, 2.4vh, 30px) 0 13px;
  font: 600 clamp(44px, 4.7vw, 79px)/1.15 var(--font-serif);
  letter-spacing: -.07em;
}
.cover__title em { color: var(--cover-yellow); font-style: normal; }
.cover__summary { color: #e0ddf4; font-size: 14px; line-height: 1.65; letter-spacing: .045em; }

.cover__cross {
  position: absolute;
  top: clamp(26px, 3vw, 48px);
  right: clamp(25px, 3.25vw, 60px);
  width: 15px;
  height: 15px;
  color: #c6c1e8;
  background: linear-gradient(currentColor, currentColor) center / 100% 1px no-repeat,
    linear-gradient(currentColor, currentColor) center / 1px 100% no-repeat;
}

.cover__art {
  flex: 1;
  min-height: clamp(200px, 27vh, 340px);
  margin: 0 3% 8px;
  background: url('@/assets/login/orbit-book.webp') center / contain no-repeat;
  mask-image: linear-gradient(to bottom, transparent, #000 9%, #000 90%, transparent);
}

.cover__index {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-inline: clamp(24px, 3.25vw, 60px);
  padding-block: 21px 25px;
  border-top: 1px solid #c3baf24d;
}
.feature { display: flex; align-items: center; gap: 14px; min-width: 0; }
.feature__icon {
  display: grid;
  place-items: center;
  width: 42px;
  height: 42px;
  flex-shrink: 0;
  color: #f3f1d2;
  background: #ffffff0a;
  border: 1px solid #c3baf24d;
  border-radius: 10px;
}
.feature__heading { display: flex; align-items: baseline; gap: 12px; }
.feature__heading h3 {
  font: 600 15px/1.5 var(--font-sans);
  letter-spacing: .04em;
}
.feature__heading span { font: 10px/1 var(--font-mono); letter-spacing: .08em; color: #c4c0dc; }
.feature__copy p { margin-top: 3px; color: #cdc9e6; font-size: 12px; line-height: 1.6; }

.feature-tabs { display: flex; align-items: center; }
.feature-tabs button {
  display: grid;
  place-items: center;
  border: 0;
  min-width: 16px;
  height: 36px;
  padding-inline: 4px;
  background: transparent;
  cursor: pointer;
}
.feature-tabs span { display: block; width: 5px; height: 5px; border-radius: 4px; background: #a9a4ca; }
.feature-tabs [aria-selected="true"] span { width: 21px; background: var(--cover-yellow); }
.feature-tabs button:focus-visible { outline: 2px solid var(--cover-yellow); outline-offset: 1px; }

@media (min-width: 701px) and (max-width: 1010px) {
  .cover__index { flex-wrap: wrap; }
}
@media (max-width: 700px) {
  .cover { border-radius: 12px; }
  .cover__sheet { min-height: 225px; }
  .cover__title { padding: 24px 20px 0; }
  .cover__title h2 { font-size: clamp(28px, 8vw, 36px); line-height: 1.2; margin: 14px 0 10px; }
  .cover__summary { max-width: 12em; font-size: 12px; }
  .cover__art {
    position: absolute;
    z-index: -1;
    inset: 16% 0 0 46%;
    min-height: 0;
    margin: 0;
    mask-image: linear-gradient(to right, transparent, #000 28%);
  }
  .cover__cross { top: 24px; right: 22px; }
  .cover__index { padding-block: 13px; margin-inline: 20px; }
  .feature { gap: 9px; }
  .feature__icon { width: 33px; height: 33px; border-radius: 7px; }
  .feature__heading h3 { font-size: 13px; }
  .feature__copy p { font-size: 11px; }
  .feature-tabs button { min-width: 13px; padding-inline: 3px; }
  .feature-tabs [aria-selected="true"] span { width: 14px; }
}
</style>
