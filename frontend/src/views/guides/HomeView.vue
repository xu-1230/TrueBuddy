<script setup>
import { onMounted, onBeforeUnmount, nextTick, ref, reactive, computed } from 'vue'
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
import { CircleCheck, Refresh, VideoPause, VideoPlay } from '@element-plus/icons-vue'
import { useSmoothScroll } from '../../composables/useSmoothScroll'
import NavbarItem from '../../components/NavbarItem.vue'
import HeroParticles from './components/HeroParticles.vue'
import visionPlate from '../../assets/vision-proof.jpg'
import railStep1 from '../../assets/rail-step-1.jpg'
import railStep2 from '../../assets/rail-step-2.jpg'
import railStep3 from '../../assets/rail-step-3.jpg'
import railStep4 from '../../assets/rail-step-4.jpg'
import railStep5 from '../../assets/rail-step-5.jpg'
import featPlan from '../../assets/feat-plan.jpg'
import featGrading from '../../assets/feat-grading.jpg'
import featAvatar from '../../assets/feat-avatar.jpg'

gsap.registerPlugin(ScrollTrigger)

const { refresh, scrollTo } = useSmoothScroll()

/* ==========================================================================
   06 / 07 常见疑问（FAQ 版式，参考 karot questions 区块）
   每条问答分「常显」与「可折叠」两组，中间用一条批注线隔开；
   可折叠行点击开合，展开时答案字符逐个浮现（CSS 过渡 + --i 延迟）。
   ========================================================================== */
const generalFaqs = [
  { q: 'TrueBuddy 是什么？', a: '覆盖备课、课堂、批改与学情的全流程 AI 教学工作流平台。' },
  { q: '怎么开始？', a: '注册账号进入工作台，跟着引导三步即可创建你的第一份备课任务。' },
]
const generalFaqsMore = [
  { q: '我可以通过 TrueBuddy 处理我的日常任务吗？', a: '可以，备课、批改、学情分析等日常教学任务都能在 TrueBuddy 里完成。' },
  { q: '如果我遇到困难怎么办？', a: '随时联系我们的支持团队，我们会第一时间帮你处理。' },
  { q: '我应该怎么关注你们？', a: '关注官网动态与社区渠道，新功能与教程都会第一时间同步。' },
]

/** 当前展开的可折叠行：组名 → 组内索引集合（reactive Set，add/delete 即响应） */
const openSets = { general: reactive(new Set()) }

function toggleFaq(group, idx) {
  const set = openSets[group]
  if (set.has(idx)) set.delete(idx)
  else set.add(idx)
}

/** 问答文案逐字拆成 span：中文逐字、空格换成不塌陷的 nbsp */
function splitChars(text) {
  return Array.from(text).map((ch) => (ch === ' ' ? '\u00A0' : ch))
}

const sections = [
  { id: 'hero', label: '首页', en: 'HOME' },
  { id: 'shift', label: '转折', en: 'SHIFT' },
  { id: 'vision', label: '核心理念', en: 'VISION' },
  { id: 'ai', label: 'AI 助手', en: 'ASSISTANT' },
  { id: 'rail', label: 'AI 工作流', en: 'WORKFLOW' },
  { id: 'docs', label: '核心功能', en: 'FEATURES' },
  { id: 'faq', label: '常见疑问', en: 'FAQ' },
  { id: 'start', label: '开始使用', en: 'START' },
]

/** 本页创建的全部 ScrollTrigger：卸载时只回收这些，不再全局清空 */
let triggers = []

/** 登记本页的 ScrollTrigger（含挂在补间上的），返回原实例便于链式写法 */
function track(trigger) {
  if (trigger) triggers.push(trigger)
  return trigger
}

onMounted(async () => {
  await nextTick()
  setupAnimations()
  setupRail()
  setupScan()
  setupShift()
  setupStrip()
  setupMagnet()
  setupFaq()
  refresh()
})

/** 章节入场动画 + 装饰层视差 */
function setupAnimations() {
  const stages = Array.from(document.querySelectorAll('[data-section]'))

  // ① 每个章节一条与滚动进度绑定的时间线（整页连续滚动，不做整屏吸附与钉住）：
  //    区间 = 该章节「进入视口底部 → 完全离开视口顶部」，中线 = 章节居中于视口的时刻；
  //    前半段随滚动进场，后半段随滚动退场，
  //    同一章节内各组元素的起手时序与退出幅度各不相同，这就是「元素之间的配合」。
  stages.forEach((sec, si) => {
    const pick = (sel) => Array.from(sec.querySelectorAll(sel))

    const words = pick('[data-reveal-word]')
    const lines = pick('[data-reveal-line]')
    const items = pick('[data-reveal-item]')
    const zooms = pick('[data-zoom]')
    const softFades = pick('[data-fade-in]')
    const fades = pick('[data-fade-out]')
    const counters = pick('[data-count]')
    const parallax = pick('[data-parallax]')

    // 终幕（最后一个章节）专属：只进场、永不退场。
    // 通用时间线的退场段在「滚到底」之前就会播完——终幕恰好是最后一屏，
    // 滚动到底 = 时间线走满，若沿用退场，标题在读到之前就已淡出消失。
    if (si === stages.length - 1) {
      const tl = gsap.timeline({
        defaults: { ease: 'power2.out' },
        scrollTrigger: {
          trigger: sec,
          start: 'top bottom',
          end: 'bottom bottom',
          scrub: 1,
        },
      })
      if (words.length) {
        tl.fromTo(
          words,
          { yPercent: 120, opacity: 0 },
          { yPercent: 0, opacity: 1, duration: 0.35, stagger: 0.06 },
          0,
        )
      }
      if (lines.length) {
        tl.fromTo(
          lines,
          { y: 30, opacity: 0 },
          { y: 0, opacity: 1, duration: 0.25, stagger: 0.08 },
          0.08,
        )
      }
      if (items.length) {
        tl.fromTo(
          items,
          { y: 44, opacity: 0 },
          { y: 0, opacity: 1, duration: 0.25, stagger: 0.08 },
          0.18,
        )
      }
      if (softFades.length) {
        tl.fromTo(softFades, { opacity: 0 }, { opacity: 1, duration: 0.2 }, 0.32)
      }
      track(tl.scrollTrigger)
      return
    }

    // MID 处正好是该章节居中的时刻：时间线中线与滚动中线重合
    const MID = 1.6
    const OUT = MID // 退出段与进场段等长，保证与 100vh 的滚动区间一一对应

    const tl = gsap.timeline({
      scrollTrigger: {
        trigger: sec,
        start: 'top bottom',
        end: 'bottom top',
        scrub: 1,
      },
    })

    /* ---------------- 进场：0 → MID ---------------- */

    // 标题：逐词从遮罩里升起（最早，主视觉先到位）
    if (words.length) {
      tl.fromTo(
        words,
        { yPercent: 120, opacity: 0 },
        { yPercent: 0, opacity: 1, duration: 0.9, stagger: 0.08, ease: 'power3.out' },
        0,
      )
    }

    // 段落：随后逐行上浮
    if (lines.length) {
      tl.fromTo(
        lines,
        { y: 30, opacity: 0 },
        { y: 0, opacity: 1, duration: 0.8, stagger: 0.1, ease: 'power3.out' },
        0.15,
      )
    }

    // 列表项：逐项上浮
    if (items.length) {
      tl.fromTo(
        items,
        { y: 44, opacity: 0 },
        { y: 0, opacity: 1, duration: 0.9, stagger: 0.1, ease: 'power3.out' },
        0.25,
      )
    }

    // 面板 / 核心圆：带倾斜地从下方推入并放正（保留元素自身的静态旋转，如倾斜的纸张）
    zooms.forEach((el, i) => {
      const rotate = Number(el.dataset.rotate) || 0
      tl.fromTo(
        el,
        { scale: 0.9, y: 70, opacity: 0, rotate: rotate - 10 },
        { scale: 1, y: 0, opacity: 1, rotate, duration: 1, ease: 'power3.out' },
        0.25 + i * 0.12,
      )
      tl.to(el, { y: -34, scale: 0.95, opacity: 0.45, duration: OUT, ease: 'power1.in' }, MID)
    })

    // 自身带 CSS 自转的元素（知识库圆环）：只淡入，避免覆盖其 animation 的 transform
    if (softFades.length) {
      tl.fromTo(
        softFades,
        { opacity: 0 },
        { opacity: 1, duration: 0.9, stagger: 0.14, ease: 'power2.out' },
        0.25,
      )
    }

    // 数据：数字随滚动实时滚动到目标值；data-decimals 声明小数位（默认整数）
    counters.forEach((el, i) => {
      const state = { value: 0 }
      const decimals = Number(el.dataset.decimals) || 0
      tl.to(
        state,
        {
          value: Number(el.dataset.count) || 0,
          duration: 0.9,
          ease: 'power2.out',
          onUpdate: () => {
            el.textContent = state.value.toFixed(decimals)
          },
        },
        0.5 + i * 0.1,
      )
    })

    /* ---------------- 退场：MID → 2×MID ----------------
       幅度按「层级」递增：标题冲得最远、卡片几乎留在原地，
       滚动时各层被拉开，形成纵深与速度差 */
    if (words.length) {
      tl.to(words, { yPercent: -110, opacity: 0.15, duration: OUT, ease: 'power1.in' }, MID)
    }
    if (lines.length) {
      tl.to(lines, { y: -70, opacity: 0.3, duration: OUT, ease: 'power1.in' }, MID)
    }
    items.forEach((el) => {
      // data-drift 可覆写退出位移：取正值即与标题反向漂移，形成对峙与纵深
      const drift = Number(el.dataset.drift)
      tl.to(
        el,
        { y: Number.isNaN(drift) ? -34 : drift, opacity: 0.45, duration: OUT, ease: 'power1.in' },
        MID,
      )
    })
    if (softFades.length) {
      tl.to(softFades, { opacity: 0.4, duration: OUT, ease: 'power1.in' }, MID)
    }

    /* ---------------- 装饰层视差：与内容错开节奏 ---------------- */
    parallax.forEach((el) => {
      // 视差补间也会各自建一个 ScrollTrigger，必须一并登记，否则卸载后残留
      track(
        gsap.fromTo(
          el,
          { yPercent: 0 },
          {
            yPercent: Number(el.dataset.speed) || 22,
            ease: 'none',
            scrollTrigger: {
              trigger: sec,
              start: 'top bottom',
              end: 'bottom top',
              scrub: 1,
            },
          },
        ).scrollTrigger,
      )
    })

    // 首屏滚动提示：向下滚动即淡出
    fades.forEach((el) => {
      track(
        gsap.to(el, {
          opacity: 0,
          y: 12,
          ease: 'none',
          scrollTrigger: { trigger: sec, start: 'top top', end: '+=25%', scrub: true },
        }).scrollTrigger,
      )
    })

    track(tl.scrollTrigger)
  })
}

/* ==========================================================================
   03 区块 · 横向轨道（参考 karot）
   桌面端把整节钉住，滚动进度直接驱动轨道横移，进度条同步走；
   窄屏（≤768）不 pin，退回浏览器原生横滑 + scroll-snap，避免与页面手势打架。
   ========================================================================== */
let railMM = null

function setupRail() {
  const stage = document.querySelector('.stage--rail')
  const rail = stage?.querySelector('[data-rail]')
  const trackEl = stage?.querySelector('[data-rail-track]')
  const cards = trackEl ? Array.from(trackEl.querySelectorAll('.rail__card')) : []
  const linkFills = trackEl ? Array.from(trackEl.querySelectorAll('[data-rail-link] i')) : []
  if (!stage || !rail || !trackEl) return

  // 可横移的距离：轨道总宽减去可视宽，视口变化时由 ScrollTrigger 重新求值
  const distance = () => Math.max(0, trackEl.scrollWidth - rail.clientWidth)

  railMM = gsap.matchMedia()
  railMM.add('(min-width: 769px) and (prefers-reduced-motion: no-preference)', () => {
    const tween = gsap.to(trackEl, {
      x: () => -distance(),
      ease: 'none',
      scrollTrigger: {
        trigger: stage,
        start: 'top top',
        end: () => `+=${distance()}`,
        pin: true,
        scrub: 0.6,
        anticipatePin: 1,
        invalidateOnRefresh: true,
        onUpdate: () => {
          // 工序连线：第 j 段随「下一张卡逼近版心中点」从 0 描到 1
          if (linkFills.length) {
            const center = rail.clientWidth / 2
            const rects = cards.map((c) => c.getBoundingClientRect())
            linkFills.forEach((el, j) => {
              const a = rects[j]
              const b = rects[j + 1]
              if (!a || !b) return
              const pitch = b.left - a.left || 1
              const fill = Math.min(1, Math.max(0, 1 - (b.left + b.width / 2 - center) / pitch))
              el.style.transform = `scaleX(${fill.toFixed(4)})`
            })
          }
        },
      },
    })
    track(tween.scrollTrigger)

    // 横向 choreography：卡片随行进位置自下而上落位
    // （containerAnimation 挂在横移补间上，随 pin 一起由 matchMedia 统一回收）
    trackEl.querySelectorAll('.rail__card').forEach((card) => {
      gsap.fromTo(
        card,
        { scale: 0.94, y: 16, opacity: 0.7 },
        {
          scale: 1,
          y: 0,
          opacity: 1,
          ease: 'none',
          scrollTrigger: {
            trigger: card,
            containerAnimation: tween,
            start: 'left 92%',
            end: 'left 55%',
            scrub: true,
          },
        },
      )
    })
  })
}

/* ==========================================================================
   02 批注幕 · 一笔红批（sticky 钉住 260vh，滚动进度驱动整段编排）
   划掉「重复」→ 圈出「创造」→ 逐条核销一张案头账单。
   CSS 默认即终稿：跳过 / reduce-motion / 无 JS 时直接呈现完整构图。
   ========================================================================== */
let shiftTl = null

function setupShift() {
  const sec = document.getElementById('shift')
  if (!sec || prefersReduced()) return

  const q = (sel) => Array.from(sec.querySelectorAll(sel))
  const head = sec.querySelector('.shift__head')
  const kicker = sec.querySelector('.shift__kicker')
  const lead = sec.querySelector('.shift__lead')
  const strokes = [...q('.shift__strike path'), ...q('.shift__ring path')]
  const oldWord = sec.querySelector('.shift__word--old')
  const newWord = sec.querySelector('.shift__word--new')
  const arrow = sec.querySelector('.shift__arrow')
  const notes = q('.shift__note')
  const crossLines = q('.receipt__cross')
  const totalEl = sec.querySelector('[data-receipt-total]')
  const mark = sec.querySelector('.receipt__mark')

  // pathLength=1 归一化：dashoffset 1 → 0 即「一笔画完」
  gsap.set(strokes, { strokeDasharray: 1, strokeDashoffset: 1 })
  gsap.set(newWord, { opacity: 0, scale: 0.86, rotate: -3 })
  gsap.set(notes, { opacity: 0, y: 10 })
  gsap.set(crossLines, { scaleX: 0, transformOrigin: 'left center' })
  gsap.set(mark, { opacity: 0, scale: 1.35, rotate: -5 })
  gsap.set([head, kicker, lead], { opacity: 0, y: 26 })
  if (totalEl) totalEl.textContent = '0.0'

  const state = { hours: 0 }
  shiftTl = gsap.timeline({
    defaults: { ease: 'power2.out' },
    scrollTrigger: {
      trigger: sec,
      start: 'top top',
      end: 'bottom bottom',
      scrub: 0.5,
    },
  })
  track(shiftTl.scrollTrigger)

  shiftTl
    .to(head, { opacity: 1, y: 0, duration: 0.07 }, 0)
    .to(kicker, { opacity: 1, y: 0, duration: 0.09 }, 0.03)
    // 第一笔：两道红斜线划过「重复」
    .to(q('.shift__strike path'), { strokeDashoffset: 0, duration: 0.15, stagger: 0.05 }, 0.16)
    // 账单逐条核销
    .to(crossLines, { scaleX: 1, duration: 0.05, stagger: 0.04 }, 0.32)
    // 旧词退位，新词盖章落定
    .to(oldWord, { opacity: 0.16, rotate: -2, scale: 0.97, duration: 0.12 }, 0.46)
    .to(arrow, { x: 12, opacity: 0.45, duration: 0.07 }, 0.5)
    .to(newWord, { opacity: 1, scale: 1, rotate: 0, duration: 0.13, ease: 'power3.out' }, 0.53)
    .to(q('.shift__ring path'), { strokeDashoffset: 0, duration: 0.13 }, 0.58)
    .to(notes, { opacity: 1, y: 0, duration: 0.05, stagger: 0.035 }, 0.62)
    .to(lead, { opacity: 1, y: 0, duration: 0.07 }, 0.66)
    // 合计小时数跳字
    .to(
      state,
      {
        hours: 14,
        duration: 0.12,
        onUpdate: () => {
          if (totalEl) totalEl.textContent = state.hours.toFixed(1)
        },
      },
      0.72,
    )
    .to(mark, { opacity: 1, scale: 1, rotate: -2, duration: 0.07, ease: 'power3.out' }, 0.86)
}

