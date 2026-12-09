<script setup>
import {
  ref,
  onMounted,
  onBeforeUnmount,
} from 'vue'

import { useRouter } from 'vue-router'

import {
  ArrowLeft,
  Users,
  Trophy,
  RotateCcw,
  Sparkles,
} from 'lucide-vue-next'

import confetti from 'canvas-confetti'

import ChristmasHeader from '../components/ChristmasHeader.vue'
import SpinWheel from '../components/SpinWheel.vue'
import WinnerModal from '../components/WinnerModal.vue'

const router = useRouter()

// Wheel Configuration
const wheel = ref(null)
const wheelSpace = ref(null)
const wheelSize = ref(300)

// Participants and Winners
const participants = ref([])
const winners = ref([])
const removedParticipants = ref([])

// Spin Status
const spinning = ref(false)
const showWinner = ref(false)

// Selected Winner
const selectedWinner = ref('')
const selectedIndex = ref(-1)

let resizeObserver = null

// ==================================
// Responsive Wheel Size
// ==================================

function updateWheelSize() {
  if (!wheelSpace.value) return

  const availableWidth =
    wheelSpace.value.clientWidth

  const availableHeight =
    wheelSpace.value.clientHeight

  wheelSize.value = Math.max(
    0,
    Math.min(
      availableWidth - 16,
      availableHeight - 110,
      750
    )
  )
}

// ==================================
// Load Saved Data
// ==================================

onMounted(() => {
  participants.value = JSON.parse(
    localStorage.getItem('participants') || '[]'
  )

  winners.value = JSON.parse(
    localStorage.getItem('winners') || '[]'
  )

  removedParticipants.value = JSON.parse(
    localStorage.getItem('removedParticipants') || '[]'
  )

  resizeObserver = new ResizeObserver(
    updateWheelSize
  )

  if (wheelSpace.value) {
    resizeObserver.observe(wheelSpace.value)
  }

  updateWheelSize()
})

onBeforeUnmount(() => {
  resizeObserver?.disconnect()
})

// ==================================
// Save Data
// ==================================

function saveData() {
  localStorage.setItem(
    'participants',
    JSON.stringify(participants.value)
  )

  localStorage.setItem(
    'winners',
    JSON.stringify(winners.value)
  )

  localStorage.setItem(
    'removedParticipants',
    JSON.stringify(removedParticipants.value)
  )
}

// ==================================
// Start Spin
// ==================================

function startSpin() {
  if (
    spinning.value ||
    showWinner.value ||
    !participants.value.length
  ) {
    return
  }

  wheel.value?.spin()
}

// ==================================
// Winner Announcement
// ==================================

function handleWinner(result) {
  selectedWinner.value = result.name
  selectedIndex.value = result.index

  showWinner.value = true

  confetti({
    particleCount: 200,
    spread: 120,

    origin: {
      y: 0.55,
    },

    colors: [
      '#D4A64E',
      '#FFD78A',
      '#FFF5DF',
      '#102A40',
    ],

    zIndex: 100,
  })
}

// ==================================
// Keep or Remove Winner
// ==================================

function closeWinner(removeName) {
  if (!showWinner.value) return

  if (
    selectedIndex.value >= 0 &&
    selectedIndex.value < participants.value.length
  ) {

    // Save winner to history
    winners.value.push(
      selectedWinner.value
    )

    // Remove Name selected
    if (removeName === true) {

      const removedName =
        participants.value.splice(
          selectedIndex.value,
          1
        )[0]

      removedParticipants.value.push(
        removedName
      )
    }

    // Keep Name selected:
    // Participant remains in the wheel

    saveData()
  }

  // Close popup
  showWinner.value = false

  selectedWinner.value = ''
  selectedIndex.value = -1
}

// ==================================
// Back to Participants
// ==================================

function goBack() {
  if (
    spinning.value ||
    showWinner.value
  ) {
    return
  }

  router.push('/')
}

// ==================================
// Reset Wheel
// ==================================

