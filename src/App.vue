<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import html2canvas from 'html2canvas'

const gridSize = ref(3)
const goalTexts = ref<string[]>(Array(9).fill(''))
const bingoGoals = ref<string[]>(Array(9).fill(''))
const completed = ref<boolean[]>([])
const errorMessage = ref('')
const boardPanel = ref<HTMLElement | null>(null)
const isExporting = ref(false)
const isShuffled = ref(false)
const rewardTexts = ref<string[]>(Array(9).fill(''))
const bingoRewards = ref<string[]>(Array(9).fill(''))
const rewardMessage = ref('')
const showReward = ref(false)

const goalCount = computed(() => gridSize.value * gridSize.value)
const filledCount = computed(
  () => goalTexts.value.slice(0, goalCount.value).filter((goal) => goal.trim()).length,
)
const filledRewardCount = computed(
  () => rewardTexts.value.slice(0, goalCount.value).filter((reward) => reward.trim()).length,
)
const completedCount = computed(() => completed.value.filter(Boolean).length)
const progress = computed(() =>
  bingoGoals.value.length ? `${completedCount.value} / ${bingoGoals.value.length}` : '0 / 0',
)
const previewGoals = computed(() =>
  isShuffled.value ? bingoGoals.value : goalTexts.value.slice(0, goalCount.value),
)

type BingoLine = {
  id: string
  x1: number
  y1: number
  x2: number
  y2: number
  indices: number[]
}

const winningLines = computed<BingoLine[]>(() => {
  const size = gridSize.value
  const lines: BingoLine[] = []
  const center = (index: number) => ((index + 0.5) / size) * 100

  for (let row = 0; row < size; row += 1) {
    const indices = Array.from({ length: size }, (_, column) => row * size + column)
    if (indices.every((index) => completed.value[index])) {
      lines.push({
        id: `row-${row}`,
        x1: center(0),
        y1: center(row),
        x2: center(size - 1),
        y2: center(row),
        indices,
      })
    }
  }

  for (let column = 0; column < size; column += 1) {
    const indices = Array.from({ length: size }, (_, row) => row * size + column)
    if (indices.every((index) => completed.value[index])) {
      lines.push({
        id: `column-${column}`,
        x1: center(column),
        y1: center(0),
        x2: center(column),
        y2: center(size - 1),
        indices,
      })
    }
  }

  const mainDiagonal = Array.from({ length: size }, (_, index) => index * size + index)
  if (mainDiagonal.every((index) => completed.value[index])) {
    lines.push({
      id: 'diagonal-main',
      x1: center(0),
      y1: center(0),
      x2: center(size - 1),
      y2: center(size - 1),
      indices: mainDiagonal,
    })
  }

  const reverseDiagonal = Array.from({ length: size }, (_, index) => index * size + (size - 1 - index))
  if (reverseDiagonal.every((index) => completed.value[index])) {
    lines.push({
      id: 'diagonal-reverse',
      x1: center(size - 1),
      y1: center(0),
      x2: center(0),
      y2: center(size - 1),
      indices: reverseDiagonal,
    })
  }

  return lines
})

const lineCellIndices = computed(() =>
  new Set(winningLines.value.flatMap((line) => line.indices)),
)


const testGoals = [
  '每天閱讀三十分鐘',
  '存到旅行基金',
  '完成一次長程徒步',
  '學會一道料理',
  '每週運動三次',
  '整理房間與衣櫃',
  '學習一項新技能',
  '主動聯絡親友',
  '少滑手機一小時',
  '完成一個副業提案',
  '看完十本書',
  '養成早睡習習',
  '嘗試一個新興趣',
  '每月存款進帳',
  '參加一場活動',
  '寫下每週感謝清單',
  '完成一趟小旅行',
  '保持桌面整潔',
  '認識一位新朋友',
  '養成喝水習慣',
  '學會一首歌曲',
  '定期整理數位照片',
  '完成一份作品',
  '嘗試無痕生活',
  '每天散步',
  '完成線上課程',
  '固定寫日記',
  '學會冥想',
  '清理舊物',
  '規劃每月預算',
  '參與志工活動',
  '學會基本攝影',
  '改善睡眠環境',
  '定期運動',
  '完成健康檢查',
  '為家人準備驚喜',
]