/* ==========================================================================
   工序带 · 巨字转场（叙事幕 → 产品幕之间的帘幕）
   两行描边巨字随整页滚动反向横移；reduce-motion 下静止。
   ========================================================================== */
function setupStrip() {
  if (prefersReduced()) return
  document.querySelectorAll('[data-strip]').forEach((row) => {
    const dir = Number(row.dataset.strip) || -1
    track(
      gsap.fromTo(
        row,
        { xPercent: dir < 0 ? 2 : -12 },
        {
          xPercent: dir < 0 ? -14 : 2,
          ease: 'none',
          scrollTrigger: {
            trigger: row.closest('.strip'),
            start: 'top bottom',
            end: 'bottom top',
            scrub: 0.8,
          },
        },
      ).scrollTrigger,
    )
  })
}

/* ==========================================================================
   磁吸按钮 · 收尾 CTA 的微交互（仅桌面 + 未开启减少动效；不进入 hero / 03）
   ========================================================================== */
let magnetBinds = []

function setupMagnet() {
  if (!canHover || prefersReduced()) return
  document.querySelectorAll('#start .btn').forEach((btn) => {
    const xTo = gsap.quickTo(btn, 'x', { duration: 0.45, ease: 'power3' })
    const yTo = gsap.quickTo(btn, 'y', { duration: 0.45, ease: 'power3' })
    const onMove = (e) => {
      const r = btn.getBoundingClientRect()
      xTo((e.clientX - r.left - r.width / 2) * 0.24)
      yTo((e.clientY - r.top - r.height / 2) * 0.4)
    }
    const onLeave = () => {
      xTo(0)
      yTo(0)
    }
    btn.addEventListener('mousemove', onMove)
    btn.addEventListener('mouseleave', onLeave)
    magnetBinds.push([btn, onMove, onLeave])
  })
}

/* ==========================================================================
   06 / 07 FAQ · 滚动编排
   标题与问答行随滚动进场/退场；常显问答的字符随滚动进度逐个点亮
   （可折叠答案的显隐由点击驱动，交给 CSS 过渡，不与滚动时间线抢同一元素）。
   ========================================================================== */
function setupFaq() {
  document.querySelectorAll('.stage--faq').forEach((sec) => {
    const tl = gsap.timeline({
      defaults: { ease: 'power3.out' },
      scrollTrigger: {
        trigger: sec,
        start: 'top bottom',
        end: 'bottom top',
        scrub: 1,
      },
    })
    track(tl.scrollTrigger)

    // 副标 + 两行大标题：先上浮进场，滚过中线后整块上推退场
    const heads = sec.querySelectorAll('[data-faq-head]')
    tl.fromTo(heads, { y: 48, opacity: 0 }, { y: 0, opacity: 1, duration: 0.55, stagger: 0.14 }, 0)
    tl.to(heads, { y: -56, opacity: 0.2, duration: 0.9, ease: 'power1.in' }, 1.6)

    // 问答行：逐条错位进场
    const rows = sec.querySelectorAll('[data-faq-row]')
    tl.fromTo(rows, { y: 40, opacity: 0 }, { y: 0, opacity: 1, duration: 0.45, stagger: 0.13 }, 0.3)
    tl.to(rows, { y: -28, opacity: 0.35, duration: 0.9, ease: 'power1.in' }, 1.6)

    // 常显问答文字：字符由浅到深，随滚动点亮（类似 03 的读线效果）
    const chars = sec.querySelectorAll('[data-faq-chars] .qa__ch')
    tl.fromTo(chars, { opacity: 0.12 }, { opacity: 1, duration: 0.03, stagger: 0.004, ease: 'none' }, 0.35)

    // 提问侧图标：缩放浮现
    const icons = sec.querySelectorAll('[data-faq-icon]')
    tl.fromTo(
      icons,
      { opacity: 0, scale: 0.7, y: 14 },
      { opacity: 1, scale: 1, y: 0, duration: 0.4, stagger: 0.08 },
      0.5,
    )
  })
}

/* ==========================================================================
   03 轨道首卡 · 逐字读取
   卡片进入视口后播一次：读线自上而下扫过，字由浅到深、标注句补上下划线，
   状态从「读取中」翻到「已生成」。reduce-motion 下不播，直接给终态。
   ========================================================================== */
const docgenRef = ref(null)
const scanState = ref('scanning') // scanning | paused | done
let scanIO = null
let scanTl = null
let linkTimer = null

const toggleLabel = computed(() => {
  if (scanState.value === 'scanning') return '暂停'
  if (scanState.value === 'paused') return '继续'
  return '重播'
})

const statusLabel = computed(() => {
  if (scanState.value === 'scanning') return '读取中'
  if (scanState.value === 'paused') return '已暂停'
  return '已生成'
})

const prefersReduced = () => window.matchMedia('(prefers-reduced-motion: reduce)').matches
const canHover = window.matchMedia('(hover: hover)').matches

/** 右栏「结论 ← 出处」联动：桌面悬停高亮，触摸端点按后 1.5s 自动收起 */
function markEls() {
  const win = docgenRef.value
  return win ? Array.from(win.querySelectorAll('[data-scan-mark]')) : []
}

function linkField(index) {
  const marks = markEls()
  const mark = marks[index]
  if (!mark) return
  clearTimeout(linkTimer)
  marks.forEach((el) => el.classList.remove('is-linked'))
  mark.classList.add('is-linked')
  if (!canHover) linkTimer = setTimeout(() => mark.classList.remove('is-linked'), 1500)
}

function unlinkField(index) {
  // 触摸端不做「移出即收」，交给定时器，避免点按瞬间被清掉
  if (!canHover) return
  markEls()[index]?.classList.remove('is-linked')
}

/** 逐字切片：中日韩逐字、拉丁与数字连写；只切文本节点，不改行内排版 */
function splitWords(card) {
  const prose = card.querySelector('.docgen__prose')
  if (!prose || prose.dataset.split === 'done') return
  prose.dataset.split = 'done'

  const walker = document.createTreeWalker(prose, NodeFilter.SHOW_TEXT)
  const nodes = []
  while (walker.nextNode()) nodes.push(walker.currentNode)

  nodes.forEach((node) => {
    const text = node.nodeValue
    if (!text || !text.trim()) return
    const frag = document.createDocumentFragment()
    for (const part of text.match(/[A-Za-z0-9][A-Za-z0-9.%+-]*|\s+|[\s\S]/gu) ?? []) {
      if (/^\s+$/.test(part)) {
        frag.appendChild(document.createTextNode(part))
        continue
      }
      const span = document.createElement('span')
      span.className = 'docgen__w'
      span.textContent = part
      frag.appendChild(span)
    }
    node.parentNode.replaceChild(frag, node)
  })
}

/** 元素相对 root 的布局纵坐标：只读 offsetTop，不受入场补间的 transform 干扰 */
function topWithin(el, root) {
  let y = 0
  let node = el
  while (node && node !== root) {
    y += node.offsetTop
    node = node.offsetParent
  }
  return y
}

/** 复位：全篇回到「未读」、下划线收回、识别点熄掉、计数归零；期间关掉过渡避免倒放 */
function resetScan(win) {
  const prose = win.querySelector('.docgen__prose')
  if (!prose) return
  const words = Array.from(prose.querySelectorAll('.docgen__w')).filter((word) => word.offsetParent)
  const marks = Array.from(win.querySelectorAll('[data-scan-mark]'))
  const dots = Array.from(win.querySelectorAll('.docgen__field-dot'))
  const confidence = win.querySelector('[data-scan-confidence]')

  prose.classList.add('is-resetting')
  words.forEach((word) => word.classList.add('is-unread'))
  marks.forEach((mark) => mark.classList.remove('is-drawn'))
  if (confidence) confidence.textContent = '0'
  gsap.set(dots, { opacity: 0.25, scale: 0.6 })
  void prose.offsetWidth
  prose.classList.remove('is-resetting')
}

function runScan() {
  const win = docgenRef.value
  if (!win || prefersReduced()) return
  const prose = win.querySelector('.docgen__prose')
  const beam = win.querySelector('.docgen__beam')
  if (!prose || !beam) return

  scanTl?.kill()
  scanState.value = 'scanning'
  resetScan(win)

  // 只统计可见片段：窄屏会隐藏部分段落，隐藏的字不参与计时
  const words = Array.from(prose.querySelectorAll('.docgen__w')).filter((word) => word.offsetParent)
  const marks = Array.from(win.querySelectorAll('[data-scan-mark]'))
  const rows = Array.from(win.querySelectorAll('[data-scan-row]'))
  const dots = rows.map((row) => row.querySelector('.docgen__field-dot'))
  const confidence = win.querySelector('[data-scan-confidence]')

  const height = prose.offsetHeight || 1
  const tops = words.map((word) => topWithin(word, prose))
  const markTops = marks.map((mark) => topWithin(mark, prose))
  // 与参考站点同速：约 55px 每秒，长文案最多 8 秒
  const DUR = gsap.utils.clamp(3.2, 8, height / 55)
  const atY = (y) => gsap.utils.clamp(0, DUR, (y / height) * DUR)

  gsap.set(beam, { y: 0, opacity: 0, willChange: 'transform' })

  let cursor = 0
  const pos = { y: 0 }
  scanTl = gsap.timeline({
    onComplete: () => gsap.set(beam, { clearProps: 'willChange' }),
  })

  scanTl
    .to(beam, { opacity: 1, duration: 0.35, ease: 'power1.out' }, 0)
    .to(
      pos,
      {
        y: height,
        duration: DUR,
        ease: 'none',
        onUpdate: () => {
          beam.style.transform = `translate3d(0, ${pos.y}px, 0)`
          // 读到哪算到哪：逐字去掉未读态，字段计数同步走
          while (cursor < words.length && tops[cursor] <= pos.y + 1) {
            words[cursor].classList.remove('is-unread')
            cursor += 1
          }
          if (confidence) confidence.textContent = String(Math.round((pos.y / height) * 12))
        },
      },
      0,
    )
    .to(beam, { opacity: 0, duration: 0.4, ease: 'power1.in' }, Math.max(0, DUR - 0.3))

  // 读到某句时，给该句补上下划线
  marks.forEach((mark, i) => {
    scanTl.call(() => mark.classList.add('is-drawn'), null, atY(markTops[i]))
  })

  // 识别点按字段来源分三档：模板/需求派生的开场就亮，正文派生的读到那句才亮，总数读完才亮
  rows.forEach((row, i) => {
    const dot = dots[i]
    if (!dot) return
    const link = row.dataset.scanLink
    let at
    if (row.hasAttribute('data-scan-late')) at = Math.max(0.2, DUR - 0.45)
    else if (link !== undefined) at = Math.min(DUR - 0.2, atY(markTops[Number(link)]) + 0.2)
    else at = Math.min(DUR - 0.6, 0.25 + i * 0.12)
    scanTl
      .to(dot, { opacity: 1, scale: 1.35, duration: 0.24, ease: 'power2.out' }, at)
      .to(dot, { scale: 1, duration: 0.32, ease: 'power1.inOut' }, at + 0.24)
  })

  // 状态切换放在读线出页前，因果才成立
  scanTl.call(
    () => {
      scanState.value = 'done'
    },
    null,
    DUR - 0.35,
  )
}

/** 暂停 / 继续 / 重播：读线停下时，逐字着色与字段计数也一并停住 */
function toggleScan() {
  if (scanState.value === 'scanning') {
    scanTl?.pause()
    scanState.value = 'paused'
    return
  }
  if (scanState.value === 'paused') {
    scanTl?.play()
    scanState.value = 'scanning'
    return
  }
  runScan()
}

/** 首次进入视口中段时自动播一次；切好词、布好未读态后才会被看到 */
function setupScan() {
  const win = docgenRef.value
  if (!win) return
  splitWords(win)
  if (prefersReduced()) {
    scanState.value = 'done'
    return
  }
  resetScan(win)
  if (typeof IntersectionObserver === 'undefined') {
    runScan()
    return
  }
  scanIO = new IntersectionObserver(
    (entries) => {
      if (!entries.some((entry) => entry.isIntersecting)) return
      scanIO?.disconnect()
      scanIO = null
      runScan()
    },
    // 落在视口中段才算「看到了」，避免刚露头就读完
    { rootMargin: '-20% 0px -20% 0px', threshold: 0 },
  )
  scanIO.observe(win)
}

onBeforeUnmount(() => {
  // 只回收本页登记的实例。原先用 ScrollTrigger.getAll() 是全局清空，
  // 会把当时挂在页面上的其它组件的 ScrollTrigger 一并杀掉（例如 /docs）。
  triggers.forEach((t) => t.kill())
  triggers = []
  railMM?.revert()
  railMM = null
  shiftTl?.kill()
  shiftTl = null
  magnetBinds.forEach(([el, onMove, onLeave]) => {
    el.removeEventListener('mousemove', onMove)
    el.removeEventListener('mouseleave', onLeave)
  })
  magnetBinds = []
  scanTl?.kill()
  scanTl = null
  scanIO?.disconnect()
  scanIO = null
  clearTimeout(linkTimer)
})

/** 平滑滚动到目标章节（供页内 CTA 锚点使用） */
function goTo(idx) {
  const el = document.getElementById(sections[idx].id)
  if (!el) return
  const targetTop = el.offsetTop
  if (Math.abs(window.scrollY - targetTop) < 8) return
  scrollTo(targetTop, { duration: 1.2 })
}
</script>

