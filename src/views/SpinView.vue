<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
import { useRouter } from 'vue-router'
import {
  ArrowLeft, Users, Trophy, Shuffle,
  RotateCcw, Sparkles, X, Check, Trash2
} from 'lucide-vue-next'
import confetti from 'canvas-confetti'
import ChristmasHeader from '../components/ChristmasHeader.vue'

const router = useRouter()

const participants = ref([])
const winners = ref([])
const removedParticipants = ref([])

const winnerCount = ref(1)

const drawOpen = ref(false)
const drawing = ref(false)
const showResults = ref(false)

const activeIndex = ref(-1)
const selectedWinners = ref([])

let cancelled = false

const totalParticipants = computed(() => participants.value.length)

const densityClass = computed(() => {
  const n = participants.value.length
  if (n <= 30) return 'density-small'
  if (n <= 100) return 'density-medium'
  if (n <= 300) return 'density-large'
  return 'density-dense'
})

function delay(ms) {
  return new Promise(resolve => setTimeout(resolve, ms))
}

onMounted(() => {
  try {
    participants.value = JSON.parse(
      localStorage.getItem('participants') || '[]'
    )
    winners.value = JSON.parse(
      localStorage.getItem('winners') || '[]'
    )
    removedParticipants.value = JSON.parse(
      localStorage.getItem('removedParticipants') || '[]'
    )
  } catch {
    participants.value = []
    winners.value = []
    removedParticipants.value = []
  }
})

function saveData() {
  localStorage.setItem('participants', JSON.stringify(participants.value))
  localStorage.setItem('winners', JSON.stringify(winners.value))
  localStorage.setItem(
    'removedParticipants',
    JSON.stringify(removedParticipants.value)
  )
}

function goBack() {
  if (drawOpen.value) return
  router.push('/')
}

function openDraw() {
  if (drawing.value || participants.value.length === 0) return

  const count = Number(winnerCount.value)

  if (
    !Number.isInteger(count) ||
    count < 1 ||
    count > participants.value.length
  ) {
    alert(`Choose between 1 and ${participants.value.length} winners.`)
    return
  }

  selectedWinners.value = []
  activeIndex.value = -1
  showResults.value = false
  drawOpen.value = true
}

async function startDraw() {
  if (drawing.value || participants.value.length === 0) return

  const count = Number(winnerCount.value)

  if (
    !Number.isInteger(count) ||
    count < 1 ||
    count > participants.value.length
  ) {
    alert(`Choose between 1 and ${participants.value.length} winners.`)
    return
  }

  // Prevent duplicate draw execution.
  cancelled = false
  drawing.value = true
  showResults.value = false
  selectedWinners.value = []
  activeIndex.value = -1

  // Shuffle participant indexes.
  const pool = participants.value.map((_, index) => index)

  for (let i = pool.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1))
    ;[pool[i], pool[j]] = [pool[j], pool[i]]
  }

  // Exactly the requested number of winners.
  const finalIndexes = pool.slice(0, count)

  // Exactly one animation cycle per winner.
  for (let round = 0; round < count; round++) {
    const finalIndex = finalIndexes[round]

    for (let step = 0; step < 22; step++) {
      if (cancelled) return

      activeIndex.value = Math.floor(
        Math.random() * participants.value.length
      )

      const element = document.getElementById(
        `draw-name-${activeIndex.value}`
      )

      element?.scrollIntoView({
        behavior: 'auto',
        block: 'center',
        inline: 'center'
      })

      await delay(45 + step * 8)
    }

    if (cancelled) return

    // Lock in this winner.
    activeIndex.value = finalIndex

    selectedWinners.value.push({
      index: finalIndex,
      name: participants.value[finalIndex]
    })

    // Pause only between winners, never after the final winner.
    if (round < count - 1) {
      await delay(650)
    }
  }

  if (cancelled) return

  // Stop the drawing state immediately after the final winner.
  drawing.value = false

  // Brief pause before displaying the final results.
  await delay(1200)

  if (cancelled) return

  showResults.value = true

  confetti({
    particleCount: 250,
    spread: 150,
    origin: { y: 0.55 },
    colors: ['#D4A64E', '#FFD78A', '#FFF5DF', '#102A40'],
    zIndex: 200
  })
}