function resetWheel() {
  if (
    spinning.value ||
    showWinner.value
  ) {
    return
  }

  const confirmed = confirm(
    'Reset the wheel and clear winner history?'
  )

  if (!confirmed) return

  // Restore only removed participants
  participants.value = [
    ...participants.value,
    ...removedParticipants.value,
  ]

  // Clear winner history
  winners.value = []
  removedParticipants.value = []

  saveData()
}
</script>

<template>
  <main class="spin-page">

    <!-- BACK BUTTON -->
    <button
      @click="goBack"
      :disabled="spinning || showWinner"
      class="absolute top-4 left-4 md:left-8
      flex items-center gap-2 text-xs
      text-gold hover:text-champagne
      disabled:opacity-30 z-30
      cursor-pointer"
    >
      <ArrowLeft :size="18" />

      <span class="hidden md:inline">
        Participants
      </span>
    </button>

    <!-- HEADER -->
    <ChristmasHeader compact />

    <!-- MAIN CONTENT -->
    <div class="spin-layout">

      <!-- WHEEL AREA -->
      <section class="wheel-area">

        <div
          ref="wheelSpace"
          class="wheel-space"
        >

          <SpinWheel
            ref="wheel"
            :participants="participants"
            :style="{
              width: `${wheelSize}px`,
              margin: '0'
            }"
            @winner="handleWinner"
            @spinning="spinning = $event"
          />

        </div>

        <!-- SPIN BUTTON -->
        <button
          @click="startSpin"
          :disabled="
            spinning ||
            showWinner ||
            participants.length === 0
          "
          class="spin-button flex items-center
          justify-center gap-3 rounded-xl
          bg-linear-to-r from-gold
          via-champagne to-gold
          text-midnight font-bold
          tracking-[3px] shadow-lg
          hover:brightness-110 transition
          disabled:opacity-40
          disabled:cursor-not-allowed
          cursor-pointer"
        >

          <Sparkles :size="20" />

          {{
            spinning
              ? 'SPINNING...'
              : participants.length === 0
                ? 'COMPLETED'
                : 'SPIN NOW'
          }}

        </button>

      </section>

      <!-- SIDEBAR -->
      <aside class="sidebar">

        <!-- PARTICIPANTS REMAINING -->
        <div
          class="rounded-2xl border border-gold/30
          bg-navy/60 backdrop-blur-xl
          p-3 md:p-5 shrink-0"
        >

          <div class="flex items-center gap-2">

            <Users
              :size="20"
              class="text-champagne shrink-0"
            />

            <p
              class="text-xs md:text-sm
              text-ivory/70"
            >
              Participants Remaining
            </p>

          </div>

          <h2
            class="font-cinzel text-3xl md:text-5xl
            font-bold text-champagne mt-2"
          >
            {{ participants.length }}
          </h2>

        </div>

        <!-- WINNERS LIST -->
        <div
          class="winners-card rounded-2xl
          border border-gold/30 bg-navy/60
          backdrop-blur-xl p-3 md:p-5"
        >

          <div
            class="flex items-center gap-2
            mb-3 shrink-0"
          >

            <Trophy
              :size="20"
              class="text-champagne shrink-0"
            />

            <h2
              class="font-cinzel text-xs md:text-sm
              font-semibold text-champagne"
            >
              Winners
            </h2>

            <span
              class="ml-auto text-xs bg-gold/15
              text-champagne rounded-full
              px-2 py-1"
            >
              {{ winners.length }}
            </span>

          </div>

          <!-- Empty Winners -->
          <div
            v-if="winners.length === 0"
            class="text-center py-5
            text-xs text-ivory/40"
          >
            No winners yet
          </div>

          <!-- Winner History -->
          <div
            v-else
            class="winners-list space-y-2"
          >

            <div
              v-for="(winner, index) in winners"
              :key="index"
              class="flex items-center gap-2
              rounded-lg bg-midnight/70
              border border-gold/10 p-2.5"
            >

              <span
                class="w-7 h-7 rounded-full
                bg-gold/20 text-champagne
                flex items-center justify-center
                text-xs shrink-0"
              >
                {{ index + 1 }}
              </span>

              <span
                class="text-xs md:text-sm
                text-ivory break-words min-w-0"
              >
                {{ winner }}
              </span>

            </div>

          </div>

        </div>

        <!-- RESET BUTTON -->
        <button
          @click="resetWheel"
          :disabled="
            spinning ||
            showWinner ||
            winners.length === 0
          "
          class="flex items-center justify-center
          gap-2 rounded-xl border border-gold/30
          py-3 text-xs text-gold
          hover:bg-gold/10 transition
          disabled:opacity-30 shrink-0
          cursor-pointer"
        >

          <RotateCcw :size="15" />

          Reset Wheel

        </button>

      </aside>

    </div>

    <!-- FOOTER -->
    <footer class="text-center shrink-0 py-1">

      <p
        class="font-cinzel text-[10px]
        tracking-widest text-gold"
      >
        12 DECEMBER 2026
      </p>

      <p class="text-[10px] text-ivory/40">
        Unified Christmas Celebration
      </p>

    </footer>

    <!-- WINNER POPUP -->
    <WinnerModal
      :show="showWinner"
      :winner="selectedWinner"
      @close="closeWinner"
    />

  </main>