<template>
  <div class="page">
    <NavbarItem />

    <main>
      <!-- 01 Hero -->
      <section id="hero" data-section data-index="0" class="hero">
        <div class="hero__inner">
          <!-- 左栏：逐词大标题 + 双行副文案 + CTA -->
          <div class="hero__copy">
            <p data-reveal-item data-drift="58" class="hero__eyebrow">TRUEBUDDY · 智能教学平台</p>
            <h1 class="hero__title">
              <span class="hero__word"><span data-reveal-word>让</span></span>
              <span class="hero__word"><span data-reveal-word>教学</span></span>
              <span class="hero__word"><span data-reveal-word>回归</span></span>
              <span class="hero__word hero__word--accent"><span data-reveal-word>创造</span></span>
            </h1>
            <p data-reveal-line class="hero__desc">
              一体化的 AI 教学协作平台，覆盖文档生成、作业批改与知识沉淀，
            </p>
            <p data-reveal-line class="hero__desc hero__desc--2">
              让教师专注于育人本身，而非重复的案头工作。
            </p>
            <div data-reveal-item class="hero__cta">
              <RouterLink to="/login" class="btn btn--primary">立即体验</RouterLink>
              <a href="#vision" class="btn btn--ghost" @click.prevent="goTo(1)">了解平台</a>
            </div>
          </div>

          <!-- 右栏：点阵粒子形变（教 ⇄ 学） -->
          <div data-zoom class="hero__visual">
            <HeroParticles />
          </div>
        </div>
      </section>

      <!-- 02 批注 B-01 · 一笔红批：整屏钉住，滚动驱动划掉「重复」、圈出「创造」 -->
      <section id="shift" class="shift">
        <div class="shift__pin">
          <header class="shift__head">
            <span class="stage__idx">批注 B-01</span>
            <p class="stage__eyebrow">转折 · 一笔红批</p>
          </header>

          <div class="shift__stage">
            <div class="shift__words">
              <p class="shift__kicker">每周的案头，都堆着可以不做的「重复」。</p>
              <div class="shift__swap">
                <span class="shift__word shift__word--old">
                  重复
                  <svg class="shift__strike" viewBox="0 0 320 120" preserveAspectRatio="none" aria-hidden="true">
                    <path pathLength="1" d="M18 78 C 96 60, 210 52, 302 40" />
                    <path pathLength="1" d="M22 96 C 110 84, 204 72, 296 58" />
                  </svg>
                  <span class="shift__note shift__note--cross" aria-hidden="true">×1 划去</span>
                </span>
                <span class="shift__arrow" aria-hidden="true">→</span>
                <span class="shift__word shift__word--new">
                  创造
                  <svg class="shift__ring" viewBox="0 0 200 90" preserveAspectRatio="none" aria-hidden="true">
                    <path pathLength="1" d="M28 52 C 30 16, 168 8, 186 34 C 200 60, 150 84, 92 84 C 40 84, 22 70, 30 44" />
                  </svg>
                  <span class="shift__note shift__note--circle" aria-hidden="true">○ 圈出</span>
                </span>
              </div>
              <p class="shift__lead">案头的事交给机器，人的时间还给教学本身。</p>
            </div>

            <!-- 案头账单：一张被红笔逐条核销的小票 -->
            <aside class="receipt">
              <header class="receipt__head">
                <span>案头账单 · 每周</span>
                <span>WEEKLY PROOF</span>
              </header>
              <ul class="receipt__list">
                <li data-receipt>
                  <span>备课初稿</span>
                  <i class="receipt__leader" aria-hidden="true"></i>
                  <b>4.5h</b>
                  <i class="receipt__cross" aria-hidden="true"></i>
                </li>
                <li data-receipt>
                  <span>组卷编排</span>
                  <i class="receipt__leader" aria-hidden="true"></i>
                  <b>3.0h</b>
                  <i class="receipt__cross" aria-hidden="true"></i>
                </li>
                <li data-receipt>
                  <span>作业批改</span>
                  <i class="receipt__leader" aria-hidden="true"></i>
                  <b>5.0h</b>
                  <i class="receipt__cross" aria-hidden="true"></i>
                </li>
                <li data-receipt>
                  <span>资料归档</span>
                  <i class="receipt__leader" aria-hidden="true"></i>
                  <b>1.5h</b>
                  <i class="receipt__cross" aria-hidden="true"></i>
                </li>
              </ul>
              <footer class="receipt__total">
                <span>合计</span>
                <b><span data-receipt-total>14.0</span> h</b>
              </footer>
              <p class="receipt__mark">已核销 · 还给教学本身 ↩</p>
            </aside>
          </div>
        </div>
      </section>

      <!-- 02 核心理念 · 一张贴在桌面上的校样 + 三条批注卡 -->
      <section id="vision" data-section data-index="1" class="section section--light">
        <header class="section__head">
          <span data-reveal-item data-drift="72" class="section__index">02 / 09 · PROOF</span>
          <h2 class="section__title">
            <span class="section__word"><span data-reveal-word>我们</span></span>
            <span class="section__word"><span data-reveal-word>相信</span></span>
            <span class="section__word"><span data-reveal-word>什么</span></span>
          </h2>
          <p data-reveal-line class="section__lead">
            教学的本质是人对人的影响，技术应当消解重复，放大创造。
          </p>
        </header>
        <div class="vision__grid">
          <!-- 左：纸胶带钉住的校样拼贴 -->
          <figure data-parallax data-speed="-8" class="vision__plate">
            <div class="vision__frame">
              <!-- 内视差层：相框裁切不动，画芯随滚动轻微游走 -->
              <div class="vision__drift" data-parallax data-speed="6">
                <img
                  class="vision__img"
                  :src="visionPlate"
                  width="1024"
                  height="1280"
                  alt="校样拼贴：墨蓝纸片、坐标格与红笔批注"
                  loading="lazy"
                />
              </div>
            </div>
            <figcaption class="vision__cap">
              <span class="vision__cap-no">FIG. 02</span>
              <span>我们的立场，逐条校对</span>
            </figcaption>
          </figure>

          <!-- 右：与拼贴配套的三幅理念图注 -->
          <div class="vision__cards">
            <article class="vision__card vision__card--lead">
              <div class="vision__card-head">
                <span class="vision__num">01</span>
                <span class="vision__tag">KEEP · 保留</span>
              </div>
              <h3>以教师为中心</h3>
              <p>所有工具围绕教师真实工作流构建，而非让教师迁就系统。</p>
              <svg class="vision__drawing" viewBox="0 0 144 120" aria-hidden="true">
                <g class="vision__guide">
                  <path d="M5 60h134M72 5v110" stroke-dasharray="2 4" />
                  <circle cx="72" cy="60" r="46" stroke-dasharray="1 4" />
                </g>
                <circle cx="72" cy="60" r="36" />
                <circle cx="72" cy="60" r="25" />
                <circle cx="72" cy="60" r="14" />
                <circle cx="72" cy="60" r="5" fill="currentColor" />
                <path class="vision__pen" pathLength="1" d="M23 80C12 70 34 48 66 34s57-17 58-8-17 25-45 35" />
              </svg>
            </article>
            <article class="vision__card">
              <div class="vision__card-head">
                <span class="vision__num">02</span>
                <span class="vision__tag">CO-EDIT · 协作</span>
              </div>
              <h3>AI 是协作而非替代</h3>
              <p>人工智能负责检索、草拟与校验，决策与温度始终留给教师。</p>
              <svg class="vision__drawing" viewBox="0 0 144 120" aria-hidden="true">
                <defs>
                  <pattern id="vision-hatch" width="4" height="4" patternUnits="userSpaceOnUse" patternTransform="rotate(32)">
                    <path d="M0 0v4" stroke="currentColor" stroke-width="2" />
                  </pattern>
                </defs>
                <path class="vision__guide" d="M4 60h136M53 15v90M91 15v90" stroke-dasharray="2 4" />
                <circle cx="53" cy="60" r="34" />
                <circle cx="91" cy="60" r="34" />
                <path d="M72 31.8a34 34 0 0 1 0 56.4 34 34 0 0 1 0-56.4Z" fill="url(#vision-hatch)" stroke="none" />
                <path class="vision__pen" pathLength="1" d="M79 88q15 9 37 2m-8-4 10 4-8 6" />
              </svg>
            </article>
            <article class="vision__card">
              <div class="vision__card-head">
                <span class="vision__num">03</span>
                <span class="vision__tag">FILE · 归档</span>
              </div>
              <h3>知识应当沉淀</h3>
              <p>每一份教案、每一次批改，都应沉淀为可复用、可检索的资产。</p>
              <svg class="vision__drawing" viewBox="0 0 144 120" aria-hidden="true">
                <path class="vision__guide" d="M20 44v40m52-76v103m52-67v40" stroke-dasharray="2 4" />
                <path d="m20 72 52 24 52-24M20 61l52 24 52-24M20 50l52 24 52-24" />
                <path d="m20 39 52-23 52 23-52 24Z" fill="url(#vision-hatch)" />
                <path class="vision__pen" pathLength="1" d="M33 85c13 7 29 15 39 18l31-14" />
              </svg>
            </article>
          </div>
        </div>
      </section>

      <!-- 工序带 · 巨字转场：叙事幕与产品幕之间的帘幕，随滚动反向横移 -->
      <section id="strip" class="strip" aria-hidden="true">
        <div class="strip__row" data-strip="-1">
          <span>备课<i>✓</i></span>
          <span>批改<i>✓</i></span>
          <span>组卷<i>✓</i></span>
          <span>讲评<i>✓</i></span>
          <span>沉淀<i>✓</i></span>
          <span>备课<i>✓</i></span>
          <span>批改<i>✓</i></span>
          <span>组卷<i>✓</i></span>
          <span>讲评<i>✓</i></span>
          <span>沉淀<i>✓</i></span>
        </div>
        <div class="strip__row strip__row--b" data-strip="1">
          <span>备课<i>✓</i></span>
          <span>批改<i>✓</i></span>
          <span>组卷<i>✓</i></span>
          <span>讲评<i>✓</i></span>
          <span>沉淀<i>✓</i></span>
          <span>备课<i>✓</i></span>
          <span>批改<i>✓</i></span>
          <span>组卷<i>✓</i></span>
          <span>讲评<i>✓</i></span>
          <span>沉淀<i>✓</i></span>
        </div>
      </section>

      <!-- 03 AI 智能助手 · 文档读取窗口：独占一屏，读线自上而下把正文逐字点亮 -->
      <section id="ai" data-section data-index="2" class="stage stage--doc">
        <header class="stage__head">
          <span class="stage__idx">03 / 09</span>
          <p class="stage__eyebrow">AI 智能助手</p>
          <h2 class="stage__title">一句需求，<em>整份教案</em>。</h2>
          <p class="stage__lead">上传 Word 模板、说清课时与学情：AI 按模板填字段、挂引用、做校验，产出可直接提交的 docx。</p>
        </header>

        <article ref="docgenRef" class="docgen">
          <div class="docgen__bar">
            <span class="docgen__dots" aria-hidden="true"><i></i><i></i><i></i></span>
            <span class="docgen__crumb">教案模板<span class="docgen__slash">/</span>光合作用 · 第 3 课时</span>
            <span class="docgen__counts">12 个字段 · 6 处引用</span>
            <button type="button" class="docgen__toggle" :aria-label="toggleLabel" @click="toggleScan">
              <Refresh v-if="scanState === 'done'" aria-hidden="true" />
              <VideoPlay v-else-if="scanState === 'paused'" aria-hidden="true" />
              <VideoPause v-else aria-hidden="true" />
              <span class="docgen__toggle-text">{{ toggleLabel }}</span>
            </button>
            <span class="docgen__status" :class="`is-${scanState}`" aria-live="polite">
              <i aria-hidden="true"></i>{{ statusLabel }}
            </span>
          </div>

          <div class="docgen__body">
            <!-- 左：被逐字读取的模板文档 -->
            <article class="docgen__page">
              <p class="docgen__kicker">第三课时 · 能量的捕获</p>
              <p class="docgen__title">光合作用的能量转换</p>
              <div class="docgen__rule" aria-hidden="true"></div>
              <div class="docgen__prose">
                <span class="docgen__beam" aria-hidden="true"></span>
                <p class="docgen__para docgen__para--wide">
                  学情分析：学生已经能画出细胞结构，却很少把「结构」和「能量」联系起来。导入时把一株阳生、一株阴生植物的叶片并排放，让差异先被看见。
                </p>
                <p class="docgen__para">
                  以「叶片为什么总是绿色」作为悬念开场：<mark data-scan-mark class="docgen__mark">叶绿体中的色素主要吸收红光与蓝紫光</mark>。学生先在显微视野里确认叶绿体的位置，再从吸收光谱走向光能的转换。
                </p>
                <p class="docgen__para">
                  教学重点落在光反应——水的光解、ATP 与 NADPH 的生成；难点是<mark data-scan-mark class="docgen__mark docgen__mark--ai">暗反应中三碳化合物的还原路径</mark>。可先放 40 秒动画，再请学生在学案上补全循环图。
                </p>
                <p class="docgen__para">
                  课堂活动：四人小组用 8 分钟完成「叶绿体结构—功能」配对卡，各组代表在白板上贴出两条反应链的衔接点，教师<mark data-scan-mark class="docgen__mark docgen__mark--ai">圈出仍存疑的环节并即时追问</mark>。
                </p>
                <p class="docgen__para docgen__para--short">
                  评价方式：随堂 3 道选择与 1 道简答，<mark data-scan-mark class="docgen__mark">评分细则依据课标「细胞代谢」条目</mark>生成，课后自动归档到班级学情。
                </p>
                <p class="docgen__para docgen__para--wide">
                  板书设计：左栏画叶绿体剖面，标出类囊体与基质；中栏自上而下写「光反应 → ATP、NADPH → 暗反应」；右栏留白，供各组贴配对卡。
                </p>
                <p class="docgen__para docgen__para--wide">
                  作业布置：完成学案第 2、3 题，并拍一张家中绿植的叶片标注受光面；学有余力的同学可补充 C₄ 植物「花环状」碳固定途径。
                </p>
              </div>
            </article>

            <!-- 右：生成依据（模板 / 需求 / 字段 / 引用 / 校验），每条字段都能回指纸面上的对应句 -->
            <aside class="docgen__side">
              <div class="docgen__source">
                <span class="docgen__thumb" aria-hidden="true"><i></i><i></i><i></i><i></i></span>
                <div>
                  <p class="docgen__source-name">人教版 · 教案模板.docx</p>
                  <p class="docgen__source-meta">WORD 模板 · 已解析</p>
                </div>
              </div>

              <div class="docgen__brief">
                <p class="docgen__brief-label">本次需求</p>
                <p class="docgen__brief-text">第三课时，45 分钟，学生基础中等偏上；重点讲清光反应与暗反应的衔接。</p>
              </div>

              <dl class="docgen__fields">
                <div data-scan-row class="docgen__field">
                  <dt><span class="docgen__field-dot" aria-hidden="true"></span>教学目标</dt>
                  <dd>结构与功能观</dd>
                </div>
                <div
                  data-scan-row
                  data-scan-link="1"
                  class="docgen__field"
                  @mouseenter="linkField(1)"
                  @mouseleave="unlinkField(1)"
                  @click="linkField(1)"
                >
                  <dt><span class="docgen__field-dot" aria-hidden="true"></span>重难点</dt>
                  <dd>三碳化合物还原</dd>
                </div>
                <div
                  data-scan-row
                  data-scan-link="2"
                  class="docgen__field"
                  @mouseenter="linkField(2)"
                  @mouseleave="unlinkField(2)"
                  @click="linkField(2)"
                >
                  <dt><span class="docgen__field-dot" aria-hidden="true"></span>课堂活动</dt>
                  <dd>结构—功能配对卡</dd>
                </div>
                <div data-scan-row class="docgen__field">
                  <dt><span class="docgen__field-dot" aria-hidden="true"></span>评价方式</dt>
                  <dd>3 选择 + 1 简答</dd>
                </div>
                <div data-scan-row class="docgen__field">
                  <dt><span class="docgen__field-dot" aria-hidden="true"></span>课时</dt>
                  <dd>45 分钟</dd>
                </div>
                <div data-scan-row data-scan-late class="docgen__field">
                  <dt><span class="docgen__field-dot" aria-hidden="true"></span>字段已填</dt>
                  <dd><span data-scan-confidence>12</span>/12</dd>
                </div>
              </dl>

              <!-- 引用来源：悬停任一条，纸面上对应的引用句浮出淡底 -->
              <div class="docgen__refs">
                <p class="docgen__refs-title">引用来源</p>
                <ul class="docgen__refs-list">
                  <li class="docgen__ref" @mouseenter="linkField(0)" @mouseleave="unlinkField(0)" @click="linkField(0)">
                    <span class="docgen__ref-num">01</span>教材 1 · 第 99 页
                  </li>
                  <li class="docgen__ref" @mouseenter="linkField(3)" @mouseleave="unlinkField(3)" @click="linkField(3)">
                    <span class="docgen__ref-num">02</span>课标 · 细胞代谢
                  </li>
                  <li class="docgen__ref">
                    <span class="docgen__ref-num">03</span>组内教案 · 光合作用
                  </li>
                  <li class="docgen__ref">
                    <span class="docgen__ref-num">04</span>学情档案 · 高二(3)班
                  </li>
                </ul>
              </div>

              <div class="docgen__foot">
                <p class="docgen__check">
                  <CircleCheck aria-hidden="true" />
                  结构校验通过 · 无残留占位符
                </p>
                <p class="docgen__legend">
                  <span><i class="docgen__legend-dot docgen__legend-dot--cite" aria-hidden="true"></i>教材原文</span>
                  <span><i class="docgen__legend-dot docgen__legend-dot--ai" aria-hidden="true"></i>AI 补全待核对</span>
                </p>
              </div>
            </aside>
          </div>
        </article>
      </section>

      <!-- 04 AI 工作流 · 横向轨道：滚到此后整条轨道横移（参考 karot 的 sticky 横滑） -->
      <section id="rail" data-section data-index="3" class="stage stage--rail">
        <span class="stage__run" aria-hidden="true">Nº 04 — WORKFLOW</span>
        <span class="rail__scroll" aria-hidden="true">SCROLL — 校样画廊</span>

        <div class="rail" data-rail>
          <div class="rail__track" data-rail-track>
            <!-- 首屏标题板：随轨道一起行进（karot 同构） -->
            <div class="rail__intro">

              <h2 class="rail__intro-title">Features</h2>
             </div>

            <article class="rail__card">
              <div class="rail__plate">
                <header class="rail__card-head">
                  <span class="rail__num">W·01</span>
                  <span class="rail__tick" aria-hidden="true"></span>
                </header>
                <figure class="rail__fig" aria-hidden="true">
                  <img class="rail__img" :src="railStep1" width="1024" height="768" alt="" loading="lazy" />
                </figure>
                <h3 class="rail__title">对话起稿</h3>
                <p class="rail__text">说清课时、学情与目标，AI 直接给出结构完整的初稿，不必从空白页开始。</p>
                <footer class="rail__card-foot">
                  <span class="rail__points" aria-hidden="true"><i class="is-on"></i><i></i><i></i><i></i><i></i></span>
                  <span class="rail__meta">STEP 01 ／ 04</span>
                </footer>
              </div>
            </article>
            <div class="rail__link" data-rail-link aria-hidden="true"><i></i></div>
            <article class="rail__card">
              <div class="rail__plate">
                <header class="rail__card-head">
                  <span class="rail__num">W·02</span>
                  <span class="rail__tick" aria-hidden="true"></span>
                </header>
                <figure class="rail__fig" aria-hidden="true">
                  <img class="rail__img" :src="railStep2" width="1024" height="768" alt="" loading="lazy" />
                </figure>
                <h3 class="rail__title">逐字段填充</h3>
                <p class="rail__text">教学目标、重难点、活动与评价按你的模板落位，段落与表格结构一处不动。</p>
                <footer class="rail__card-foot">
                  <span class="rail__points" aria-hidden="true"><i></i><i class="is-on"></i><i></i><i></i><i></i></span>
                  <span class="rail__meta">STEP 02 ／ 04</span>
                </footer>
              </div>
            </article>
            <div class="rail__link" data-rail-link aria-hidden="true"><i></i></div>
            <article class="rail__card">
              <div class="rail__plate">
                <header class="rail__card-head">
                  <span class="rail__num">W·03</span>
                  <span class="rail__tick" aria-hidden="true"></span>
                </header>
                <figure class="rail__fig" aria-hidden="true">
                  <img class="rail__img" :src="railStep3" width="1024" height="768" alt="" loading="lazy" />
                </figure>
                <h3 class="rail__title">引用可回溯</h3>
                <p class="rail__text">每条结论都挂着教材页码与课标条目，点开即可核对原文，不留黑盒。</p>
                <footer class="rail__card-foot">
                  <span class="rail__points" aria-hidden="true"><i></i><i></i><i class="is-on"></i><i></i><i></i></span>
                  <span class="rail__meta">STEP 03 ／ 04</span>
                </footer>
              </div>
            </article>
            <div class="rail__link" data-rail-link aria-hidden="true"><i></i></div>
            <article class="rail__card">
              <div class="rail__plate">
                <header class="rail__card-head">
                  <span class="rail__num">W·04</span>
                  <span class="rail__tick" aria-hidden="true"></span>
                </header>
                <figure class="rail__fig" aria-hidden="true">
                  <img class="rail__img" :src="railStep4" width="1024" height="768" alt="" loading="lazy" />
                </figure>
                <h3 class="rail__title">结构校验</h3>
                <p class="rail__text">导出前自动体检：占位符、表头、字号与页边距，对着模板逐项校验。</p>
                <footer class="rail__card-foot">
                  <span class="rail__points" aria-hidden="true"><i></i><i></i><i></i><i class="is-on"></i><i></i></span>
                  <span class="rail__meta">STEP 04 ／ 04</span>
                </footer>
              </div>
            </article>
            <div class="rail__link" data-rail-link aria-hidden="true"><i></i></div>
            <article class="rail__card rail__card--end">
              <div class="rail__plate">
                <figure class="rail__fig" aria-hidden="true">
                  <img class="rail__img" :src="railStep5" width="1024" height="768" alt="" loading="lazy" />
                </figure>
                <h3 class="rail__title">成稿交付</h3>
                <p class="rail__text">四步走完，一份可直接提交的 docx 落进你的文档库。</p>
                <footer class="rail__card-foot">
                  <span class="rail__points" aria-hidden="true"><i></i><i></i><i></i><i></i><i class="is-on"></i></span>
                  <RouterLink to="/login" class="rail__end-link">打开工作台 →</RouterLink>
                </footer>
              </div>
            </article>
          </div>
        </div>
      </section>

      <!-- 05 核心功能 · 整屏卡堆叠：上一张留在原地，下一张盖上来 -->
      <section id="docs" data-section data-index="4" class="stack">
        <article class="stack__card">
          <div class="stack__inner">
            <p class="stage__eyebrow">核心功能 · 教案复刻</p>
            <h3 class="stack__title">教案复刻</h3>
            <p class="stack__text">上传教研组的教案模板，说清章节与学情，AI 按原文逐处替换，版式一字不动。</p>
            <ul class="stack__feats">
              <li>结构锚点逐节落位：教学目标、学情、重难点、板书设计各归其位</li>
              <li>板书设计的多行单元格逐行改写，嵌套子表也不放过</li>
              <li>预演确认命中位置；签字与日期等敏感字段严禁编造</li>
            </ul>
            <p class="stack__pipe" aria-hidden="true">解析 ▸ 规划 ▸ 预演 ▸ 替换 ▸ 自检</p>
            <div class="stack__spec" aria-hidden="true">
              <p class="stack__spec-meta">FEAT-01 · DOCX · 模板复刻</p>
              <figure class="stack__spec-fig">
                <img :src="featPlan" width="1024" height="768" alt="" loading="lazy" />
              </figure>
              <div class="stack__stamp">已核对 ✓</div>
            </div>
          </div>
        </article>
        <article class="stack__card">
          <div class="stack__inner">
            <p class="stage__eyebrow">核心功能 · 作业批改</p>
            <h3 class="stack__title">作业批改</h3>
            <p class="stack__text">整包上传作业文件夹，AI 识别学生归属，教师确认评分标准后逐人批改。</p>
            <ul class="stack__feats">
              <li>逐人评分、逐项扣分依据引用原文，评语面向学生本人</li>
              <li>自动汇总成绩单：平均分、最高最低分与不及格名单</li>
              <li>人工确认节点可中断续跑，批改过程全程流式可视化</li>
            </ul>
            <p class="stack__pipe" aria-hidden="true">归组 ▸ 确认 ▸ 逐人批改 ▸ 汇总</p>
            <div class="stack__spec" aria-hidden="true">
              <p class="stack__spec-meta">FEAT-02 · WORKFLOW · SSE 流式</p>
              <figure class="stack__spec-fig">
                <img :src="featGrading" width="1024" height="768" alt="" loading="lazy" />
              </figure>
              <div class="stack__stamp">已核对 ✓</div>
            </div>
          </div>
        </article>
        <article class="stack__card">
          <div class="stack__inner">
            <p class="stage__eyebrow">核心功能 · 数字人课堂</p>
            <h3 class="stack__title">数字人课堂</h3>
            <p class="stack__text">LiveKit 实时课堂：教师屏幕与声音共享，AI 数字人语音播报讲稿，学生免登录入会。</p>
            <ul class="stack__feats">
              <li>屏幕共享含音频轨，学生断线可重连，状态由房间事件驱动</li>
              <li>DataChannel 实时聊天 + 与会者在线列表，消息历史随时回看</li>
              <li>数字人 CosyVoice 语音播报讲稿，可随时中断，发言以数字人身份入档</li>
            </ul>
            <p class="stack__pipe" aria-hidden="true">创建 ▸ 入会 ▸ 共享 ▸ 播报 ▸ 互动</p>
            <div class="stack__spec" aria-hidden="true">
              <p class="stack__spec-meta">FEAT-03 · LIVEKIT · 实时课堂</p>
              <figure class="stack__spec-fig">
                <img :src="featAvatar" width="1024" height="768" alt="" loading="lazy" />
              </figure>
              <div class="stack__stamp">已核对 ✓</div>
            </div>
          </div>
        </article>
      </section>

      <!-- 07 常见疑问 · FAQ：站点级通用问答收尾 -->
      <section id="faq" data-section data-index="6" class="stage stage--faq">
        <span class="stage__run" aria-hidden="true">Nº 07 — FAQ</span>
        <div class="faq__content" data-faq-head>
          <div class="faq__subtitle">
            <svg class="faq__arrow faq__arrow--left" viewBox="0 0 310 250" aria-hidden="true">
              <path d="M301,129h-77.5c-2.2,0-4-1.8-4-4v0c0-2.2,1.8-4,4-4H301c2.2,0,4,1.8,4,4v0C305,127.2,303.2,129,301,129z" />
              <path d="M227.5,125c0,2.2-1.8,4-4,4c-2.2,0-4-1.8-4-4c0-48.8-39.7-88.5-88.5-88.5H72.3L57.2,62.7H22.4L5,32.5L22.4,2.4h34.8l15.1,26.1H131C184.2,28.5,227.5,71.8,227.5,125z" />
              <path d="M227.5,125c0,53.2-43.3,96.5-96.5,96.5H72.3l-15.1,26.2H22.4L5,217.5l17.4-30.1h34.8l15.1,26.1H131c48.8,0,88.5-39.7,88.5-88.5c0-2.2,1.8-4,4-4C225.7,121,227.5,122.8,227.5,125z" />
            </svg>
            <p>You Ask <em>→</em> We Answer</p>
            <svg class="faq__arrow" viewBox="0 0 310 250" aria-hidden="true">
              <path d="M301,129h-77.5c-2.2,0-4-1.8-4-4v0c0-2.2,1.8-4,4-4H301c2.2,0,4,1.8,4,4v0C305,127.2,303.2,129,301,129z" />
              <path d="M227.5,125c0,2.2-1.8,4-4,4c-2.2,0-4-1.8-4-4c0-48.8-39.7-88.5-88.5-88.5H72.3L57.2,62.7H22.4L5,32.5L22.4,2.4h34.8l15.1,26.1H131C184.2,28.5,227.5,71.8,227.5,125z" />
              <path d="M227.5,125c0,53.2-43.3,96.5-96.5,96.5H72.3l-15.1,26.2H22.4L5,217.5l17.4-30.1h34.8l15.1,26.1H131c48.8,0,88.5-39.7,88.5-88.5c0-2.2,1.8-4,4-4C225.7,121,227.5,122.8,227.5,125z" />
            </svg>
          </div>
          <h2 class="faq__title"><span>Frequently Asked</span><span class="faq__title-accent">Questions</span></h2>
        </div>
        <div class="faq__main">
          <!-- 常显问答：直接亮出（问题靠右、答案靠左的聊天气泡流） -->
          <div v-for="(item, i) in generalFaqs" :key="`f0-${i}`" class="qa" data-faq-row>
            <div class="qa__row qa__row--q qa__question">
              <div class="qa__bubble qa__bubble--q" data-clip="left">
                <p class="qa__text" data-faq-chars>
                  <font>
                    <span v-for="(ch, ci) in splitChars(item.q)" :key="ci" class="qa__ch">{{ ch }}</span>
                  </font>
                </p>
              </div>
              <svg class="qa__icon qa__icon--ask" viewBox="0 0 500 500" data-faq-icon aria-hidden="true">
                <path d="M466.53,138.66c0-0.02,0-0.03-0.01-0.04c-2.41-7.65-6.5-14.7-11.96-20.59c-2.8-2.8-5.99-5.25-9.5-7.28l-172-99.3c-3.54-2.05-7.3-3.6-11.16-4.63c-0.01-0.01-0.03-0.01-0.05-0.01c-7.79-1.74-15.9-1.74-23.7,0c-0.02,0-0.04,0-0.05,0.01c-3.86,1.03-7.62,2.57-11.16,4.63l-172,99.3c-3.51,2.03-6.7,4.48-9.5,7.28c-5.46,5.89-9.55,12.94-11.96,20.59c-0.01,0.01-0.01,0.02-0.01,0.04c-1.04,3.88-1.59,7.92-1.59,12.04v198.61c0,4.12,0.55,8.16,1.59,12.04c0,0.01,0,0.03,0.01,0.04c2.4,7.6,6.44,14.6,11.83,20.46c0.02,0.02,0.03,0.04,0.05,0.05c3.66,3.97,7.94,7.43,12.73,10.19l164.82,95.16c8.35,4.83,17.72,7.24,27.1,7.24c9.37,0,18.74-2.41,27.1-7.24l164.82-95.16c4.79-2.77,9.07-6.22,12.73-10.19c0.02-0.01,0.03-0.03,0.05-0.05c5.38-5.86,9.43-12.86,11.83-20.46c0.01-0.01,0.01-0.03,0.01-0.04c1.04-3.88,1.59-7.93,1.59-12.04V150.7C468.13,146.57,467.58,142.54,466.53,138.66z M248.74,115.49c40.46,0,73.25,32.8,73.25,73.24c0,40.46-32.8,73.25-73.25,73.25c-40.45,0-73.24-32.8-73.24-73.25C175.5,148.29,208.3,115.49,248.74,115.49z M366.61,412.49l-99.5,57.45c-10.55,6.09-23.67,6.09-34.22,0l-99.5-57.45v-25.92c0-57.16,52.21-103.5,116.61-103.5s116.61,46.34,116.61,103.5V412.49z" />
              </svg>
            </div>
            <div class="qa__row qa__row--a">
              <div class="qa__answer">
                <div class="qa__answer-clip">
                  <div class="qa__answer-inner">
                    <svg class="qa__icon qa__icon--ans" viewBox="0 0 120 120" data-faq-icon aria-hidden="true">
                      <rect x="24" y="37" width="16" height="62" fill="currentColor" />
                      <line x1="24" y1="44" x2="40" y2="44" stroke="var(--hv-alt-surface)" stroke-width="3" />
                      <rect x="46" y="22" width="16" height="74" fill="none" stroke="currentColor" stroke-width="6" />
                      <rect x="68" y="47" width="16" height="52" fill="currentColor" />
                      <line x1="67" y1="55" x2="85" y2="55" stroke="var(--hv-alt-surface)" stroke-width="3" />
                      <rect x="90" y="28" width="16" height="68" fill="none" stroke="currentColor" stroke-width="6" />
                    </svg>
                    <div class="qa__bubble qa__bubble--a">
                      <p class="qa__text" data-faq-chars>
                        <font>
                          <span v-for="(ch, ci) in splitChars(item.a)" :key="ci" class="qa__ch">{{ ch }}</span>
                        </font>
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <!-- 批注线：中间这句像写在版心外的页边批语 -->
          <div class="qa__line" data-faq-row>
            <i aria-hidden="true"></i>
            <p>还有更多疑问 · AND MORE</p>
            <i aria-hidden="true"></i>
          </div>
          <!-- 可折叠问答：点击问题气泡开合，答案气泡从下方展开、字符逐个浮现 -->
          <div
            v-for="(item, i) in generalFaqsMore"
            :key="`f1-${i}`"
            class="qa qa--fold"
            :class="{ 'is-open': openSets.general.has(i) }"
            data-faq-row
          >
            <div
              class="qa__row qa__row--q qa__question"
              role="button"
              tabindex="0"
              :aria-expanded="openSets.general.has(i)"
              @click="toggleFaq('general', i)"
              @keydown.enter.prevent="toggleFaq('general', i)"
              @keydown.space.prevent="toggleFaq('general', i)"
            >
              <div class="qa__bubble qa__bubble--q" data-clip="left">
                <p class="qa__text" data-faq-chars>
                  <font>
                    <span v-for="(ch, ci) in splitChars(item.q)" :key="ci" class="qa__ch">{{ ch }}</span>
                  </font>
                </p>
              </div>
              <svg class="qa__icon qa__icon--ask" viewBox="0 0 500 500" data-faq-icon aria-hidden="true">
                <path d="M466.53,138.66c0-0.02,0-0.03-0.01-0.04c-2.41-7.65-6.5-14.7-11.96-20.59c-2.8-2.8-5.99-5.25-9.5-7.28l-172-99.3c-3.54-2.05-7.3-3.6-11.16-4.63c-0.01-0.01-0.03-0.01-0.05-0.01c-7.79-1.74-15.9-1.74-23.7,0c-0.02,0-0.04,0-0.05,0.01c-3.86,1.03-7.62,2.57-11.16,4.63l-172,99.3c-3.51,2.03-6.7,4.48-9.5,7.28c-5.46,5.89-9.55,12.94-11.96,20.59c-0.01,0.01-0.01,0.02-0.01,0.04c-1.04,3.88-1.59,7.92-1.59,12.04v198.61c0,4.12,0.55,8.16,1.59,12.04c0,0.01,0,0.03,0.01,0.04c2.4,7.6,6.44,14.6,11.83,20.46c0.02,0.02,0.03,0.04,0.05,0.05c3.66,3.97,7.94,7.43,12.73,10.19l164.82,95.16c8.35,4.83,17.72,7.24,27.1,7.24c9.37,0,18.74-2.41,27.1-7.24l164.82-95.16c4.79-2.77,9.07-6.22,12.73-10.19c0.02-0.01,0.03-0.03,0.05-0.05c5.38-5.86,9.43-12.86,11.83-20.46c0.01-0.01,0.01-0.03,0.01-0.04c1.04-3.88,1.59-7.93,1.59-12.04V150.7C468.13,146.57,467.58,142.54,466.53,138.66z M248.74,115.49c40.46,0,73.25,32.8,73.25,73.24c0,40.46-32.8,73.25-73.25,73.25c-40.45,0-73.24-32.8-73.24-73.25C175.5,148.29,208.3,115.49,248.74,115.49z M366.61,412.49l-99.5,57.45c-10.55,6.09-23.67,6.09-34.22,0l-99.5-57.45v-25.92c0-57.16,52.21-103.5,116.61-103.5s116.61,46.34,116.61,103.5V412.49z" />
              </svg>
            </div>
            <div class="qa__row qa__row--a">
              <div class="qa__answer">
                <div class="qa__answer-clip">
                  <div class="qa__answer-inner">
                    <svg class="qa__icon qa__icon--ans" viewBox="0 0 120 120" aria-hidden="true">
                      <rect x="24" y="37" width="16" height="62" fill="currentColor" />
                      <line x1="24" y1="44" x2="40" y2="44" stroke="var(--hv-alt-surface)" stroke-width="3" />
                      <rect x="46" y="22" width="16" height="74" fill="none" stroke="currentColor" stroke-width="6" />
                      <rect x="68" y="47" width="16" height="52" fill="currentColor" />
                      <line x1="67" y1="55" x2="85" y2="55" stroke="var(--hv-alt-surface)" stroke-width="3" />
                      <rect x="90" y="28" width="16" height="68" fill="none" stroke="currentColor" stroke-width="6" />
                    </svg>
                    <div class="qa__bubble qa__bubble--a">
                      <p class="qa__text">
                        <font>
                          <span v-for="(ch, ci) in splitChars(item.a)" :key="ci" class="qa__ch" :style="{ '--i': ci }">{{ ch }}</span>
                        </font>
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- 08 开始使用 · 巨型收尾 · 定稿页 -->
      <section id="start" data-section data-index="8" class="stage stage--cta">
        <div class="stage__crop" aria-hidden="true"><i></i><i></i><i></i><i></i></div>
        <div class="stage__stamp" data-fade-in aria-hidden="true">
          <span>TRUEBUDDY</span>
          <span>已验收 · 2026</span>
        </div>
        <h2 class="stage__title stage__title--xl">
          <span class="section__word"><span data-reveal-word>让</span></span>
          <span class="section__word"><span data-reveal-word>每一次</span></span>
          <span class="section__word"><span data-reveal-word>教学</span></span>
          <span class="section__word"><span data-reveal-word>都被</span></span>
          <span class="final__word">
            <span class="section__word"><span data-reveal-word>看见</span></span>
            <svg class="final__ring" data-fade-in viewBox="0 0 120 64" preserveAspectRatio="none" aria-hidden="true">
              <path d="M14 34 C16 12 96 4 108 18 C118 32 92 56 52 58 C22 60 10 48 16 32" />
            </svg>
          </span>
        </h2>
        <p class="stage__cta-desc" data-reveal-line>加入 TrueBuddy，开启智能教学协作的下一程。</p>
        <div class="stage__cta" data-reveal-item>
          <RouterLink to="/login" class="btn btn--primary btn--lg">立即登录</RouterLink>
          <RouterLink to="/register" class="btn btn--ghost btn--lg">注册账号</RouterLink>
        </div>
        <p class="stage__foot" data-reveal-item>
          <span>TrueBuddy © 2026</span>
          <span>PROOF Nº 09 · FINAL</span>
          <span>让教学回归创造</span>
        </p>
      </section>
    </main>
  </div>