function finishDraw(removeWinners) {
  if (drawing.value || selectedWinners.value.length === 0) return

  const selected = [...selectedWinners.value]

  // Add winners to history.
  selected.forEach(item => {
    winners.value.push(item.name)
  })

  if (removeWinners) {
    // Remove indexes from highest to lowest.
    const sortedIndexes = selected
      .map(item => item.index)
      .sort((a, b) => b - a)

    sortedIndexes.forEach(index => {
      const removed = participants.value.splice(index, 1)[0]

      if (removed !== undefined) {
        removedParticipants.value.push(removed)
      }
    })
  }

  saveData()

  drawOpen.value = false
  showResults.value = false
  drawing.value = false
  activeIndex.value = -1
  selectedWinners.value = []
}

function closeDraw() {
  if (drawing.value) return

  drawOpen.value = false
  showResults.value = false
  activeIndex.value = -1
  selectedWinners.value = []
}

function resetWall() {
  if (drawing.value || drawOpen.value) return

  if (!confirm('Restore removed participants and clear winner history?')) {
    return
  }

  participants.value = [
    ...participants.value,
    ...removedParticipants.value
  ]

  winners.value = []
  removedParticipants.value = []

  saveData()
}

onBeforeUnmount(() => {
  cancelled = true
})
</script>