</template>

<style scoped>
.spin-page {
  position: fixed;
  inset: 0;

  z-index: 10;

  width: 100%;
  height: 100dvh;

  overflow: hidden;

  display: flex;
  flex-direction: column;
  align-items: center;

  padding: 4px 24px;
}

.spin-layout {
  width: 100%;
  max-width: 1450px;

  flex: 1;
  min-height: 0;

  display: grid;

  grid-template-columns:
    minmax(0, 1fr)
    minmax(220px, 300px);

  gap: 24px;

  align-items: stretch;

  margin: 0 auto;
}

.wheel-area {
  min-width: 0;
  min-height: 0;

  display: flex;
  flex-direction: column;
  align-items: center;

  gap: 4px;
}

.wheel-space {
  width: 100%;

  flex: 1;
  min-height: 0;

  display: flex;
  align-items: center;
  justify-content: center;
}

.spin-button {
  width: min(260px, 100%);
  min-height: 44px;

  padding: 10px 16px;

  flex-shrink: 0;

  font-size: 14px;
}

.sidebar {
  display: flex;
  flex-direction: column;

  justify-content: center;

  gap: 12px;

  min-width: 0;
  min-height: 0;

  overflow: hidden;
}

.winners-card {
  display: flex;
  flex-direction: column;

  min-height: 0;

  max-height: 40dvh;
}

.winners-list {
  min-height: 0;

  overflow-y: auto;

  padding-right: 4px;

  scrollbar-width: thin;

  scrollbar-color:
    #D4A64E
    #071724;
}

/* MOBILE RESPONSIVE */

@media (max-width: 767px) {
  .spin-page {
    padding: 4px 10px;
  }

  .spin-layout {
    grid-template-columns:
      minmax(0, 1fr);

    grid-template-rows:
      minmax(0, 1fr)
      minmax(0, 125px);

    gap: 6px;
  }

  .sidebar {
    display: grid;

    grid-template-columns:
      minmax(0, 1fr)
      minmax(0, 1fr);

    grid-template-rows:
      minmax(0, 1fr)
      auto;

    gap: 5px;
  }

  .sidebar > button {
    grid-column: 1 / -1;

    padding-top: 4px;
    padding-bottom: 4px;
  }

  .sidebar > div {
    min-height: 0;

    padding: 8px;

    overflow-y: auto;
  }

  .winners-card {
    max-height: 100%;
  }

  .spin-button {
    min-height: 36px;

    padding: 6px 10px;

    font-size: 12px;
  }
}

/* SMALL HEIGHT SCREEN */

@media (max-height: 600px)
  and (min-width: 768px) {

  .spin-layout {
    gap: 12px;
  }

  .sidebar {
    gap: 6px;
    overflow-y: auto;
    justify-content: flex-start;
  }

  .sidebar > div {
    padding: 10px;
  }

  .spin-button {
    min-height: 36px;

    padding: 6px 12px;
  }
}
</style>