</template>

<style scoped>
/* ==========================================================================
  Proof · 校样美学（皮肤层）
  本页只消费 src/assets/theme.css 的 --tb-* 语义变量，明暗两态由 light-dark() 派生。

  设计主题：整页是一张正在被批注的「校样」——
  红笔对勾 / 叉 / 圈注 / 插入符是贯穿各章的批注母题，
  mono 小字充当页边批语，大号衬线承担正文宣言。
  hero 粒子画布与 03 文档读取窗口两处既有效果保持原样。

  背景版式角色：全页统一为「纸面网格」（paper-grid，Token 见 theme.css）。
  所有章节背景透明，共用 .page 上同一张纸面；
  区块之间靠垂直节奏与内容分层，不再靠换底色。
  ========================================================================== */
.page {
  /* 面片取值（卡片 / 芯片共用），随明暗态自动换算 */
  --hv-alt-surface: light-dark(#fdfdfb, #1f232d);
  --hv-block-surface: var(--tb-bg-surface);
  position: relative;
  color: var(--tb-text-primary);
  /* 铺在 .page 而不是某个内容容器上：fixed 顶栏所在的那条顶部区域也落在同一张纸面上，
     否则会出现「顶栏一条纯色 + 内容一段纸面」的色差断层 */
  background-color: var(--tb-paper-bg);
  background-image:
    linear-gradient(90deg, var(--tb-paper-line) 1px, transparent 1px),
    linear-gradient(var(--tb-paper-line) 1px, transparent 1px);
  background-size: var(--tb-paper-size) var(--tb-paper-size);
}

/* 纸张颗粒：只铺在 redesigned 章节上（hero 与 03 两处既有效果不覆盖） */
.section::after,
.stage--rail::after,
.stage--faq::after,
.stage--cta::after,
.stack::after,
.shift::after,
.strip::after {
  content: '';
  position: absolute;
  inset: 0;
  z-index: 3;
  pointer-events: none;
  background-image: var(--tb-noise);
  opacity: calc(var(--tb-grain) * 0.7);
}

/* 选中文字 = 被荧光批注 */
.page ::selection {
  background: color-mix(in oklab, var(--tb-primary) 26%, transparent);
}

/* 横向裁切交给内容区 main，而不是 .page：
   .page 一旦 overflow 非 visible 就成为滚动容器，其内部的 position: sticky 顶栏
   会以 .page 的滚动区为基准，页面滚动时无法吸顶；main 不是顶栏的祖先，
   既裁掉装饰溢出，又不影响顶栏吸顶。
   用 clip 而非 hidden：hidden 会把 main 变成滚动容器，吞掉后代所有
   position: sticky（05 堆叠卡的整屏覆盖、02 批注幕的整屏钉住都依赖 sticky）。 */
main {
  overflow-x: clip;
}

/* ===== 通用按钮 ===== */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.85rem 1.75rem;
  /* Harbor 无胶囊形态：999px 收敛为主题圆角 */
  border-radius: var(--tb-radius-full);
  font-size: 0.95rem;
  font-weight: 600;
  text-decoration: none;
  border: 1px solid transparent;
  transition:
    background var(--tb-motion-dur) var(--tb-motion-ease),
    border-color var(--tb-motion-dur) var(--tb-motion-ease),
    color var(--tb-motion-dur) var(--tb-motion-ease),
    box-shadow var(--tb-motion-dur) var(--tb-motion-ease),
    transform var(--tb-dur-2) var(--tb-ease-out);
}
.btn--primary {
  background: var(--tb-primary);
  color: var(--tb-on-primary);
}
.btn--primary:hover {
  background: var(--tb-primary-hover);
  box-shadow: var(--tb-shadow-brand);
  transform: translateY(-2px);
}
.btn--ghost {
  border-color: var(--tb-border-strong);
  color: var(--tb-text-primary);
}
.btn--ghost:hover {
  border-color: var(--tb-primary);
  background: var(--tb-bg-raised);
}
.btn--lg {
  padding: var(--tb-size-4) 2.25rem;
  font-size: 1rem;
}