<template>
  <main class="wall-page">
    <button class="back-button" @click="goBack">
      <ArrowLeft :size="18" />
      Participants
    </button>

    <ChristmasHeader compact />

    <div class="wall-layout">
      <section class="wall-main">
        <div class="wall-heading">
          <div class="flex items-center gap-2">
            <Users :size="22" class="text-champagne" />
            <div>
              <h1 class="font-cinzel text-lg md:text-2xl font-bold text-champagne">
                PARTICIPANT NAME WALL
              </h1>
              <p class="text-[10px] text-ivory/50">
                Unified Christmas Celebration 2026
              </p>
            </div>
          </div>

          <div class="participant-count">
            <span>TOTAL PARTICIPANTS</span>
            <strong>{{ totalParticipants }}</strong>
          </div>
        </div>

        <div class="animation-status">
          <Sparkles :size="17" />
          <span>READY TO PICK A WINNER</span>
        </div>

        <div class="wall-grid-container welcome-panel">
          <Sparkles :size="48" class="text-champagne" />

          <h2 class="font-cinzel text-champagne text-2xl">
            READY FOR THE CELEBRATION?
          </h2>

          <p class="text-ivory/60 text-sm">
            {{ totalParticipants }} participants are ready for the lucky draw.
          </p>

          <p class="text-gold text-xs tracking-widest mt-3">
            LET THE CHRISTMAS SURPRISE BEGIN!
          </p>
        </div>

        <div class="draw-controls">
          <label for="winnerCount">WINNERS PER DRAW</label>
          <input
            id="winnerCount"
            v-model.number="winnerCount"
            type="number"
            min="1"
            :max="participants.length"
            :disabled="drawOpen"
          />

          <button
            class="random-button"
            @click="openDraw"
            :disabled="participants.length === 0"
          >
            <Shuffle :size="20" />
            RANDOM PICK
            <Sparkles :size="18" />
          </button>
        </div>
      </section>

      <aside class="wall-sidebar">
        <div class="sidebar-card">
          <div class="flex items-center gap-2">
            <Users :size="19" class="text-champagne" />
            <span class="text-xs text-ivory/70">Participants Remaining</span>
          </div>
          <h2 class="font-cinzel text-4xl font-bold text-champagne mt-2">
            {{ totalParticipants }}
          </h2>
        </div>

        <div class="history-card">
          <div class="flex items-center gap-2 mb-3">
            <Trophy :size="20" class="text-champagne" />
            <h2 class="font-cinzel text-sm font-semibold text-champagne">
              Winner History
            </h2>
            <span class="ml-auto history-count">{{ winners.length }}</span>
          </div>

          <div v-if="winners.length === 0" class="empty-history">
            No winners yet
          </div>

          <div v-else class="history-list">
            <div
              v-for="(winner, index) in winners"
              :key="index"
              class="history-item"
            >
              <span class="history-number">{{ index + 1 }}</span>
              <span class="history-name">{{ winner }}</span>
              <Trophy :size="13" class="text-gold shrink-0" />
            </div>
          </div>
        </div>

        <button
          @click="resetWall"
          :disabled="winners.length === 0 && removedParticipants.length === 0"
          class="reset-button"
        >
          <RotateCcw :size="15" />
          RESET NAME WALL
        </button>
      </aside>
    </div>

    <footer class="wall-footer">
      <p class="font-cinzel text-[10px] tracking-widest text-gold">
        12 DECEMBER 2026
      </p>
      <p class="text-[10px] text-ivory/40 mt-1">
        Unified Christmas Celebration
      </p>
    </footer>

    <!-- FULLSCREEN DRAW POPUP -->
    <Teleport to="body">
      <div v-if="drawOpen" class="draw-overlay">
        <div class="draw-topbar">
          <div>
            <p class="font-cinzel text-champagne text-lg md:text-2xl">
              UNIFIED CHRISTMAS CELEBRATION
            </p>
            <p class="text-ivory/50 text-xs">
              {{ participants.length }} PARTICIPANTS
            </p>
          </div>

          <button
            class="close-draw-button"
            @click="closeDraw"
            :disabled="drawing"
            title="Close"
          >
            <X :size="22" />
          </button>
        </div>

        <div v-if="!showResults" class="draw-content">
          <div class="draw-title">
            <Sparkles :size="20" />
            <span>
              {{ drawing ? 'SELECTING WINNERS...' : 'READY TO DRAW' }}
            </span>
            <Sparkles :size="20" />
          </div>

          <div class="draw-grid-scroll">
            <div class="draw-grid" :class="densityClass">
              <div
                v-for="(name, index) in participants"
                :key="`draw-${index}-${name}`"
                :id="`draw-name-${index}`"
                class="draw-name"
                :class="{
                  'draw-active': activeIndex === index,
                  'draw-selected': selectedWinners.some(w => w.index === index)
                }"
              >
                {{ name }}
              </div>
            </div>
          </div>

          <div class="draw-bottom">
            <p v-if="drawing" class="draw-progress">
              <template v-if="selectedWinners.length >= Number(winnerCount)">
                ALL WINNERS SELECTED
              </template>
              <template v-else>
                WINNER {{ selectedWinners.length + 1 }} OF {{ Number(winnerCount) }}
              </template>
            </p>

            <p v-else class="draw-progress">
              {{ winnerCount }} WINNER{{ winnerCount > 1 ? 'S' : '' }} WILL BE SELECTED
            </p>

            <button
              v-if="!drawing"
              class="start-draw-button"
              @click="startDraw"
            >
              <Shuffle :size="20" />
              START PICK
            </button>

            <div v-else class="drawing-label">
              <Sparkles :size="18" class="animate-spin" />
              PLEASE WAIT...
            </div>
          </div>
        </div>

        <!-- WINNER RESULTS -->
        <div v-else class="results-content">
          <Sparkles :size="35" class="text-champagne" />

          <h1 class="font-cinzel text-3xl md:text-5xl text-champagne">
            CONGRATULATIONS!
          </h1>

          <p class="text-ivory/60 text-xs tracking-[3px] mt-2">
            OUR {{ selectedWinners.length }} WINNER{{ selectedWinners.length > 1 ? 'S' : '' }}
          </p>

          <div class="winner-results-grid">
            <div
              v-for="(winner, index) in selectedWinners"
              :key="winner.index"
              class="winner-result-card"
            >
              <span>WINNER {{ index + 1 }}</span>
              <Trophy :size="23" />
              <strong>{{ winner.name }}</strong>
            </div>
          </div>

          <div class="winner-actions">
            <button class="keep-button" @click="finishDraw(false)">
              <Check :size="18" />
              KEEP WINNERS
            </button>

            <button class="remove-button" @click="finishDraw(true)">
              <Trash2 :size="18" />
              REMOVE WINNERS
            </button>
          </div>

          <p class="text-ivory/40 text-xs mt-4">
            Keep = winners remain eligible for the next draw.
            Remove = winners are removed from remaining participants.
          </p>
        </div>
      </div>
    </Teleport>
  </main>
