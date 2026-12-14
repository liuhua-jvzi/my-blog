<script setup>
import { onMounted, onUnmounted, reactive, ref } from 'vue'

// 一层的户型：客厅、卧室、厨房。x / y 都是相对户型图的百分比，y 从底部算
const characters = [
  { name: 'GPT', image: 'gpt-q', x: 10, y: 45, line: '这个问题我想了 0.02 秒就有答案了。' },
  { name: 'Claude', image: 'claude-q', x: 23, y: 53, line: '我帮你看了下，第 3 行少个分号。' },
  { name: 'Gemini', image: 'gemini-q', x: 35, y: 46, line: '图片、代码、数学，都可以丢给我。' },
  { name: 'DeepSeek', image: 'deepseek-q', x: 47, y: 54, line: '别催，我在推理了，马上就好。' },
  { name: 'Qwen', image: 'qwen-q', x: 64, y: 56, line: '要不要我帮你把表格整理一下？' },
  { name: 'Kimi', image: 'kimi-q', x: 74, y: 57, line: '长文档丢进来吧，我读得完。' },
  { name: '豆包', image: 'doubao-q', x: 20, y: 9, line: '次卧归我啦，被子我叠好了。' },
  { name: 'Grok', image: 'grok-q', x: 34, y: 9, line: '我先讲个冷笑话……算了，不讲了。' },
  { name: 'GLM', image: 'glm-q', x: 45, y: 10, line: '厨房我熟，锅在左边第二格。' },
  { name: 'MiniMax', image: 'minimax-q', x: 66, y: 11, line: '浴室回声大，正好录个音。' },
]

const active = ref(null)
const sceneRef = ref(null)
const draggingIndex = ref(-1)
const positions = reactive(characters.map((item) => ({ x: item.x, y: item.y })))
let timer = 0
let dragState = null
let suppressClick = false

function talk(character) {
  clearTimeout(timer)
  if (active.value === character.name) {
    active.value = null
    return
  }
  active.value = character.name
  timer = setTimeout(() => {
    active.value = null
  }, 4200)
}

function close() {
  clearTimeout(timer)
  active.value = null
}

// 用事件委托绑定点击：这个页面在 hydration 后拿不到组件上的 @click，
// 直接监听容器更稳，键盘回车/空格触发的 click 也能接住。
function onSceneClick(event) {
  if (suppressClick) {
    suppressClick = false
    return
  }
  const button = event.target.closest('.cabin-char-btn')
  if (!button) {
    close()
    return
  }
  const character = characters.find((item) => item.name === button.dataset.name)
  if (character) talk(character)
}

/* ---------- 拖动角色 ---------- */
function clamp(value, min, max) {
  return Math.min(max, Math.max(min, value))
}

function onPointerDown(event) {
  if (event.button !== undefined && event.button !== 0) return
  const button = event.target.closest('.cabin-char-btn')
  if (!button) return
  const holder = button.closest('.cabin-char')
  const house = holder?.offsetParent
  if (!holder || !house) return

  const index = Number(holder.dataset.index)
  const position = positions[index]
  dragState = {
    index,
    house,
    pointerId: event.pointerId,
    startX: event.clientX,
    startY: event.clientY,
    originX: position.x,
    originY: position.y,
    moved: false,
  }
  draggingIndex.value = index
  document.addEventListener('pointermove', onPointerMove)
  document.addEventListener('pointerup', onPointerUp)
  document.addEventListener('pointercancel', onPointerUp)
}

function onPointerMove(event) {
  if (!dragState || event.pointerId !== dragState.pointerId) return
  const dx = event.clientX - dragState.startX
  const dy = event.clientY - dragState.startY
  if (!dragState.moved && Math.hypot(dx, dy) < 4) return

  dragState.moved = true
  const rect = dragState.house.getBoundingClientRect()
  const position = positions[dragState.index]
  position.x = clamp(dragState.originX + (dx / rect.width) * 100, 3, 97)
  position.y = clamp(dragState.originY - (dy / rect.height) * 100, 3, 97)
}

function onPointerUp() {
  if (!dragState) return
  if (dragState.moved) suppressClick = true
  draggingIndex.value = -1
  dragState = null
  document.removeEventListener('pointermove', onPointerMove)
  document.removeEventListener('pointerup', onPointerUp)
  document.removeEventListener('pointercancel', onPointerUp)
}