/* ===== 通用 section ===== */
.section {
  position: relative;
  min-height: 100vh;
  /* 上下留白随视口高度收缩：横屏手机（390 高）不再是 256px 的空白吃掉大半屏 */
  padding: clamp(48px, 12vh, 128px) var(--tb-size-6);
  display: flex;
  flex-direction: column;
  justify-content: center;
  max-width: 1200px;
  margin: 0 auto;
  overflow: hidden;
}
/* 深浅两态合一：区块背景一律透明，背景只由 .page 的纸面提供（不再交替换底色） */
.section--dark,
.section--light {
  background: transparent;
  color: var(--tb-text-primary);
  max-width: none;
}
.section__head {
  margin-bottom: var(--tb-size-8);
  max-width: 1200px;
  margin-left: auto;
  margin-right: auto;
  width: 100%;
}
.section__head--center {
  text-align: center;
}
.section__index {
  display: inline-block;
  font-family: var(--font-mono);
  font-variant-numeric: tabular-nums;
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.18em;
  color: var(--tb-primary-text);
  margin-bottom: 1.25rem;
}
.section--light .section__index {
  color: var(--tb-primary-text);
}
.section__title {
  font-family: var(--tb-font-display);
  /* 在字号阶梯的 3xl 与 display 之间取值：不引入阶梯外的魔法数值 */
  font-size: clamp(var(--tb-text-3xl), 4vw, var(--tb-text-display));
  font-weight: var(--tb-weight-display);
  line-height: var(--tb-leading-tight);
  letter-spacing: var(--tb-tracking-display);
}
.section__title--center {
  justify-content: center;
}
.section__word {
  display: inline-block;
  overflow: hidden;
  vertical-align: top;
}
.section__word > span {
  display: inline-block;
}
.section__lead {
  margin-top: var(--tb-size-5);
  font-size: 1.1rem;
  line-height: var(--tb-leading-normal);
  max-width: 640px;
  color: var(--tb-text-secondary);
}
.section__head--center .section__lead {
  margin-left: auto;
  margin-right: auto;
}

/* ===== 01 Hero ===== */
.hero {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding: 0 var(--tb-size-6);
  overflow: hidden;
  background: transparent;
}
/* 封面两栏：左文案 / 右粒子画布，1.15 : 0.85 分配同一条内容列
   （左栏给足宽度，保证「让教学回归创造」四个词仍在一行内逐词揭示） */
.hero__inner {
  position: relative;
  z-index: 1;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(0, 0.85fr);
  align-items: center;
  gap: clamp(2rem, 5vw, 4.5rem);
}
.hero__copy {
  display: flex;
  flex-direction: column;
  justify-content: center;
}
/* 粒子容器：正方形 —— 采样按画布等比归一化，非方形会把形状压扁 */
.hero__visual {
  position: relative;
  width: 100%;
  max-width: 560px;
  aspect-ratio: 1 / 1;
  margin-left: auto;
  overflow: hidden;
}
.hero__eyebrow {
  font-size: 0.85rem;
  letter-spacing: var(--tb-tracking-widest);
  color: var(--tb-primary-text);
  margin-bottom: 1.75rem;
}
.hero__title {
  font-family: var(--tb-font-display);
  font-size: var(--tb-text-display);
  font-weight: var(--tb-weight-display);
  line-height: var(--tb-leading-tight);
  letter-spacing: var(--tb-tracking-display);
  margin-bottom: var(--tb-size-6);
}
.hero__word {
  display: inline-block;
  overflow: hidden;
  margin-right: 0.18em;
  vertical-align: top;
}
.hero__word > span {
  display: inline-block;
}
/* 强调词渐变：渐变与 GSAP 的 transform 必须落在同一元素上，
   否则父级 background-clip: text 的裁剪区与受 transform 的字形错位，整词不可见 */
.hero__word--accent > span {
  background: linear-gradient(135deg, var(--tb-brand-400), var(--tb-primary));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}
.hero__desc {
  font-size: clamp(1.05rem, 1.6vw, 1.35rem);
  line-height: var(--tb-leading-normal);
  color: var(--tb-text-secondary);
  max-width: 620px;
}
.hero__desc--2 {
  margin-top: 0.35rem;
}
.hero__cta {
  margin-top: 2.75rem;
  display: flex;
  gap: var(--tb-size-4);
  flex-wrap: wrap;
}

@keyframes scrollLine {
  0% { transform: translateY(-100%); }
  50% { transform: translateY(0); }
  100% { transform: translateY(100%); }
}

/* ===== 02 Vision · 校样拼贴 + 批注卡 ===== */
#vision {
  /* 保留章节边缘裁切，让图注的视图时间线跟随页面滚动。 */
  overflow: clip;
}
.vision__grid {
  display: grid;
  grid-template-columns: minmax(0, 0.86fr) minmax(0, 1.14fr);
  gap: clamp(32px, 5vw, 72px);
  align-items: start;
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

/* 左：用纸胶带钉在桌面上的一张校样 */
.vision__plate {
  margin: 0;
  position: relative;
  will-change: transform;
}
.vision__frame {
  position: relative;
  overflow: hidden;
  border-radius: var(--tb-radius-md);
  border: 1px solid var(--tb-border);
  background: var(--tb-bg-surface);
  box-shadow: var(--tb-shadow-4);
  transform: rotate(-1.6deg);
}
/* 两截纸胶带钉在相框上缘（挂在 plate 上，避免被相框的裁切剪掉） */
.vision__plate::before,
.vision__plate::after {
  content: '';
  position: absolute;
  z-index: 2;
  top: -12px;
  width: 88px;
  height: 26px;
  background: color-mix(in oklab, var(--tb-primary-soft) 72%, var(--tb-paper-bg));
  border: 1px solid var(--tb-border);
  box-shadow: var(--tb-shadow-1);
}
.vision__plate::before {
  left: 9%;
  transform: rotate(-5deg);
}
.vision__plate::after {
  right: 9%;
  transform: rotate(4deg);
}
.vision__img {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  /* 轻微放大裁切：吃掉画布毛边，让构图更满 */
  transform: scale(1.16) translateY(-2%);
}
.vision__cap {
  display: flex;
  align-items: baseline;
  gap: var(--tb-size-3);
  margin-top: var(--tb-size-4);
  padding-left: var(--tb-size-4);
  border-left: 2px solid var(--tb-primary);
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
}
.vision__cap-no {
  color: var(--tb-primary);
  font-weight: 700;
}

/* 三条共用一根版心轴线；右侧线稿取自印刷校样的套印与剖面图。 */
.vision__cards {
  display: grid;
  align-self: center;
  border-bottom: 2px solid var(--tb-primary-text);
}
.vision__card {
  --drawing-ink: var(--tb-primary-text);
  --pen-ink: var(--tb-accent);
  position: relative;
  display: grid;
  grid-template-columns: minmax(0, 1fr) clamp(96px, 10vw, 148px);
  grid-template-areas:
    'label drawing'
    'title drawing'
    'copy  drawing';
  column-gap: clamp(12px, 2vw, 32px);
  align-content: center;
  min-height: clamp(158px, 13.6vw, 200px);
  padding: clamp(20px, 2.2vw, 34px);
  color: var(--tb-text-primary);
  background: color-mix(in oklab, var(--tb-bg-surface) 56%, var(--tb-paper-bg));
}
.vision__card + .vision__card {
  border-top: 1px solid var(--tb-border-strong);
}
.vision__card--lead {
  --drawing-ink: var(--tb-on-primary);
  --pen-ink: color-mix(in oklab, var(--tb-accent) 66%, var(--tb-on-primary));
  color: var(--tb-on-primary);
  background: color-mix(in oklab, var(--tb-primary) 65%, var(--tb-brand-950));
}
.vision__card-head {
  grid-area: label;
  display: flex;
  gap: var(--tb-size-3);
  align-items: center;
  color: var(--drawing-ink);
  font-family: var(--font-mono);
  font-size: 0.72rem;
  line-height: 1.2;
  letter-spacing: 0.12em;
}
.vision__num {
  border: 1px solid color-mix(in oklab, currentColor 48%, transparent);
  padding: 3px 5px;
  font-variant-numeric: tabular-nums;
}
.vision__tag {
  font-weight: 600;
}
.vision__card h3 {
  grid-area: title;
  margin: 0.65rem 0 0.45rem;
  font-family: var(--tb-font-display);
  font-size: clamp(1.65rem, 2.5vw, 2.4rem);
  font-weight: var(--tb-weight-display);
  letter-spacing: -0.045em;
  line-height: 1.2;
  text-wrap: balance;
}
.vision__card p {
  grid-area: copy;
  margin: 0;
  color: var(--tb-text-secondary);
  font-size: 0.94rem;
  line-height: 1.65;
  text-wrap: balance;
}
.vision__card--lead p {
  color: color-mix(in oklab, var(--tb-on-primary) 86%, transparent);
}
.vision__drawing {
  grid-area: drawing;
  align-self: center;
  width: 100%;
  height: auto;
  color: var(--drawing-ink);
  fill: none;
  stroke: currentColor;
  stroke-width: 1.4;
  background-image: radial-gradient(color-mix(in oklab, currentColor 22%, transparent) 0.7px, transparent 1px);
  background-size: 8px 8px;
}
.vision__guide {
  opacity: 0.45;
}
.vision__pen {
  stroke: var(--pen-ink);
  stroke-width: 3;
  stroke-linecap: round;
  stroke-linejoin: round;
}
@keyframes vision-ink {
  from { stroke-dashoffset: 1; }
  to { stroke-dashoffset: 0; }
}
@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    .vision__card {
      view-timeline-name: --vision-note;
    }
    .vision__pen {
      stroke-dasharray: 1;
      animation: vision-ink 1s linear both;
      animation-timeline: --vision-note;
      animation-range: entry 0% entry 100%;
    }
  }
}