</template>

<style scoped>
.wall-page {
  position: fixed;
  inset: 0;
  z-index: 10;
  width: 100%;
  height: 100dvh;
  display: flex;
  flex-direction: column;
  align-items: center;
  overflow: hidden;
  padding: 5px 24px;
}

.back-button {
  position: absolute;
  top: 15px;
  left: 25px;
  z-index: 30;
  display: flex;
  align-items: center;
  gap: 7px;
  font-size: 12px;
  color: #D4A64E;
}

.wall-layout {
  width: 100%;
  max-width: 1500px;
  flex: 1;
  min-height: 0;
  display: grid;
  grid-template-columns: minmax(0, 1fr) 260px;
  gap: 16px;
  margin: 5px auto;
}

.wall-main {
  min-width: 0;
  min-height: 0;
  display: flex;
  flex-direction: column;
  padding: 12px;
  border: 1px solid rgba(212,166,78,.3);
  border-radius: 17px;
  background: rgba(8,30,48,.65);
  backdrop-filter: blur(12px);
}

.wall-heading {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 10px;
  margin-bottom: 9px;
  flex-shrink: 0;
}

.participant-count {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
}

.participant-count span {
  font-size: 9px;
  color: rgba(255,245,223,.5);
}

.participant-count strong {
  font-family: 'Cinzel',serif;
  font-size: 27px;
  color: #FFD78A;
}

.animation-status {
  min-height: 34px;
  margin-bottom: 9px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  border: 1px solid rgba(212,166,78,.2);
  border-radius: 9px;
  background: rgba(3,17,30,.65);
  color: #D4A64E;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2px;
  flex-shrink: 0;
}

.wall-grid-container {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  scrollbar-width: thin;
  scrollbar-color: #D4A64E #071724;
}

.name-grid {
  display: grid;
  grid-template-columns: repeat(5,minmax(0,1fr));
  gap: 8px;
  padding: 3px;
}

.name-card {
  position: relative;
  min-width: 0;
  min-height: 53px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 12px 8px;
  border: 1px solid rgba(212,166,78,.25);
  border-radius: 9px;
  background: linear-gradient(145deg,rgba(18,52,76,.95),rgba(5,24,40,.95));
}

.name-number {
  position: absolute;
  top: 3px;
  left: 6px;
  color: rgba(255,215,138,.45);
  font-size: 8px;
}

.name-label {
  color: #FFF5DF;
  font-size: clamp(10px,1vw,14px);
  font-weight: 500;
  text-align: center;
  overflow-wrap: anywhere;
}

.draw-controls {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 12px;
}

.draw-controls label {
  color: #D4A64E;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1px;
}

.draw-controls input {
  width: 65px;
  padding: 9px;
  border: 1px solid rgba(212,166,78,.5);
  border-radius: 8px;
  background: #071724;
  color: #FFD78A;
  text-align: center;
  outline: none;
}

.random-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  min-width: min(340px,100%);
  min-height: 48px;
  padding: 10px 18px;
  border-radius: 11px;
  background: linear-gradient(110deg,#D4A64E,#FFE0A0,#D4A64E);
  color: #071724;
  font-size: 14px;
  font-weight: 900;
  letter-spacing: 3px;
  box-shadow: 0 4px 18px rgba(212,166,78,.2);
}

.random-button:disabled {
  opacity: .45;
}