const testRewards = [
  '一杯珍奶',
  '買一本喜歡的書',
  '週末咖啡時光',
  '新的一雙鞋',
  '電影之夜',
  '來一份甜點',
  '買一盆小植物',
  '下午茶犒賞',
  '外送晚餐',
  '買好看的文具',
  '點一個外送蛋糕',
  '進一本手帳',
  '去看展覽',
  '買香氛蠟燭',
  '點唱機兌換券',
]

function shuffledCopy<T>(items: T[]) {
  const copy = [...items]
  for (let index = copy.length - 1; index > 0; index -= 1) {
    const randomIndex = Math.floor(Math.random() * (index + 1))
    const currentItem = copy[index]
    const randomItem = copy[randomIndex]
    if (currentItem !== undefined && randomItem !== undefined) {
      copy[index] = randomItem
      copy[randomIndex] = currentItem
    }
  }
  return copy
}

function fillTestData() {
  const shuffledGoals = shuffledCopy(testGoals)
  const shuffledRewards = shuffledCopy(testRewards)
  goalTexts.value = Array.from({ length: goalCount.value }, (_, index) => {
    return shuffledGoals[index] ?? ''
  })
  rewardTexts.value = Array.from({ length: goalCount.value }, (_, index) => {
    return shuffledRewards[index % shuffledRewards.length] ?? ''
  })
  bingoGoals.value = Array(goalCount.value).fill('')
  bingoRewards.value = Array(goalCount.value).fill('')
  completed.value = Array(goalCount.value).fill(false)
  isShuffled.value = false
  errorMessage.value = ''
}

watch(gridSize, (size) => {
  goalTexts.value = Array.from({ length: size * size }, (_, index) => goalTexts.value[index] ?? '')
  rewardTexts.value = Array.from({ length: size * size }, (_, index) => rewardTexts.value[index] ?? '')
  bingoGoals.value = Array(size * size).fill('')
  bingoRewards.value = Array(size * size).fill('')
  completed.value = Array(size * size).fill(false)
  isShuffled.value = false
  errorMessage.value = ''
})

function shuffleGoals() {
  const goals = goalTexts.value
    .slice(0, goalCount.value)
    .map((goal) => goal.trim())
    .filter(Boolean)

  if (goals.length !== goalCount.value) {
    errorMessage.value = `請填寫全部 ${goalCount.value} 個目標`
    return
  }

  const shuffled = [...goals]
  for (let index = shuffled.length - 1; index > 0; index -= 1) {
    const randomIndex = Math.floor(Math.random() * (index + 1))
    const currentGoal = shuffled[index]
    const randomGoal = shuffled[randomIndex]
    if (currentGoal !== undefined && randomGoal !== undefined) {
      shuffled[index] = randomGoal
      shuffled[randomIndex] = currentGoal
    }
  }

  const rewards = rewardTexts.value
    .slice(0, goalCount.value)
    .map((reward) => reward.trim())
    .filter(Boolean)

  const shuffledRewards = [...rewards]
  for (let index = shuffledRewards.length - 1; index > 0; index -= 1) {
    const randomIndex = Math.floor(Math.random() * (index + 1))
    const currentReward = shuffledRewards[index]
    const randomReward = shuffledRewards[randomIndex]
    if (currentReward !== undefined && randomReward !== undefined) {
      shuffledRewards[index] = randomReward
      shuffledRewards[randomIndex] = currentReward
    }
  }

  const positions = Array.from({ length: goalCount.value }, (_, index) => index)
  for (let index = positions.length - 1; index > 0; index -= 1) {
    const randomIndex = Math.floor(Math.random() * (index + 1))
    const currentPosition = positions[index]
    const randomPosition = positions[randomIndex]
    if (currentPosition !== undefined && randomPosition !== undefined) {
      positions[index] = randomPosition
      positions[randomIndex] = currentPosition
    }
  }

  bingoRewards.value = Array(goalCount.value).fill('')
  const rewardLimit = Math.min(shuffledRewards.length, goalCount.value)
  for (let index = 0; index < rewardLimit; index += 1) {
    const position = positions[index]
    const reward = shuffledRewards[index]
    if (position !== undefined && reward !== undefined) {
      bingoRewards.value[position] = reward
    }
  }

  bingoGoals.value = shuffled
  completed.value = Array(goalCount.value).fill(false)
  isShuffled.value = true
  errorMessage.value = ''
}

function toggleCompleted(index: number) {
  const goal = previewGoals.value[index]?.trim()
  if (!goal) return

  completed.value[index] = !completed.value[index]
  if (completed.value[index]) {
    const reward = isShuffled.value
      ? bingoRewards.value[index]?.trim()
      : rewardTexts.value[index]?.trim()
    rewardMessage.value =
      reward ? `你獲得了「${reward}」` : `完成了「${goal}」`
    showReward.value = true
  }
}