/* 画芯内视差层：相框裁切不动，画随滚动游走 */
.vision__drift {
  will-change: transform;
}

/* ==========================================================================
   02 批注 B-01 · 一笔红批
   整节 260vh，内层 sticky 钉满一屏；滚动进度由 setupShift 的时间线驱动：
   划掉「重复」→ 圈出「创造」→ 逐条核销案头账单。
   ========================================================================== */
.shift {
  --stage-inset: max(var(--tb-size-5), calc((100% - 1360px) / 2));
  position: relative;
  height: 260vh;
}

.shift__pin {
  position: sticky;
  top: 0;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: clamp(24px, 5vh, 48px);
  padding: clamp(72px, 12vh, 120px) var(--stage-inset) clamp(40px, 8vh, 72px);
  overflow: hidden;
}

.shift__head {
  max-width: 1360px;
  width: 100%;
  margin: 0 auto;
}

.shift__stage {
  display: grid;
  grid-template-columns: minmax(0, 1.22fr) minmax(0, 0.78fr);
  align-items: center;
  gap: clamp(32px, 6vw, 96px);
  max-width: 1360px;
  width: 100%;
  margin: 0 auto;
}

.shift__kicker {
  max-width: 34ch;
  font-size: clamp(1rem, 1.5vw, 1.25rem);
  line-height: var(--tb-leading-normal);
  color: var(--tb-text-secondary);
}

/* 大字对：重复 → 创造 */
.shift__swap {
  display: flex;
  align-items: baseline;
  flex-wrap: wrap;
  gap: clamp(14px, 3vw, 40px);
  margin-top: clamp(18px, 4vh, 36px);
}

.shift__word {
  position: relative;
  display: inline-block;
  font-family: var(--tb-font-display);
  font-size: clamp(3.2rem, 8.4vw, 7.2rem);
  font-weight: var(--tb-weight-display);
  line-height: 1.08;
  letter-spacing: var(--tb-tracking-display);
}
.shift__word--old {
  color: var(--tb-text-primary);
}
.shift__word--new {
  color: var(--tb-primary-text);
}

/* 两道红斜线压在「重复」上；圈注套住「创造」 */
.shift__strike,
.shift__ring {
  position: absolute;
  overflow: visible;
  pointer-events: none;
}
.shift__strike {
  left: -6%;
  top: 10%;
  width: 112%;
  height: 84%;
}
.shift__ring {
  left: -8%;
  top: -14%;
  width: 116%;
  height: 128%;
}
.shift__strike path,
.shift__ring path {
  fill: none;
  stroke: var(--tb-primary);
  stroke-linecap: round;
  vector-effect: non-scaling-stroke;
}
.shift__strike path {
  stroke-width: 5px;
}
.shift__ring path {
  stroke-width: 3px;
  opacity: 0.85;
}

/* 页边小注：划去 / 圈出 */
.shift__note {
  position: absolute;
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-primary);
  white-space: nowrap;
}
.shift__note--cross {
  top: -1.6em;
  right: -1.2em;
  transform: rotate(6deg);
}
.shift__note--circle {
  bottom: -1.8em;
  right: -0.6em;
  transform: rotate(-4deg);
}

.shift__arrow {
  font-family: var(--tb-font-display);
  font-size: clamp(1.5rem, 3vw, 2.6rem);
  color: var(--tb-primary);
}

.shift__lead {
  margin-top: clamp(18px, 4vh, 36px);
  font-size: clamp(1rem, 1.4vw, 1.2rem);
  color: var(--tb-text-secondary);
}

/* 案头账单：被红笔核销的小票 */
.receipt {
  justify-self: end;
  width: min(100%, 380px);
  padding: var(--tb-size-5) var(--tb-size-5) var(--tb-size-4);
  border: 1px dashed var(--tb-border-strong);
  border-radius: var(--tb-radius-md);
  background: var(--hv-alt-surface);
  box-shadow: var(--tb-shadow-3);
  transform: rotate(1.6deg);
  font-family: var(--font-mono);
}

.receipt__head {
  display: flex;
  justify-content: space-between;
  gap: var(--tb-size-3);
  padding-bottom: var(--tb-size-3);
  border-bottom: 1px dashed var(--tb-border-strong);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
}

.receipt__list {
  display: flex;
  flex-direction: column;
  gap: var(--tb-size-3);
  margin-top: var(--tb-size-4);
  list-style: none;
}

.receipt__list li {
  position: relative;
  display: flex;
  align-items: baseline;
  gap: var(--tb-size-2);
  font-size: var(--tb-text-xs);
  color: var(--tb-text-secondary);
}

.receipt__leader {
  flex: 1 1 auto;
  align-self: center;
  height: 1px;
  background: repeating-linear-gradient(90deg, var(--tb-border) 0 4px, transparent 4px 8px);
}

.receipt__list b {
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  color: var(--tb-text-primary);
}

/* 红笔核销线：默认已划（无 JS / reduce-motion 的静态终稿），滚动时由脚本重划 */
.receipt__cross {
  position: absolute;
  top: 50%;
  left: -4px;
  right: -4px;
  height: 2px;
  margin-top: -1px;
  border-radius: 1px;
  background: var(--tb-primary);
  transform-origin: left center;
}

.receipt__total {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  margin-top: var(--tb-size-4);
  padding-top: var(--tb-size-3);
  border-top: 1px dashed var(--tb-border-strong);
  font-size: var(--tb-text-xs);
  color: var(--tb-text-secondary);
}

.receipt__total b {
  font-size: 1.4rem;
  font-variant-numeric: tabular-nums;
  color: var(--tb-text-primary);
}

.receipt__mark {
  margin-top: var(--tb-size-3);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  text-align: right;
  color: var(--tb-primary);
}

/* ==========================================================================
   工序带 · 巨字转场：两行描边衬线巨字随整页滚动反向横移
   ========================================================================== */
.strip {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: clamp(8px, 2vh, 20px);
  padding-block: clamp(40px, 9vh, 96px);
  border-block: 1px solid var(--tb-border);
  overflow: hidden;
  mask-image: linear-gradient(90deg, transparent, #000 8%, #000 92%, transparent);
}

.strip__row {
  display: flex;
  align-items: baseline;
  gap: clamp(24px, 4vw, 64px);
  width: max-content;
  will-change: transform;
}

.strip__row span {
  display: inline-flex;
  align-items: baseline;
  gap: 0.32em;
  font-family: var(--tb-font-display);
  font-size: clamp(3.2rem, 8.4vw, 7.6rem);
  font-weight: var(--tb-weight-display);
  line-height: 1.1;
  white-space: nowrap;
  color: transparent;
  -webkit-text-stroke: 1.5px var(--tb-text-tertiary);
}
@supports not (-webkit-text-stroke: 1px #000) {
  .strip__row span {
    color: var(--tb-border-strong);
  }
}

/* 字后的红勾：这一道工序已被校对 */
.strip__row span i {
  font-style: normal;
  font-family: var(--font-mono);
  font-size: 0.2em;
  color: var(--tb-primary);
  -webkit-text-stroke: 0;
}

/* 第二行换成极淡的实心墨色，反向而行 */
.strip__row--b span {
  -webkit-text-stroke: 0;
  color: color-mix(in oklab, var(--tb-primary) 16%, transparent);
}

/* ---------- 章节页眉与幽灵序号（红批版式的「 Running head」） ---------- */
.stage__run {
  position: absolute;
  top: clamp(20px, 4vh, 36px);
  left: var(--stage-inset);
  display: inline-flex;
  align-items: center;
  gap: var(--tb-size-2);
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-widest);
  color: var(--tb-text-tertiary);
}
.stage__run::before {
  content: '';
  width: 7px;
  height: 7px;
  border: 1px solid var(--tb-primary);
  border-radius: 50%;
}

/* ==========================================================================
   03–08 · 舞台区块（版式参考 karot.jiejoe.com）
   满幅面板 + 编号 + 大字号；03 是 sticky 横向轨道，04 是整屏卡堆叠，
   06 是跑马灯。颜色仍全部取自 --tb-* 语义变量。
   ========================================================================== */
.stage,
.stack {
  /* 1360 内容列 + 最小 24px 安全边；窄屏时由媒体查询压到 24px */
  --stage-inset: max(var(--tb-size-5), calc((100% - 1360px) / 2));
}

.stage {
  position: relative;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: clamp(28px, 5vh, 56px);
  padding: clamp(56px, 9vh, 112px) var(--stage-inset);
  overflow: hidden;
}

.stage__head {
  max-width: 820px;
}

.stage__idx {
  display: inline-block;
  font-family: var(--font-mono);
  font-size: var(--tb-text-xs);
  font-variant-numeric: tabular-nums;
  letter-spacing: var(--tb-tracking-widest);
  color: var(--tb-text-tertiary);
}

.stage__eyebrow {
  display: flex;
  align-items: center;
  gap: var(--tb-size-2);
  margin-top: var(--tb-size-4);
  font-family: var(--font-mono);
  font-size: var(--tb-text-xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-secondary);
}

/* 三角标记沿用 karot 的小箭头，颜色用强调色 */
.stage__eyebrow::before {
  content: '';
  width: 0;
  height: 0;
  border-left: 7px solid var(--tb-primary);
  border-top: 4px solid transparent;
  border-bottom: 4px solid transparent;
}

.stage__title {
  margin-top: var(--tb-size-3);
  font-family: var(--tb-font-display);
  font-size: clamp(2.1rem, 4.4vw, 3.8rem);
  font-weight: var(--tb-weight-display);
  line-height: 1.06;
  letter-spacing: var(--tb-tracking-display);
  color: var(--tb-text-primary);
}

/* 每句标题的第二段用强调色，对应 karot 的「橙色第一行」 */
.stage__title em {
  font-style: normal;
  color: var(--tb-primary);
}

.stage__lead {
  margin-top: var(--tb-size-4);
  max-width: 54ch;
  font-size: var(--tb-text-lg);
  line-height: var(--tb-leading-normal);
  color: var(--tb-text-secondary);
}

/* ---------- 03 横向轨道 · 校样画廊 ----------
   满幅钉住横移：切角卡上下交错串在一条点线轨道上 */
.stage--rail {
  height: 100vh;
  padding-inline: 0;
  padding-block: clamp(64px, 10vh, 112px) clamp(40px, 7vh, 72px);
  justify-content: center;
  gap: clamp(32px, 6vh, 64px);
}

/* 右缘竖排 SCROLL 标签（karot 同款位置） */
.rail__scroll {
  position: absolute;
  top: 50%;
  right: clamp(10px, 1.6vw, 24px);
  z-index: 2;
  transform: translateY(-50%);
  writing-mode: vertical-rl;
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-widest);
  color: var(--tb-text-tertiary);
}

/* 页眉已移除：画廊独占本节，章序信息交给左上角 Running head 与右缘竖排标签 */

.rail {
  position: relative;
  flex: 0 0 auto;
  height: clamp(400px, 54vh, 560px);
  display: flex;
  overflow: hidden;
}

/* 首屏标题板：随轨道一起行进（karot 同构） */
.rail__intro {
  flex: 0 0 auto;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: var(--tb-size-4);
  width: clamp(320px, 32vw, 460px);
  padding-right: clamp(16px, 3vw, 56px);
}

.rail__intro-title {
  font-family: var(--tb-font-display);
  font-size: clamp(4.1rem, 6.4vw, 6.2rem);
  font-weight: var(--tb-weight-display);
  line-height: 1.14;
  letter-spacing: var(--tb-tracking-display);
  color: var(--tb-text-primary);
}
.rail__intro-title em {
  font-style: normal;
  color: var(--tb-primary);
}


.rail__track {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: stretch;
  gap: clamp(28px, 3vw, 64px);
  height: 100%;
  padding-inline: var(--stage-inset);
  will-change: transform;
}

/* 折角卡：左上斜切 + 右下折角（karot 折角掩膜的同构，像一张折了一角的校样） */
.rail__card {
  position: relative;
  flex: 0 0 auto;
  width: clamp(300px, 26vw, 420px);
}

.rail__plate {
  height: 100%;
  display: flex;
  flex-direction: column;
  /* 左缘加宽避开左上斜切；底部加高让内容停在右下折角上方 */
  padding: clamp(18px, 2.6vh, 26px);
  padding-left: calc(clamp(18px, 2.6vh, 26px) + 7%);
  padding-bottom: calc(clamp(18px, 2.6vh, 26px) + clamp(22px, 4vh, 42px));
  background: var(--hv-alt-surface);
  /* drop-shadow 沿折角轮廓投出，而不是沿矩形 */
  filter: drop-shadow(0 14px 26px color-mix(in oklab, var(--tb-brand-600) 16%, transparent));
  clip-path: polygon(
    7% 0,
    100% 0,
    100% 94%,
    77% 94%,
    71% 100%,
    0 100%,
    0 26%,
    7% 16%
  );
}

/* 工序连线：红笔随行进逐段描红（karot scrollline 同构） */
.rail__link {
  position: relative;
  flex: 0 0 clamp(64px, 8vw, 150px);
  align-self: center;
  height: 2px;
  background: repeating-linear-gradient(
    90deg,
    var(--tb-border-strong) 0 3px,
    transparent 3px 10px
  );
}
.rail__link i {
  position: absolute;
  inset: 0;
  background: var(--tb-primary);
  transform: scaleX(0);
  transform-origin: left center;
}
/* 进度指示已收敛到卡上的分页点与工序连线，不再有独立进度条 */

/* 卡底：分页点（本卡序号点亮）+ STEP 角标 */
.rail__card-foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--tb-size-3);
  margin-top: auto;
  padding-top: var(--tb-size-3);
}
.rail__points {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}
.rail__points i {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--tb-border-strong);
}
.rail__points i.is-on {
  background: var(--tb-primary);
}

/* 卡头：工序板号 + 右上角的验收勾 */
.rail__card-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: var(--tb-size-4);
}

.rail__tick {
  font-family: var(--font-mono);
  font-size: var(--tb-text-sm);
  color: var(--tb-primary);
}
.rail__tick::before {
  content: '✓';
}

/* ---------- 03 文档读取窗口：独占一屏 ---------- */
.docgen {
  width: 100%;
  max-width: 1360px;
  margin: 0 auto;
  background: var(--tb-bg-surface);
  border: 1px solid var(--tb-border);
  border-radius: var(--tb-radius-xl);
  box-shadow: var(--tb-shadow-4);
  overflow: hidden;
}

/* 纸面顶部：课时 + 标题 + 分隔线，与书页排版一致 */
.docgen__kicker {
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-widest);
  color: var(--tb-text-tertiary);
  text-align: center;
}

.docgen__rule {
  width: 64px;
  height: 1px;
  margin: var(--tb-size-4) auto var(--tb-size-6);
  background: var(--tb-primary-border);
}

/* 窗口主体：左纸面 + 右「生成依据」，与参考站点的三栏比例一致（1008 / 350 / 684） */
.docgen__body {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 350px;
}

.docgen__side {
  display: flex;
  flex-direction: column;
  gap: var(--tb-size-5);
  padding: var(--tb-size-5);
}

/* 模板文件 */
.docgen__source {
  display: flex;
  align-items: center;
  gap: var(--tb-size-3);
}