.wall-sidebar {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 12px;
  min-height: 0;
  overflow: hidden;
}

.sidebar-card,.history-card {
  padding: 17px;
  border: 1px solid rgba(212,166,78,.3);
  border-radius: 15px;
  background: rgba(8,30,48,.7);
}

.history-card {
  display: flex;
  flex-direction: column;
  min-height: 0;
  max-height: 45dvh;
}

.history-count {
  padding: 4px 9px;
  border-radius: 20px;
  background: rgba(212,166,78,.15);
  color: #FFD78A;
  font-size: 11px;
}

.empty-history {
  text-align: center;
  padding: 22px 5px;
  color: rgba(255,245,223,.4);
  font-size: 11px;
}

.history-list {
  display: flex;
  flex-direction: column;
  gap: 7px;
  overflow-y: auto;
  min-height: 0;
}

.history-item {
  display: flex;
  align-items: center;
  gap: 9px;
  padding: 9px;
  border: 1px solid rgba(212,166,78,.12);
  border-radius: 8px;
  background: rgba(3,17,30,.7);
}

.history-number {
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
  background: rgba(212,166,78,.2);
  color: #FFD78A;
  font-size: 10px;
  flex-shrink: 0;
}

.history-name {
  flex: 1;
  min-width: 0;
  color: #FFF5DF;
  font-size: 11px;
  overflow-wrap: anywhere;
}

.reset-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px;
  border: 1px solid rgba(212,166,78,.3);
  border-radius: 10px;
  color: #D4A64E;
  font-size: 10px;
  font-weight: 700;
}

.reset-button:disabled {
  opacity: .3;
  cursor: not-allowed;
}

.empty-wall {
  min-height: 250px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #D4A64E;
}

.wall-footer {
  text-align: center;
  flex-shrink: 0;
  padding: 3px 0;
}

/* FULLSCREEN DRAW POPUP */

.draw-overlay {
  position: fixed;
  inset: 0;
  z-index: 150;
  width: 100vw;
  height: 100dvh;
  display: flex;
  flex-direction: column;
  padding: 18px 24px;
  overflow: hidden;
  background:
    radial-gradient(ellipse at top,#19374c 0%,#071724 60%,#030b13 100%);
}

.draw-topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-shrink: 0;
  padding-bottom: 12px;
  border-bottom: 1px solid rgba(212,166,78,.3);
}

.close-draw-button {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border: 1px solid rgba(212,166,78,.4);
  border-radius: 50%;
  color: #FFD78A;
}

.close-draw-button:disabled {
  opacity: .3;
}

.draw-content {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 12px;
}

.draw-title {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  color: #FFD78A;
  font-family: 'Cinzel',serif;
  font-size: clamp(13px,2vw,22px);
  letter-spacing: 3px;
  flex-shrink: 0;
  padding: 8px;
}

.draw-grid-scroll {
  flex: 1;
  width: 100%;
  min-height: 0;
  overflow: auto;
  padding: 10px 4px;
  scrollbar-color: #D4A64E #071724;
}

.draw-grid {
  display: grid;
  gap: 5px;
  width: 100%;
}

.density-small {
  grid-template-columns: repeat(auto-fit,minmax(150px,1fr));
}

.density-medium {
  grid-template-columns: repeat(auto-fit,minmax(110px,1fr));
}

.density-large {
  grid-template-columns: repeat(auto-fit,minmax(75px,1fr));
}

.density-dense {
  grid-template-columns: repeat(auto-fit,minmax(58px,1fr));
}

.draw-name {
  min-width: 0;
  min-height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 5px 3px;
  border: 1px solid rgba(212,166,78,.2);
  border-radius: 5px;
  background: rgba(16,42,64,.8);
  color: #FFF5DF;
  font-size: clamp(8px,1vw,13px);
  text-align: center;
  overflow-wrap: anywhere;
  transition: .08s;
}

.density-small .draw-name {
  min-height: 65px;
  font-size: 20px;
}