function closeReward() {
  showReward.value = false
}

async function exportBoard() {
  if (!boardPanel.value || !bingoGoals.value.length || isExporting.value) return

  isExporting.value = true
  try {
    const canvas = await html2canvas(boardPanel.value, {
      backgroundColor: '#f4f1ea',
      scale: 3,
      useCORS: true,
    })

    const link = document.createElement('a')
    link.download = `2027-Bingo-${gridSize.value}x${gridSize.value}.png`
    link.href = canvas.toDataURL('image/png')
    link.click()
  } finally {
    isExporting.value = false
  }
}
</script>

<template>
  <main class="bingo-page">
    <section class="setup-panel">
      <div class="brand">
        <span class="brand-mark">✦</span>
        <span>NEW YEAR GOALS</span>
      </div>

      <div class="heading">
        <div class="heading-copy">
          <p class="eyebrow">MY 2027 WISHES</p>
          <h1>2027 新年目標 Bingo</h1>
          <p class="subtitle">選擇格數，寫下今年想完成的事，讓幸運之神為你排出專屬版圖。</p>
        </div>
      </div>

      <div class="size-section">
        <label>選擇表格大小</label>
        <div class="size-options" role="radiogroup" aria-label="選擇表格大小">
          <button
            v-for="size in [3, 4, 5, 6]"
            :key="size"
            type="button"
            :class="{ active: gridSize === size }"
            :aria-pressed="gridSize === size"
            @click="gridSize = size"
          >
            {{ size }} × {{ size }}
          </button>
        </div>
      </div>

      <div class="goals-header">
        <div>
          <label>輸入你的目標</label>
          <span>{{ filledCount }} / {{ goalCount }} 已填寫</span>
        </div>
      </div>

      <div class="goal-list" :class="{ 'goal-list-large': gridSize >= 5 }">
        <div v-for="(_, index) in goalCount" :key="index" class="goal-field">
          <span>{{ String(index + 1).padStart(2, '0') }}</span>
          <input
            v-model="goalTexts[index]"
            type="text"
            maxlength="40"
            :placeholder="`目標 ${index + 1}`"
            :aria-label="`目標 ${index + 1}`"
          />
        </div>
      </div>

      <div class="rewards-header">
        <div>
          <label>對應獎賞</label>
          <span>{{ filledRewardCount }} / {{ goalCount }} 已填寫</span>
        </div>
      </div>

      <div class="goal-list" :class="{ 'goal-list-large': gridSize >= 5 }">
        <div v-for="(_, index) in goalCount" :key="`reward-${index}`" class="goal-field">
          <span>{{ String(index + 1).padStart(2, '0') }}</span>
          <input
            v-model="rewardTexts[index]"
            type="text"
            maxlength="40"
            :placeholder="`獎賞 ${index + 1}`"
            :aria-label="`獎賞 ${index + 1}`"
          />
        </div>
      </div>

      <div class="action-buttons">
        <button class="test-fill-button" type="button" @click="fillTestData">
          <span>隨機填入測試資料</span>
          <span class="test-fill-icon">✦</span>
        </button>

        <p v-if="errorMessage" class="error-message" role="alert">{{ errorMessage }}</p>

        <button class="shuffle-button" type="button" @click="shuffleGoals">
          <span>隨機排入 Bingo</span>
          <span class="shuffle-icon">↗</span>
        </button>
      </div>
    </section>

    <section ref="boardPanel" class="board-panel">
      <div class="board-header">
        <div>
          <p>2027 GOAL BOARD</p>
          <h2>{{ gridSize }} × {{ gridSize }} BINGO</h2>
        </div>
        <div class="board-actions">
          <div class="progress">
            <span>達成進度</span>
            <strong>{{ progress }}</strong>
          </div>
          <div class="line-progress">
            <span>連線</span>
            <strong>{{ winningLines.length }}</strong>
          </div>
          <button
            v-if="bingoGoals.length"
            class="export-button"
            type="button"
            :disabled="isExporting"
            @click="exportBoard"
          >
            {{ isExporting ? '匯出中...' : '匯出圖片' }}
          </button>
        </div>
      </div>

      <div v-if="bingoGoals.length" class="board-wrap">
        <div
          class="bingo-board"
          :style="{ gridTemplateColumns: `repeat(${gridSize}, minmax(0, 1fr))` }"
        >
          <button
            v-for="(goal, index) in previewGoals"
            :key="index"
            type="button"
            class="bingo-cell"
            :class="{ completed: completed[index], 'line-cell': lineCellIndices.has(index) }"
            :aria-pressed="completed[index]"
            @click="toggleCompleted(index)"
          >
            <span class="cell-number">{{ String(index + 1).padStart(2, '0') }}</span>
            <span class="cell-text">{{ goal }}</span>
            <span class="check">✓</span>
          </button>
          <svg
            v-if="winningLines.length"
            class="bingo-lines"
            viewBox="0 0 100 100"
            preserveAspectRatio="none"
            aria-hidden="true"
          >
            <line
              v-for="line in winningLines"
              :key="line.id"
              class="bingo-line"
              :x1="line.x1"
              :y1="line.y1"
              :x2="line.x2"
              :y2="line.y2"
              vector-effect="non-scaling-stroke"
            />
          </svg>
        </div>
      </div>

    </section>

    <Transition name="reward">
      <div v-if="showReward" class="reward-overlay" role="presentation" @click.self="closeReward">
        <div class="reward-modal" role="dialog" aria-modal="true" aria-label="完成獎賞">
          <span class="reward-sparkle reward-sparkle-left">✦</span>
          <span class="reward-sparkle reward-sparkle-right">✦</span>
          <p>GOAL ACHIEVED</p>
          <h3>{{ rewardMessage }}</h3>
          <button type="button" @click="closeReward">太棒了！</button>
        </div>
      </div>
    </Transition>
  </main>