.docgen__thumb {
  flex: 0 0 auto;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: var(--tb-size-1);
  width: var(--tb-size-7);
  height: var(--tb-size-7);
  padding: var(--tb-size-1) var(--tb-size-2);
  border: 1px solid var(--tb-border);
  border-radius: var(--tb-radius-sm);
  background: var(--tb-paper-bg);
}

.docgen__thumb i {
  display: block;
  height: 2px;
  border-radius: 1px;
  background: var(--tb-border-strong);
}

.docgen__thumb i:nth-child(2) {
  width: 72%;
}

.docgen__thumb i:nth-child(3) {
  width: 88%;
}

.docgen__thumb i:nth-child(4) {
  width: 56%;
}

.docgen__source-name {
  font-size: var(--tb-text-sm);
  font-weight: 600;
  line-height: var(--tb-leading-snug);
  color: var(--tb-text-primary);
}

.docgen__source-meta {
  margin-top: var(--tb-size-1);
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
}

/* 本次需求：输入侧的依据，一条细竖线示意「引用」 */
.docgen__brief {
  padding: var(--tb-size-3);
  border-left: 2px solid var(--tb-primary-border);
  border-radius: 0 var(--tb-radius-sm) var(--tb-radius-sm) 0;
  background: var(--tb-bg-raised);
}

.docgen__brief-label {
  margin-bottom: var(--tb-size-1);
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
}

.docgen__brief-text {
  font-size: var(--tb-text-xs);
  line-height: var(--tb-leading-normal);
  color: var(--tb-text-secondary);
}

/* 字段表 */
.docgen__fields {
  display: flex;
  flex-direction: column;
  gap: var(--tb-size-3);
}

.docgen__field {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: var(--tb-size-3);
  padding: var(--tb-size-1) 0;
  cursor: default;
}

.docgen__field dt {
  display: inline-flex;
  align-items: center;
  gap: var(--tb-size-2);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
  white-space: nowrap;
  transition: color var(--tb-dur-2) var(--tb-ease-out);
}

.docgen__field dd {
  font-size: var(--tb-text-xs);
  color: var(--tb-text-secondary);
  text-align: right;
}

/* 识别点：静止只留一丝痕迹，读线扫到对应句才点亮（位移与透明度交给 GSAP） */
.docgen__field-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--tb-primary);
  opacity: 0.25;
}

/* 悬停联动只在能悬停的设备上生效；触摸端由脚本点按定位 */
@media (hover: hover) {
  .docgen__field:hover dt {
    color: var(--tb-text-secondary);
  }
}

/* 引用来源 */
.docgen__refs {
  display: flex;
  flex-direction: column;
  gap: var(--tb-size-2);
  padding-top: var(--tb-size-3);
  border-top: 1px solid var(--tb-border);
}

.docgen__refs-title {
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
}

.docgen__refs-list {
  display: flex;
  flex-direction: column;
  gap: var(--tb-size-1);
  list-style: none;
}

.docgen__ref {
  display: flex;
  align-items: baseline;
  gap: var(--tb-size-2);
  padding: var(--tb-size-1) 0;
  font-size: var(--tb-text-xs);
  line-height: var(--tb-leading-snug);
  color: var(--tb-text-secondary);
  transition: color var(--tb-dur-2) var(--tb-ease-out);
}

.docgen__ref-num {
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
  transition: color var(--tb-dur-2) var(--tb-ease-out);
}

@media (hover: hover) {
  .docgen__ref:hover {
    color: var(--tb-text-primary);
  }
  .docgen__ref:hover .docgen__ref-num {
    color: var(--tb-primary-text);
  }
}

/* 页脚：校验结论 + 颜色图例 */
.docgen__foot {
  display: flex;
  flex-direction: column;
  gap: var(--tb-size-3);
  margin-top: auto;
  padding-top: var(--tb-size-4);
  border-top: 1px solid var(--tb-border);
}

.docgen__check {
  display: flex;
  align-items: center;
  gap: var(--tb-size-1);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-success);
}

.docgen__check svg {
  flex: 0 0 auto;
  width: 1em;
  height: 1em;
}

.docgen__legend {
  display: flex;
  flex-wrap: wrap;
  gap: var(--tb-size-2) var(--tb-size-3);
  font-size: var(--tb-text-2xs);
  color: var(--tb-text-tertiary);
}

.docgen__legend span {
  display: inline-flex;
  align-items: center;
  gap: var(--tb-size-1);
}

.docgen__legend-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.docgen__legend-dot--cite {
  background: var(--tb-primary-text);
}

.docgen__legend-dot--ai {
  background: var(--tb-warning);
}

/* 读取控制：只换描边与底色，不做位移 */
.docgen__toggle {
  display: inline-flex;
  flex: 0 0 auto;
  align-items: center;
  gap: var(--tb-size-1);
  height: var(--tb-control-sm);
  padding: 0 var(--tb-size-3);
  border: 1px solid var(--tb-border);
  border-radius: var(--tb-radius-sm);
  background: transparent;
  color: var(--tb-text-secondary);
  font-family: inherit;
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  white-space: nowrap;
  cursor: pointer;
  transition:
    color var(--tb-dur-2) var(--tb-ease-out),
    border-color var(--tb-dur-2) var(--tb-ease-out),
    background var(--tb-dur-2) var(--tb-ease-out);
}

.docgen__toggle:hover {
  color: var(--tb-primary-text);
  border-color: var(--tb-primary-border);
  background: var(--tb-primary-soft);
}

.docgen__toggle svg {
  width: 1em;
  height: 1em;
}

/* 悬停右栏结论时，纸面上对应的句子浮一层同色淡底 */
.docgen__mark.is-linked {
  border-radius: var(--tb-radius-xs);
  background: color-mix(in oklab, currentColor 10%, transparent);
}

.docgen__bar {
  display: flex;
  align-items: center;
  gap: var(--tb-size-3);
  padding: var(--tb-size-2) var(--tb-size-4);
  border-bottom: 1px solid var(--tb-border);
  background: var(--tb-bg-surface);
}

.docgen__dots {
  display: inline-flex;
  gap: 6px;
}

.docgen__dots i {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--tb-border-strong);
}

.docgen__crumb {
  flex: 1 1 auto;
  min-width: 0;
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.docgen__status {
  display: inline-flex;
  flex: 0 0 auto;
  align-items: center;
  gap: var(--tb-size-2);
  padding: var(--tb-size-1) var(--tb-size-3);
  border-radius: var(--tb-radius-full);
  background: var(--tb-primary-soft);
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-primary-text);
  white-space: nowrap;
  transition:
    background var(--tb-dur-2) var(--tb-ease-out),
    color var(--tb-dur-2) var(--tb-ease-out);
}

.docgen__status.is-paused {
  background: var(--tb-bg-raised);
  color: var(--tb-text-secondary);
  box-shadow: inset 0 0 0 1px var(--tb-border);
}

.docgen__status.is-done {
  background: var(--tb-success-soft);
  color: var(--tb-success);
}

.docgen__status i {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: currentColor;
}

.docgen__status.is-scanning i {
  animation: docgenPulse 1.2s var(--tb-ease-inout) infinite;
}

@keyframes docgenPulse {
  0%,
  100% {
    opacity: 0.35;
    transform: scale(0.72);
  }
  50% {
    opacity: 1;
    transform: scale(1);
  }
}

.docgen__page {
  position: relative;
  flex: 1 1 auto;
  min-height: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  overflow: hidden;
  padding: clamp(32px, 5vh, 56px) clamp(24px, 5vw, 64px);
  background: var(--tb-paper-bg);
  border-right: 1px solid var(--tb-border);
}

/* 复位与重播时关掉过渡，否则会看到一次「倒放」 */
.docgen__prose.is-resetting .docgen__mark,
.docgen__prose.is-resetting :deep(.docgen__w) {
  transition: none;
}

.docgen__title {
  margin-top: var(--tb-size-3);
  font-family: var(--tb-font-display);
  font-size: clamp(1.7rem, 2.6vw, 2.4rem);
  text-align: center;
  letter-spacing: 0.06em;
  color: var(--tb-text-primary);
}

/* 正文列固定 684px 居中：窗口再宽也是书页式的阅读宽度 */
.docgen__prose {
  position: relative;
  max-width: 684px;
  margin: var(--tb-size-4) auto 0;
}

.docgen__para {
  font-family: var(--tb-font-display);
  font-size: var(--tb-text-lg);
  line-height: var(--tb-leading-loose);
  color: var(--tb-text-secondary);
}

.docgen__para + .docgen__para {
  margin-top: var(--tb-size-3);
}

.docgen__mark {
  background: none;
  color: var(--tb-primary-text);
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-underline-offset: 0.28em;
  text-decoration-color: currentColor;
  transition: text-decoration-color 420ms var(--tb-ease-out);
}

.docgen__mark--ai {
  color: var(--tb-warning);
}

.docgen__prose .docgen__mark:not(.is-drawn) {
  text-decoration-color: transparent;
}

/* 逐字片段由脚本生成、不带 scoped 标记，故用 :deep */
.docgen__prose :deep(.docgen__w) {
  color: inherit;
  transition: opacity 300ms var(--tb-ease-out);
}

.docgen__prose :deep(.docgen__w.is-unread) {
  opacity: 0.3;
}

.docgen__beam {
  position: absolute;
  z-index: 2;
  top: -2px;
  left: -8px;
  right: -8px;
  height: 2px;
  background: color-mix(in oklab, var(--tb-primary) 84%, transparent);
  box-shadow: 0 0 16px 4px color-mix(in oklab, var(--tb-primary) 22%, transparent);
  opacity: 0;
  pointer-events: none;
}

.rail__num {
  font-family: var(--font-mono);
  font-size: var(--tb-text-sm);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-primary);
}

.rail__title {
  margin-top: var(--tb-size-4);
  font-size: clamp(1.1rem, 1.5vw, 1.4rem);
  font-weight: 700;
  color: var(--tb-text-primary);
}

.rail__text {
  margin-top: var(--tb-size-2);
  font-size: var(--tb-text-sm);
  line-height: var(--tb-leading-normal);
  color: var(--tb-text-secondary);
}

/* 卡首插画：一张装裱在纸衬上的样张，弹性撑满卡身剩余高度 */
.rail__fig {
  flex: 1 1 auto;
  min-height: clamp(140px, 20vh, 220px);
  display: flex;
  margin: 0 0 var(--tb-size-4);
  padding: clamp(5px, 0.7vh, 9px);
  border: 1px solid var(--tb-border);
  background: var(--tb-paper-bg);
  box-shadow: var(--tb-shadow-1);
  overflow: hidden;
}
.rail__img {
  display: block;
  width: 100%;
  height: 100%;
  min-height: 100%;
  object-fit: cover;
  /* 构图略上移并放大：吃掉画布毛边（含水印位） */
  object-position: center 42%;
  transform: scale(1.06);
  transition: transform var(--tb-dur-4) var(--tb-ease-out);
}
@media (hover: hover) {
  .rail__card:hover .rail__img {
    transform: scale(1.12);
  }
}

/* 终点卡：工序走完，交付成稿（淡蓝卡面 + 入口） */
.rail__card--end .rail__plate {
  background: var(--tb-primary-soft);
}
.rail__card--end .rail__title {
  color: var(--tb-primary-text);
}
.rail__end-link {
  display: inline-flex;
  align-items: center;
  gap: var(--tb-size-2);
  margin-top: var(--tb-size-4);
  padding: var(--tb-size-2) var(--tb-size-4);
  border: 1px solid var(--tb-primary-border);
  border-radius: var(--tb-radius-sm);
  background: var(--tb-bg-surface);
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-primary-text);
  text-decoration: none;
  white-space: nowrap;
  transition:
    background var(--tb-dur-2) var(--tb-ease-out),
    border-color var(--tb-dur-2) var(--tb-ease-out);
}
@media (hover: hover) {
  .rail__end-link:hover {
    border-color: var(--tb-primary);
    background: var(--tb-bg-raised);
  }
}

.rail__meta {
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
}

/* 尾部留白：让终点卡也能推到画面中间 */
.rail__track::after {
  content: '';
  flex: 0 0 clamp(120px, 30vw, 520px);
}

/* ---------- 05 整屏卡堆叠 · 模板样张 ---------- */
.stack {
  position: relative;
}

.stack__card {
  position: sticky;
  top: 0;
  min-height: 100vh;
  display: flex;
  align-items: center;
  padding: clamp(56px, 9vh, 112px) var(--stage-inset);
  border-top: 1px solid var(--tb-border);
  background: var(--tb-paper-bg);
}

.stack__card:nth-child(2n) {
  background: var(--hv-alt-surface);
}

.stack__inner {
  position: relative;
  width: 100%;
  max-width: 1360px;
  margin: 0 auto;
  padding-right: min(40%, 460px);
}

/* 每页三条真实功能点：红勾标记（亮色红笔 / 暗色蓝笔） */
.stack__feats {
  display: flex;
  flex-direction: column;
  gap: var(--tb-size-3);
  margin-top: var(--tb-size-5);
  max-width: 46ch;
  list-style: none;
}
.stack__feats li {
  position: relative;
  padding-left: var(--tb-size-5);
  font-size: var(--tb-text-md);
  line-height: var(--tb-leading-normal);
  color: var(--tb-text-secondary);
}
.stack__feats li::before {
  content: '✓';
  position: absolute;
  left: 0;
  top: 0.1em;
  font-family: var(--font-mono);
  font-size: var(--tb-text-xs);
  font-weight: 700;
  color: var(--tb-primary);
}

/* 共享管线带：五个环节一览 */
.stack__pipe {
  margin-top: var(--tb-size-4);
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
}

.stack__title {
  position: relative;
  margin-top: var(--tb-size-4);
  font-family: var(--tb-font-display);
  font-size: clamp(3.2rem, 10vw, 8.5rem);
  font-weight: var(--tb-weight-display);
  line-height: 1;
  letter-spacing: var(--tb-tracking-display);
  color: var(--tb-text-primary);
}

.stack__text {
  position: relative;
  margin-top: var(--tb-size-4);
  max-width: 38ch;
  font-size: var(--tb-text-lg);
  line-height: var(--tb-leading-normal);
  color: var(--tb-text-secondary);
}

/* 右侧的模板样张：元信息 + 插画 + 红章 */
.stack__spec {
  position: absolute;
  right: 0;
  top: 50%;
  width: min(38%, 400px);
  height: clamp(340px, 46vh, 480px);
  transform: translateY(-50%) rotate(1.2deg);
  display: flex;
  flex-direction: column;
  gap: var(--tb-size-4);
  padding: var(--tb-size-5);
  border: 1px solid var(--tb-border);
  border-radius: var(--tb-radius-md);
  background: var(--tb-bg-surface);
  box-shadow: var(--tb-shadow-3);
}

.stack__spec-meta {
  margin: 0;
  padding-bottom: var(--tb-size-3);
  border-bottom: 1px solid var(--tb-border);
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
}

/* 插画样张：弹性撑满元信息与红章之间 */
.stack__spec-fig {
  flex: 1 1 auto;
  min-height: 0;
  margin: 0;
  border: 1px solid var(--tb-border);
  background: var(--tb-paper-bg);
  overflow: hidden;
}
.stack__spec-fig img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 45%;
}

/* 教研组的红章：这张样张已经被核对过 */
.stack__stamp {
  position: absolute;
  right: var(--tb-size-5);
  bottom: var(--tb-size-5);
  padding: var(--tb-size-2) var(--tb-size-4);
  border: 2px solid var(--tb-primary);
  border-radius: var(--tb-radius-sm);
  box-shadow: inset 0 0 0 1px color-mix(in oklab, var(--tb-primary) 40%, transparent);
  color: var(--tb-primary);
  font-family: var(--font-mono);
  font-size: var(--tb-text-xs);
  font-weight: 700;
  letter-spacing: var(--tb-tracking-widest);
  transform: rotate(-6deg);
  opacity: 0.92;
  user-select: none;
}
.stack__card:nth-child(2n) .stack__stamp {
  transform: rotate(5deg);
}

/* ---------- 06/07 常见疑问 · FAQ 版式 ----------
   参考 karot questions：居中副标（双向箭头夹一句口令）+ 两行大标题，
   下方是左问右答的问答带；常显行直接亮出，
   可折叠行点击开合，答案字符用 --i 顺延延迟逐个浮现 */
.stage--faq {
  padding-block: clamp(72px, 12vh, 140px);
}

.faq__content {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

/* 副标：左右箭头指向一条问答口令 */
.faq__subtitle {
  display: flex;
  align-items: center;
  gap: clamp(12px, 2vw, 28px);
  font-family: var(--font-mono);
  font-size: var(--tb-text-sm);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-secondary);
}

