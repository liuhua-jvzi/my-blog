<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

// 每个角色在屋里的位置、大小与台词
const characters = [
  { name: 'GPT', image: 'gpt-q', x: 13, y: 13, s: 0.95, z: 3, line: '这个问题我想了 0.02 秒就有答案了。' },
  { name: 'Claude', image: 'claude-q', x: 30, y: 33, s: 0.78, z: 4, line: '我帮你看了下，第 3 行少个分号。' },
  { name: 'Gemini', image: 'gemini-q', x: 34.5, y: 13, s: 1.02, z: 3, line: '图片、代码、数学，都可以丢给我。' },
  { name: 'Grok', image: 'grok-q', x: 44, y: 13, s: 0.98, z: 3, line: '我先讲个冷笑话……算了，不讲了。' },
  { name: 'DeepSeek', image: 'deepseek-q', x: 54, y: 13, s: 1, z: 3, line: '别催，我在推理了，马上就好。' },
  { name: 'GLM', image: 'glm-q', x: 8, y: 71, s: 0.5, z: 5, line: '书架顶层视野不错，就是有点高。' },
  { name: 'Qwen', image: 'qwen-q', x: 64, y: 13, s: 0.98, z: 3, line: '要不要我帮你把表格整理一下？' },
  { name: 'Kimi', image: 'kimi-q', x: 79, y: 47, s: 0.5, z: 5, line: '长文档丢进来吧，我读得完。' },
  { name: '豆包', image: 'doubao-q', x: 74, y: 13, s: 0.94, z: 3, line: '在的在的，有事随时叫我。' },
  { name: 'MiniMax', image: 'minimax-q', x: 84, y: 13, s: 0.9, z: 3, line: '等一下，我在给这段配个音。' },
]

const active = ref(null)
const sceneRef = ref(null)
let timer = 0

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

// 用事件委托绑定点击：这个页面在 hydration 后没有拿到组件上的 @click，
// 直接监听容器更稳，键盘回车/空格触发的 click 也照样能接住。
function onSceneClick(event) {
  const button = event.target.closest('.cabin-char-btn')
  if (!button) {
    close()
    return
  }
  const character = characters.find((item) => item.name === button.dataset.name)
  if (character) talk(character)
}

onMounted(() => {
  sceneRef.value?.addEventListener('click', onSceneClick)
})

onUnmounted(() => {
  sceneRef.value?.removeEventListener('click', onSceneClick)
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
      <p class="cabin-sub">十个 AI 伙伴住在这里 · 点一下他们，会说句话</p>
    </header>

    <section ref="sceneRef" class="cabin-scene" aria-label="小屋场景">
      <!-- 房间结构 -->
      <div class="cabin-wall"></div>
      <div class="cabin-window">
        <div class="cabin-sky">
          <span class="cabin-moon"></span>
          <span class="cabin-star cabin-star-1"></span>
          <span class="cabin-star cabin-star-2"></span>
          <span class="cabin-star cabin-star-3"></span>
          <span class="cabin-star cabin-star-4"></span>
          <span class="cabin-star cabin-star-5"></span>
        </div>
        <div class="cabin-window-bar"></div>
      </div>
      <div class="cabin-lamp"><span class="cabin-lamp-glow"></span></div>
      <div class="cabin-sill"></div>
      <div class="cabin-art"><span></span></div>

      <div class="cabin-shelf">
        <span class="cabin-shelf-line cabin-shelf-line-1"></span>
        <span class="cabin-shelf-line cabin-shelf-line-2"></span>
        <span class="cabin-books cabin-books-1"></span>
        <span class="cabin-books cabin-books-2"></span>
        <span class="cabin-books cabin-books-3"></span>
      </div>

      <div class="cabin-floor"></div>
      <div class="cabin-rug"></div>
      <div class="cabin-sofa">
        <span class="cabin-sofa-back"></span>
        <span class="cabin-sofa-seat"></span>
        <span class="cabin-sofa-pillow"></span>
      </div>
      <div class="cabin-plant">
        <span class="cabin-leaf cabin-leaf-1"></span>
        <span class="cabin-leaf cabin-leaf-2"></span>
        <span class="cabin-leaf cabin-leaf-3"></span>
        <span class="cabin-pot"></span>
      </div>

      <div class="cabin-motes">
        <span></span><span></span><span></span><span></span><span></span>
      </div>

      <!-- 角色 -->
      <div
        v-for="(character, i) in characters"
        :key="character.name"
        class="cabin-char"
        :class="{ 'is-active': active === character.name }"
        :style="{
          left: `${character.x}%`,
          bottom: `${character.y}%`,
          zIndex: character.z,
          '--cabin-scale': character.s,
          '--cabin-i': i,
        }"
      >
        <button
          type="button"
          class="cabin-char-btn"
          :data-name="character.name"
          :aria-label="`和 ${character.name} 说话`"
        >
          <span class="cabin-char-bob">
            <img
              :src="`/images/ai-companions/${character.image}.webp`"
              :alt="`${character.name} Q 版形象`"
              width="560"
              height="630"
              loading="lazy"
              decoding="async"
            />
          </span>
          <span class="cabin-char-name">{{ character.name }}</span>
        </button>

        <Transition name="cabin-pop">
          <p v-if="active === character.name" class="cabin-bubble">{{ character.line }}</p>
        </Transition>
      </div>
    </section>

    <p class="cabin-tip">屋里偶尔会飘起灰尘，窗外的月亮会眨眼，角色也在轻轻呼吸 —— 这些都只是开始。</p>
  </div>
</template>