</template>

<style scoped>
.bingo-page {
  min-height: 100vh;
  display: grid;
  grid-template-columns: minmax(400px, 45%) 1fr;
  background: #f4f1ea;
  color: #171915;
}

.setup-panel {
  height: 100vh;
  overflow-y: auto;
  padding: 36px clamp(28px, 5vw, 72px) 40px;
  background: #fbfaf7;
  border-right: 1px solid #dad6cd;
}

.brand {
  display: flex;
  align-items: center;
  gap: 9px;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 0.18em;
}

.brand-mark {
  width: 27px;
  height: 27px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: #dff34a;
  font-size: 14px;
}

.heading {
  margin: 44px 0 28px;
  display: flex;
  align-items: center;
  gap: 16px;
}

.heading-copy {
  min-width: 0;
  flex: 1;
}

.eyebrow {
  color: #777a70;
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 0.22em;
  margin-bottom: 8px;
}

h1 {
  font-family: Georgia, 'Times New Roman', serif;
  font-size: clamp(38px, 4vw, 58px);
  line-height: 1.02;
  letter-spacing: -0.04em;
  margin-bottom: 14px;
}

.subtitle {
  max-width: 520px;
  color: #70736a;
  line-height: 1.7;
  font-size: 14px;
}

.size-section,
.goals-header {
  margin-bottom: 16px;
}

label,
.goals-header span {
  font-size: 12px;
  font-weight: 800;
}

.size-options {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 8px;
  margin-top: 9px;
}

.size-options button {
  height: 42px;
  border: 1px solid #d7d4cc;
  border-radius: 5px;
  background: #fff;
  color: #686b62;
  cursor: pointer;
  font-weight: 800;
  transition: 0.2s ease;
}

.size-options button:hover {
  border-color: #171915;
}

.size-options button.active {
  background: #171915;
  border-color: #171915;
  color: #fff;
}