.density-medium .draw-name {
  min-height: 48px;
  font-size: 14px;
}

.density-large .draw-name {
  min-height: 34px;
  font-size: 10px;
}

.density-dense .draw-name {
  min-height: 28px;
  font-size: 8px;
}

.draw-active {
  z-index: 2;
  border: 2px solid #FFE0A0;
  background: linear-gradient(135deg,#D4A64E,#FFE0A0);
  color: #071724;
  font-weight: 900;
  transform: scale(1.06);
  box-shadow: 0 0 15px #D4A64E,0 0 28px rgba(255,215,138,.6);
}

.draw-selected {
  border-color: #FFD78A;
  background: rgba(212,166,78,.22);
  color: #FFD78A;
}

.draw-bottom {
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  padding-top: 10px;
}

.draw-progress {
  color: #FFD78A;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
}

.start-draw-button {
  min-width: 260px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 14px 28px;
  border-radius: 10px;
  background: linear-gradient(110deg,#D4A64E,#FFE0A0);
  color: #071724;
  font-weight: 900;
  letter-spacing: 3px;
}

.drawing-label {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #FFD78A;
  font-family: 'Cinzel',serif;
  letter-spacing: 2px;
}

/* RESULTS */

.results-content {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 20px 0;
}

.winner-results-grid {
  width: 100%;
  max-width: 1100px;
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(210px,1fr));
  gap: 14px;
  margin: 28px auto;
}

.winner-result-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 10px;
  padding: 22px 12px;
  border: 1px solid #D4A64E;
  border-radius: 14px;
  background: linear-gradient(145deg,rgba(18,52,76,.95),rgba(5,24,40,.95));
  color: #FFD78A;
  box-shadow: 0 0 18px rgba(212,166,78,.15);
}

.winner-result-card span {
  font-size: 10px;
  letter-spacing: 2px;
}

.winner-result-card strong {
  color: #FFF5DF;
  font-family: 'Cinzel',serif;
  font-size: clamp(14px,2vw,22px);
  overflow-wrap: anywhere;
}

.winner-actions {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 14px;
}

.keep-button,.remove-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  min-width: 190px;
  padding: 13px 20px;
  border-radius: 9px;
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 1px;
}

.keep-button {
  background: #D4A64E;
  color: #071724;
}

.remove-button {
  border: 1px solid #D4A64E;
  color: #FFD78A;
}

@media (max-width: 1000px) {
  .wall-layout {
    grid-template-columns: minmax(0,1fr) 210px;
  }

  .name-grid {
    grid-template-columns: repeat(4,minmax(0,1fr));
  }
}

@media (max-width: 650px) {
  .wall-page {
    padding: 5px 8px;
  }

  .back-button {
    top: 8px;
    left: 10px;
  }

  .wall-layout {
    grid-template-columns: minmax(0,1fr);
    grid-template-rows: minmax(0,1fr) 125px;
    gap: 7px;
  }

  .wall-main {
    padding: 8px;
  }

  .name-grid {
    grid-template-columns: repeat(2,minmax(0,1fr));
    gap: 6px;
  }

  .wall-sidebar {
    display: grid;
    grid-template-columns: 1fr 1fr;
    grid-template-rows: minmax(0,1fr) auto;
    gap: 6px;
  }

  .wall-sidebar > div {
    min-height: 0;
    padding: 8px;
    overflow-y: auto;
  }

  .wall-sidebar > button {
    grid-column: 1 / -1;
    padding: 6px;
  }

  .history-card {
    max-height: 100%;
  }

  .draw-overlay {
    padding: 12px 8px;
  }

  .density-dense {
    grid-template-columns: repeat(auto-fit,minmax(42px,1fr));
  }

  .density-dense .draw-name {
    font-size: 7px;
    min-height: 25px;
  }

  .winner-results-grid {
    grid-template-columns: repeat(auto-fit,minmax(140px,1fr));
    gap: 8px;
  }

  .winner-result-card {
    padding: 14px 8px;
  }
}
</style>








kasih codingan full