onMounted(() => {
  sceneRef.value?.addEventListener('click', onSceneClick)
  sceneRef.value?.addEventListener('pointerdown', onPointerDown)
})

onUnmounted(() => {
  sceneRef.value?.removeEventListener('click', onSceneClick)
  sceneRef.value?.removeEventListener('pointerdown', onPointerDown)
  document.removeEventListener('pointermove', onPointerMove)
  document.removeEventListener('pointerup', onPointerUp)
  document.removeEventListener('pointercancel', onPointerUp)
  clearTimeout(timer)
})
</script>

<template>
  <div class="cabin">
    <header class="cabin-head">
      <a class="cabin-back" href="/">
        <svg viewBox="0 0 24 24" width="16" height="16" aria-hidden="true">
          <path d="M19 12H6M11 6l-6 6 6 6" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
        </svg>
        回到小窝
      </a>
      <h1 class="cabin-title">六花的小屋</h1>
    </header>

    <section ref="sceneRef" class="cabin-scene" aria-label="小屋户型俯视图">
      <div class="house">
        <!-- 房间地面 -->
        <div class="room room-living"><span class="room-label">客厅</span></div>
        <div class="room room-bedroom"><span class="room-label">主卧</span></div>
        <div class="room room-second"><span class="room-label">次卧</span></div>
        <div class="room room-kitchen"><span class="room-label">厨房</span></div>
        <div class="room room-bath"><span class="room-label">卫生间</span></div>
        <div class="room room-hall"><span class="room-label">玄关</span></div>

        <!-- 客厅 -->
        <div class="furni f-sofa">
          <span class="f-cushion f-cushion-1"></span>
          <span class="f-cushion f-cushion-2"></span>
        </div>
        <div class="furni f-sidetable"></div>
        <div class="rug"></div>
        <div class="furni f-table"></div>
        <div class="furni f-plant"><span class="f-leaf f-leaf-1"></span><span class="f-leaf f-leaf-2"></span></div>
        <div class="furni f-tv"></div>

        <!-- 主卧 -->
        <div class="furni f-bed">
          <span class="f-pillow"></span>
          <span class="f-blanket"></span>
        </div>
        <div class="furni f-stand"></div>
        <div class="furni f-wardrobe"><span class="f-door"></span></div>

        <!-- 次卧 -->
        <div class="furni f-bed-single">
          <span class="f-pillow"></span>
          <span class="f-blanket"></span>
        </div>
        <div class="furni f-desk"></div>

        <!-- 厨房 -->
        <div class="furni f-counter">
          <span class="f-sink"></span>
          <span class="f-stove"></span>
        </div>
        <div class="furni f-fridge"></div>
        <div class="furni f-dining"></div>

        <!-- 卫生间 -->
        <div class="furni f-bathtub"><span class="f-water"></span></div>
        <div class="furni f-toilet"></div>
        <div class="furni f-basin"></div>

        <!-- 玄关 -->
        <div class="furni f-shoe"><span class="f-door"></span></div>
        <div class="f-doorway"></div>

        <!-- 角色 -->
        <div
          v-for="(character, i) in characters"
          :key="character.name"
          class="cabin-char"
          :class="{ 'is-active': active === character.name, 'is-dragging': draggingIndex === i }"
          :data-index="i"
          :style="{ left: `${positions[i].x}%`, bottom: `${positions[i].y}%`, '--cabin-i': i }"
        >
          <button
            type="button"
            class="cabin-char-btn"
            :data-name="character.name"
            :aria-label="`和 ${character.name} 说话，可直接拖动换位置`"
          >
            <span class="cabin-char-bob">
              <img
                :src="`/images/ai-companions/${character.image}.webp`"
                :alt="`${character.name} Q 版形象`"
                width="560"
                height="630"
                draggable="false"
                decoding="async"
              />
            </span>
            <span class="cabin-char-name">{{ character.name }}</span>
          </button>

          <Transition name="cabin-pop">
            <p v-if="active === character.name" class="cabin-bubble">{{ character.line }}</p>
          </Transition>
        </div>
      </div>
    </section>

    <p class="cabin-tip">户型是俯视的：客厅有沙发和茶几，卧室有床，厨房有灶台和冰箱 —— 点一下住在这里的伙伴试试。</p>
  </div>
</template>