.goals-header > div {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.goals-header span {
  color: #999b92;
  font-weight: 600;
}

.goal-list {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 7px;
  max-height: 260px;
  overflow-y: auto;
  padding-right: 4px;
}

.goal-list-large {
  grid-template-columns: repeat(3, minmax(0, 1fr));
  max-height: 220px;
}

.goal-field {
  min-width: 0;
  height: 44px;
  display: flex;
  align-items: center;
  border: 1px solid #dedbd3;
  border-radius: 5px;
  background: #fff;
  overflow: hidden;
}

.goal-field:focus-within {
  border-color: #171915;
  box-shadow: 0 0 0 2px rgba(23, 25, 21, 0.06);
}

.goal-field span {
  width: 38px;
  flex: none;
  text-align: center;
  color: #aaa;
  font-size: 10px;
  font-weight: 800;
  border-right: 1px solid #eeeae2;
}

.goal-field input {
  width: 100%;
  height: 100%;
  min-width: 0;
  border: 0;
  outline: 0;
  padding: 0 10px;
  background: transparent;
  color: #171915;
  font-size: 13px;
}

.goal-field input::placeholder {
  color: #bbbcb5;
}

.rewards-header {
  margin: 16px 0 8px;
}

.rewards-header > div {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.rewards-header span {
  color: #999b92;
  font-size: 12px;
  font-weight: 600;
}

.test-fill-button {
  width: 100%;
  height: 44px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border: 1px dashed #9b9e94;
  border-radius: 5px;
  background: #ece9df;
  color: #171915;
  cursor: pointer;
  padding: 0 7px 0 14px;
  font-size: 12px;
  font-weight: 800;
  box-shadow: none;
}

.test-fill-button:hover {
  border-color: #171915;
  border-style: solid;
  background: #e5e1d5;
  color: #171915;
}

.test-fill-icon {
  width: 30px;
  height: 30px;
  display: grid;
  place-items: center;
  border: 0;
  border-radius: 50%;
  background: #171915;
  color: #dff34a;
  font-size: 12px;
}

.action-buttons {
  display: grid;
  gap: 10px;
  margin-top: 14px;
}

.error-message {
  color: #b44d3a;
  font-size: 12px;
  margin: 0;
}

.shuffle-button {
  width: 100%;
  height: 54px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border: 0;
  border-radius: 5px;
  padding: 0 8px 0 20px;
  background: #dff34a;
  color: #171915;
  cursor: pointer;
  font-size: 14px;
  font-weight: 900;
  transition: transform 0.2s ease, background 0.2s ease;
}

.shuffle-button:hover {
  background: #d3e83d;
  transform: translateY(-1px);
}

.shuffle-icon {
  width: 38px;
  height: 38px;
  display: grid;
  place-items: center;
  border-radius: 4px;
  background: #171915;
  color: #fff;
  font-size: 18px;
}

.board-panel {
  height: 100vh;
  min-width: 0;
  padding: 36px clamp(28px, 4vw, 64px);
  display: flex;
  flex-direction: column;
}

.board-header {
  height: 82px;
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  border-bottom: 1px solid #d7d3c9;
}

.board-header p {
  color: #8b8e82;
  font-size: 10px;
  font-weight: 900;
  letter-spacing: 0.16em;
}

.board-header h2 {
  margin-top: 2px;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: 24px;
}

.progress {
  display: flex;
  align-items: baseline;
  gap: 10px;
  color: #85887e;
  font-size: 11px;
}

.board-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.line-progress {
  min-width: 58px;
  height: 38px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  border: 1px solid #d7d3c9;
  border-radius: 4px;
  background: #fbfaf7;
  color: #85887e;
  font-size: 11px;
}

.line-progress strong {
  color: #171915;
  font-size: 15px;
}

.export-button {
  height: 38px;
  border: 1px solid #171915;
  border-radius: 4px;
  padding: 0 14px;
  background: #171915;
  color: #fff;
  cursor: pointer;
  font-size: 12px;
  font-weight: 800;
}

.export-button:hover {
  background: #33362f;
}

.export-button:disabled {
  cursor: wait;
  opacity: 0.65;
}

.progress strong {
  color: #171915;
  font-size: 18px;
}

.board-wrap,
.empty-board {
  flex: 1;
  min-height: 0;
  display: grid;
  place-items: center;
  padding: 28px 0;
}

.bingo-board {
  width: min(72vh, 100%);
  aspect-ratio: 1;
  display: grid;
  gap: 8px;
  position: relative;
}

.bingo-cell {
  position: relative;
  min-width: 0;
  min-height: 0;
  border: 1px solid #cbc8be;
  border-radius: 4px;
  background: #fbfaf7;
  color: #171915;
  cursor: pointer;
  overflow: hidden;
  transition: 0.22s ease;
}

.bingo-cell:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 18px rgba(31, 32, 27, 0.08);
}

.bingo-cell.completed {
  background: #dff34a;
  border-color: #171915;
}

.bingo-cell.line-cell {
  animation: line-cell-pulse 0.9s ease-out both;
  box-shadow: inset 0 0 0 2px #171915, 0 0 18px rgba(223, 243, 74, 0.5);
}

@keyframes line-cell-pulse {
  0% {
    transform: scale(1);
  }
  45% {
    transform: scale(1.04);
  }
  100% {
    transform: scale(1);
  }
}

.bingo-lines {
  position: absolute;
  inset: 0;
  z-index: 10;
  width: 100%;
  height: 100%;
  pointer-events: none;
  overflow: visible;
}

.bingo-line {
  stroke: #171915;
  stroke-width: 6;
  stroke-linecap: round;
  fill: none;
  opacity: 1;
  stroke-dasharray: none;
  stroke-dashoffset: 0;
  filter: none;
}

.bingo-cell.completed .cell-text {
  text-decoration: line-through;
  text-decoration-thickness: 1px;
}

.cell-number {
  position: absolute;
  top: 8px;
  left: 9px;
  color: #aaa;
  font-size: 9px;
  font-weight: 900;
}

.completed .cell-number {
  color: #656b35;
}

.cell-text {
  display: -webkit-box;
  width: 100%;
  padding: 18px 10px 8px;
  overflow: hidden;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 4;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: clamp(11px, 1.15vw, 17px);
  line-height: 1.25;
  text-align: center;
  word-break: break-word;
}

.check {
  position: absolute;
  right: 7px;
  bottom: 30px;
  width: 19px;
  height: 19px;
  display: none;
  place-items: center;
  border-radius: 50%;
  background: #171915;
  color: #dff34a;
  font-size: 11px;
}

.completed .check {
  display: grid;
}


.reward-overlay {
  position: fixed;
  inset: 0;
  z-index: 30;
  display: grid;
  place-items: center;
  padding: 20px;
  background: rgba(23, 25, 21, 0.42);
  backdrop-filter: blur(4px);
}

.reward-modal {
  position: relative;
  width: min(420px, 100%);
  border: 1px solid #171915;
  border-radius: 8px;
  background: #fbfaf7;
  padding: 36px 34px 28px;
  text-align: center;
  box-shadow: 0 24px 60px rgba(23, 25, 21, 0.22);
}

.reward-modal p {
  color: #777a70;
  font-size: 10px;
  font-weight: 900;
  letter-spacing: 0.2em;
}

.reward-modal h3 {
  margin: 12px 0 24px;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: 28px;
  line-height: 1.25;
  overflow-wrap: anywhere;
}

.reward-modal button {
  height: 44px;
  border: 0;
  border-radius: 4px;
  background: #dff34a;
  color: #171915;
  padding: 0 22px;
  cursor: pointer;
  font-weight: 900;
}

.reward-sparkle {
  position: absolute;
  color: #d4d04a;
  font-size: 24px;
}

.reward-sparkle-left {
  top: 18px;
  left: 24px;
  transform: rotate(-12deg);
}

.reward-sparkle-right {
  right: 24px;
  bottom: 18px;
  transform: rotate(12deg);
}

.reward-enter-active,
.reward-leave-active {
  transition: opacity 0.18s ease;
}

.reward-enter-active .reward-modal,
.reward-leave-active .reward-modal {
  transition: transform 0.18s ease;
}

.reward-enter-from,
.reward-leave-to {
  opacity: 0;
}

.reward-enter-from .reward-modal,
.reward-leave-to .reward-modal {
  transform: translateY(10px) scale(0.98);
}

.empty-board {
  flex-direction: column;
  color: #999c91;
  text-align: center;
  font-size: 13px;
}

.empty-orbit {
  width: min(40vh, 320px);
  aspect-ratio: 1;
  display: grid;
  place-items: center;
  border: 1px dashed #c9c5ba;
  border-radius: 50%;
  margin-bottom: 22px;
  font-family: Georgia, 'Times New Roman', serif;
  font-size: clamp(28px, 4vw, 46px);
  color: #babdae;
}

@media (max-width: 900px) {
  .bingo-page {
    grid-template-columns: 1fr;
  }

  .setup-panel,
  .board-panel {
    height: auto;
  }

  .setup-panel {
    border-right: 0;
    border-bottom: 1px solid #dad6cd;
  }

  .board-panel {
    min-height: 650px;
  }

  .bingo-board {
    width: min(80vw, 560px);
  }
}

@media (max-width: 560px) {
  .setup-panel,
  .board-panel {
    padding: 24px 18px;
  }

  .heading {
    margin-top: 32px;
  }


  h1 {
    font-size: 38px;
  }

  .goal-list,
  .goal-list-large {
    grid-template-columns: 1fr;
  }

  .board-panel {
    min-height: 520px;
  }

  .board-header {
    height: 70px;
  }

  .progress span {
    display: none;
  }

  .bingo-board {
    gap: 4px;
  }

  .cell-text {
    padding: 18px 4px 4px;
    -webkit-line-clamp: 3;
  }
}
</style>