.faq__subtitle em {
  font-style: normal;
  color: var(--tb-primary);
}

.faq__arrow {
  width: clamp(34px, 4vw, 58px);
  height: auto;
  flex: none;
  fill: var(--tb-primary);
}

/* 左侧箭头镜像朝左，与右箭头相向 */
.faq__arrow--left {
  transform: scaleX(-1);
}

.faq__title {
  margin-top: var(--tb-size-4);
  font-family: var(--tb-font-display);
  font-size: clamp(2.4rem, 6vw, 5rem);
  font-weight: var(--tb-weight-display);
  line-height: 1.04;
  letter-spacing: var(--tb-tracking-display);
  color: var(--tb-text-primary);
}

.faq__title span {
  display: block;
}

.faq__title-accent {
  color: var(--tb-primary);
}

.faq__main {
  display: flex;
  flex-direction: column;
  gap: clamp(26px, 4.5vh, 44px);
  width: 100%;
  max-width: 920px;
  margin-inline: auto;
}

/* 一条问答 = 聊天流里的一问一答：问题气泡靠右、答案气泡靠左 */
.qa {
  display: flex;
  flex-direction: column;
  gap: clamp(12px, 2vh, 18px);
}

.qa__row {
  display: flex;
  align-items: center;
  gap: clamp(12px, 1.6vw, 22px);
}

.qa__row--q {
  justify-content: flex-end;
}

.qa__row--a {
  justify-content: flex-start;
}

.qa__icon {
  width: clamp(30px, 3vw, 44px);
  height: auto;
  flex: none;
  fill: currentColor;
}

.qa__icon--ask {
  color: var(--tb-primary);
}

/* 答案侧：项目 logo（TrueBuddy 柱状标志），随按钮主题蓝着色 */
.qa__icon--ans {
  width: clamp(30px, 3vw, 44px);
  color: var(--tb-primary);
}

.qa__text {
  display: block;
  margin: 0;
  min-width: 0;
  font-size: clamp(1.05rem, 1.5vw, 1.3rem);
  font-weight: 700;
  line-height: 1.45;
  transition: color var(--tb-dur-2) var(--tb-ease-out);
}

.qa__ch {
  display: inline-block;
}

/* 气泡：圆角矩形 + 双层伪元素描边（参考 karot _block 的 ::before/::after）——
   before 铺强调色作描边底，after 四边内缩 border 厚度垫面片色，
   两个圆角矩形相减即等宽描边 */
.qa__bubble {
  --radius: 14px;
  --border: 2px;
  --gap: 18px;
  max-width: min(100%, 720px);
}

/* 切角（对应 _clip_left/_clip_right）：问题块左下、答案块右下。
   polygon 同时写在元素与两个伪元素上（参考站同款写法）——
   描边底与内面被裁出同一条斜边，斜边描边只经历一次裁剪抗锯齿，保证闭合 */
.qa__bubble--q,
.qa__bubble--q::before,
.qa__bubble--q::after {
  clip-path: polygon(0% 0%, 100% 0%, 100% 100%, calc(0% + var(--gap)) 100%, 0% calc(100% - var(--gap)));
}

/* 答案气泡：实心浅面 + 右下切角 */
.qa__bubble--a {
  padding: 0.8em 1.4em;
  border-radius: var(--radius);
  background: var(--hv-alt-surface);
  color: var(--tb-text-primary);
  clip-path: polygon(0% 0%, 100% 0%, 100% calc(100% - var(--gap)), calc(100% - var(--gap)) 100%, 0% 100%);
  transform: translateZ(0);
}

/* 问题气泡：纯展示块（对应 _block），背景由双层伪元素承担；
   isolation 建立层叠上下文，确保 z-index: -1 的伪元素困在气泡内部。
   内边距交给内部 p 承担（见 .qa__bubble--q .qa__text） */
.qa__bubble--q {
  position: relative;
  isolation: isolate;
  text-align: left;
  color: var(--tb-primary-text);
  transform: translateZ(0);
}

.qa__bubble--q .qa__text {
  padding: 0.75em 1.35em;
}

/* 描边底：整块铺按钮主题蓝（明暗两态自动切换） */
.qa__bubble--q::before {
  content: "";
  position: absolute;
  width: 100%;
  height: 100%;
  border-radius: var(--radius);
  background-color: var(--tb-primary);
  z-index: -1;
}

/* 内面：四边内缩 border 厚度露出描边；hover/聚焦时过渡为强调色填充。
   切角比描边层大 0.8px：斜边缝隙 = (2·border + Δgap)/√2 = (3+0.8)/√2 ≈ 2.7px 法向，
   扣除两层 45° 斜边各自的抗锯齿过渡带（合计约 1.2px）后净描边 ≈ 1.5px，
   与四边等宽（逐像素采样实测校准；两层共用 --gap 时缝隙仅 2.1px，
   斜边描边会粗到 2px 或被抗锯齿吃掉） */
.qa__bubble--q::after {
  --gap: 16.8px;
  content: '';
  position: absolute;
  inset: var(--border);
  border-radius: calc(var(--radius) - var(--border));
  background: var(--tb-bg-surface);
  transition: background-color var(--tb-dur-2) var(--tb-ease-out);
  z-index: -1;
}

/* 可点击行（对应 qmq_question_clickable）：整行承载点击与键盘操作 */
.qa--fold .qa__question {
  cursor: pointer;
}
.qa__question:focus {
  outline: none;
}

.qa__bubble--a .qa__text {
  font-weight: 600;
}

/* 答案行：0fr→1fr 高度展开，折叠时气泡连同图标整体收起 */
.qa__answer {
  display: grid;
  grid-template-rows: 1fr;
  flex: 0 1 auto;
  max-width: min(100%, 760px);
}

.qa__answer-clip {
  overflow: hidden;
  min-height: 0;
}

.qa__answer-inner {
  display: flex;
  align-items: center;
  gap: clamp(12px, 1.6vw, 22px);
  padding-block: 2px;
}

/* 可折叠答案：默认收起（高度 0 + 透明），is-open 后展开、字符逐个浮回 */
.qa--fold .qa__answer {
  grid-template-rows: 0fr;
  opacity: 0;
  transition:
    grid-template-rows var(--tb-dur-3) var(--tb-ease-out),
    opacity var(--tb-dur-3) var(--tb-ease-out);
}

.qa--fold .qa__answer .qa__icon,
.qa--fold .qa__answer .qa__ch {
  opacity: 0;
  transform: translateY(80%);
  transition:
    opacity var(--tb-dur-3) var(--tb-ease-out),
    transform var(--tb-dur-3) var(--tb-ease-out);
}

.qa--fold .qa__answer .qa__ch {
  transform: translateY(110%);
  /* 每个字符按 --i 顺延延迟，展开时像被一支笔逐字带出 */
  transition-delay: calc(var(--i) * 18ms);
}

.qa--fold.is-open .qa__answer {
  grid-template-rows: 1fr;
  opacity: 1;
}

.qa--fold.is-open .qa__answer .qa__icon,
.qa--fold.is-open .qa__answer .qa__ch {
  opacity: 1;
  transform: translateY(0);
}

@media (hover: hover) {
  .qa--fold .qa__question:hover .qa__bubble--q::after {
    background: var(--tb-primary);
  }
  .qa--fold .qa__question:hover .qa__text {
    color: var(--tb-on-primary);
  }
}

/* 键盘聚焦给同样的填充态：反馈一律用填充，不画 outline */
.qa__question:focus-visible .qa__bubble--q::after {
  background: var(--tb-primary);
}
.qa__question:focus-visible .qa__text {
  color: var(--tb-on-primary);
}

/* 分隔线：两侧渐隐细线夹一句橙色 mono 批语 */
.qa__line {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  gap: clamp(14px, 2vw, 28px);
  font-family: var(--font-mono);
  font-size: var(--tb-text-sm);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-primary);
}

.qa__line i:first-child {
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--tb-border-strong));
}

.qa__line i:last-child {
  height: 1px;
  background: linear-gradient(90deg, var(--tb-border-strong), transparent);
}

/* ---------- 08 收尾 · 定稿页 ---------- */
.stage--cta {
  align-items: center;
  text-align: center;
  gap: var(--tb-size-5);
}

.stage__title--xl {
  font-size: clamp(2.4rem, 6.4vw, 5.4rem);
  line-height: 1;
}

/* 四角裁切线：这是最终定稿的那一版 */
.stage__crop {
  position: absolute;
  inset: clamp(16px, 3vh, 28px);
  pointer-events: none;
}
.stage__crop i {
  position: absolute;
  width: 18px;
  height: 18px;
  border: 0 solid var(--tb-border-strong);
}
.stage__crop i:nth-child(1) {
  left: 0;
  top: 0;
  border-left-width: 1px;
  border-top-width: 1px;
}
.stage__crop i:nth-child(2) {
  right: 0;
  top: 0;
  border-right-width: 1px;
  border-top-width: 1px;
}
.stage__crop i:nth-child(3) {
  left: 0;
  bottom: 0;
  border-left-width: 1px;
  border-bottom-width: 1px;
}
.stage__crop i:nth-child(4) {
  right: 0;
  bottom: 0;
  border-right-width: 1px;
  border-bottom-width: 1px;
}

/* 验收章：随章节入场盖下来 */
.stage__stamp {
  position: absolute;
  right: clamp(6%, 12vw, 18%);
  top: 22%;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
  padding: var(--tb-size-3) var(--tb-size-5);
  border: 2px solid var(--tb-primary);
  border-radius: var(--tb-radius-md);
  box-shadow: inset 0 0 0 1px color-mix(in oklab, var(--tb-primary) 40%, transparent);
  color: var(--tb-primary);
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  font-weight: 700;
  letter-spacing: var(--tb-tracking-widest);
  transform: rotate(-7deg);
  user-select: none;
  pointer-events: none;
}

/* 被红笔圈出的「看见」：圈在手绘路径上，不随逐词动画裁切 */
.final__word {
  position: relative;
  display: inline-block;
}
.final__ring {
  position: absolute;
  left: -10%;
  top: -16%;
  width: 120%;
  height: 132%;
  overflow: visible;
  pointer-events: none;
}
.final__ring path {
  fill: none;
  stroke: var(--tb-primary);
  stroke-width: 3px;
  stroke-linecap: round;
  vector-effect: non-scaling-stroke;
  opacity: 0.85;
}

.stage__cta-desc {
  max-width: 46ch;
  font-size: var(--tb-text-lg);
  color: var(--tb-text-secondary);
}

.stage__cta {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: var(--tb-size-4);
}

.stage__foot {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: var(--tb-size-5);
  margin-top: var(--tb-size-5);
  font-family: var(--font-mono);
  font-size: var(--tb-text-2xs);
  letter-spacing: var(--tb-tracking-wide);
  color: var(--tb-text-tertiary);
}

/* ===== 响应式 ===== */
/* 窄屏：封面改单栏，粒子画布居中并收窄 */
@media (max-width: 980px) {
  .hero__inner {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }
  .hero__visual {
    max-width: min(84vw, 420px);
    margin-inline: auto;
  }
}

@media (max-width: 1024px) {
  .stage,
  .stack {
    --stage-inset: var(--tb-size-5);
  }
  .shift {
    --stage-inset: var(--tb-size-5);
  }
  /* 文档窗口：右栏收窄，补充段落让位，窗口不至于拉成两三屏 */
  .docgen__body {
    grid-template-columns: minmax(0, 1fr) 280px;
  }
  .docgen__para--wide {
    display: none;
  }
  /* 宣言区：单栏，先读校样，再读图注。 */
  .vision__grid {
    grid-template-columns: 1fr;
    gap: var(--tb-size-6);
  }
  .vision__plate {
    order: -1;
    max-width: 520px;
    margin-inline: auto;
    width: 100%;
  }
  .rail__scroll {
    display: none;
  }
  /* FAQ 气泡流天然单列，窄屏只收窄气泡可用宽度 */
  .qa__bubble {
    max-width: 100%;
  }
}

@media (max-width: 768px) {
  .stage,
  .stack {
    --stage-inset: var(--tb-size-5);
  }
  .stage {
    padding-block: clamp(56px, 10vh, 96px);
  }
  /* 批注幕：单栏、小票居中，页边小注收起 */
  .shift {
    --stage-inset: var(--tb-size-5);
    height: 220vh;
  }
  .shift__pin {
    padding-block: 88px var(--tb-size-6);
  }
  .shift__stage {
    grid-template-columns: 1fr;
    align-content: center;
    gap: var(--tb-size-5);
  }
  .shift__word {
    font-size: clamp(2.6rem, 11vw, 4rem);
  }
  .shift__note {
    display: none;
  }
  .receipt {
    justify-self: center;
    width: min(100%, 360px);
    transform: rotate(0.8deg);
  }
  .receipt__list li {
    font-size: var(--tb-text-2xs);
  }
  .receipt__total b {
    font-size: 1.2rem;
  }
  /* 页眉在窄屏让位 */
  .stage__run {
    display: none;
  }
  .strip__row span {
    font-size: clamp(2.4rem, 10.5vw, 4rem);
  }
  /* 轨道不再 pin，退回原生横滑 + 吸附 */
  .stage--rail {
    height: auto;
    min-height: 0;
    justify-content: flex-start;
    padding-block: clamp(56px, 10vh, 96px);
  }
  .rail {
    overflow-x: auto;
    overflow-y: hidden;
    padding-bottom: var(--tb-size-3);
    scroll-snap-type: x mandatory;
    scrollbar-width: none;
    -webkit-overflow-scrolling: touch;
  }
  .rail__track {
    height: auto;
    padding-inline: var(--stage-inset);
  }
  .rail__intro {
    width: 78vw;
  }
  .rail__card {
    width: 78vw;
    min-height: 240px;
    scroll-snap-align: center;
  }
  /* 窄屏：窗口单列，右栏落到纸面下方，读取控制收成图标按钮 */
  .docgen {
    border-radius: var(--tb-radius-lg);
  }
  .docgen__counts {
    display: none;
  }
  .docgen__body {
    grid-template-columns: 1fr;
  }
  .docgen__page {
    border-right: none;
    border-bottom: 1px solid var(--tb-border);
  }
  .docgen__prose {
    max-width: none;
  }
  .docgen__toggle {
    width: var(--tb-control-md);
    height: var(--tb-control-md);
    justify-content: center;
    padding: 0;
  }
  .docgen__toggle-text {
    display: none;
  }
  .stack__inner {
    padding-right: 0;
  }
  .stack__spec {
    position: static;
    width: 100%;
    height: clamp(300px, 44vh, 400px);
    margin-top: var(--tb-size-5);
    transform: none;
  }
  .stage__title {
    font-size: clamp(1.9rem, 7.2vw, 2.6rem);
  }
  /* 收尾区：验收章收回正文流，跟在标题上方 */
  .stage__stamp {
    position: static;
    margin-inline: auto;
    transform: rotate(-4deg);
  }
}

@media (max-width: 600px) {
  #vision {
    padding-inline: var(--tb-size-4);
  }
  .vision__card {
    grid-template-columns: minmax(0, 1fr) clamp(56px, 16vw, 84px);
    grid-template-areas:
      'label drawing'
      'title drawing'
      'copy  copy';
    padding: 20px var(--tb-size-4);
  }
  .vision__card h3 {
    font-size: clamp(1.45rem, 6.4vw, 1.85rem);
  }
}

/* 小屏手机与横屏矮视口：评价段让位，窗口不超过一屏半 */
@media (max-width: 480px), (max-height: 560px) {
  .docgen__para--short {
    display: none;
  }
}

/* 矮视口：插画让位，保证 100vh 内放得下 */
@media (max-height: 720px) {
  .rail__fig {
    display: none;
  }
}
/* ===== 无障碍：尊重「减少动效」偏好 =====
   常驻装饰动画静止（内容仍可见），交互过渡取消；
   滚动编排动效由 GSAP 承担，见 composables/useSmoothScroll.js 与 09-样式规范.md §6.2 */
@media (prefers-reduced-motion: reduce) {
  .docgen__status.is-scanning i {
    animation: none;
  }
  .btn,
  .qa__answer,
  .qa__answer .qa__icon,
  .qa__answer .qa__ch,
  .qa__bubble--q::after,
  .qa__text,
  .docgen__mark { transition: none; }
  .docgen__prose :deep(.docgen__w) { transition: none; }
}
</style>
