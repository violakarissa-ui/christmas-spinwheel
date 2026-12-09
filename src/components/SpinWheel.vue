<script setup>
import {
  ref,
  watch,
  onMounted,
  onBeforeUnmount,
} from 'vue'

const props = defineProps({
  participants: {
    type: Array,
    default: () => [],
  },
})

const emit = defineEmits([
  'winner',
  'spinning',
])

const canvas = ref(null)
const rotation = ref(0)
const isSpinning = ref(false)
const currentName = ref('')

let shuffleTimer = null
let winnerTimer = null
let popupTimer = null

const SPIN_DURATION = 5000

// ==================================
// DRAW GOLDEN WHEEL
// ==================================

function drawWheel() {
  if (!canvas.value) return

  const ctx = canvas.value.getContext('2d')

  const size = 1000
  const center = size / 2
  const radius = 475

  canvas.value.width = size
  canvas.value.height = size

  ctx.clearRect(0, 0, size, size)

  const segments = 24
  const arc = (Math.PI * 2) / segments

  // Decorative wheel segments

  for (let i = 0; i < segments; i++) {
    const start = i * arc
    const end = start + arc

    ctx.beginPath()
    ctx.moveTo(center, center)

    ctx.arc(
      center,
      center,
      radius,
      start,
      end
    )

    ctx.closePath()

    const gradient = ctx.createRadialGradient(
      center,
      center,
      50,
      center,
      center,
      radius
    )

    if (i % 2 === 0) {
      gradient.addColorStop(0, '#A87828')
      gradient.addColorStop(0.5, '#D4A64E')
      gradient.addColorStop(1, '#FFD78A')
    } else {
      gradient.addColorStop(0, '#071724')
      gradient.addColorStop(0.5, '#102A40')
      gradient.addColorStop(1, '#193B53')
    }

    ctx.fillStyle = gradient
    ctx.fill()

    ctx.strokeStyle = '#D4A64E'
    ctx.lineWidth = 2
    ctx.stroke()

    // Star decoration

    ctx.save()

    ctx.translate(center, center)
    ctx.rotate(start + arc / 2)

    ctx.font = 'bold 42px Georgia'
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'

    ctx.fillStyle =
      i % 2 === 0
        ? '#102A40'
        : '#FFD78A'

    ctx.fillText('✦', radius - 75, 0)

    ctx.restore()
  }

  // Inner decorative circle

  ctx.beginPath()

  ctx.arc(
    center,
    center,
    330,
    0,
    Math.PI * 2
  )

  ctx.strokeStyle = '#FFD78A55'
  ctx.lineWidth = 2
  ctx.stroke()

  // Outer golden border

  const borderGradient =
    ctx.createLinearGradient(
      0,
      0,
      size,
      size
    )

  borderGradient.addColorStop(0, '#FFF5DF')
  borderGradient.addColorStop(0.3, '#D4A64E')
  borderGradient.addColorStop(0.6, '#FFD78A')
  borderGradient.addColorStop(1, '#A87828')

  ctx.beginPath()

  ctx.arc(
    center,
    center,
    radius,
    0,
    Math.PI * 2
  )

  ctx.strokeStyle = borderGradient
  ctx.lineWidth = 18
  ctx.stroke()

  // Outer golden lights

  const lights = 72

  for (let i = 0; i < lights; i++) {
    const angle =
      (i / lights) * Math.PI * 2

    const x =
      center + Math.cos(angle) * 475

    const y =
      center + Math.sin(angle) * 475

    ctx.beginPath()
    ctx.arc(x, y, 4, 0, Math.PI * 2)

    ctx.fillStyle =
      i % 2 === 0
        ? '#FFF5DF'
        : '#FFD78A'

    ctx.shadowColor = '#FFD78A'
    ctx.shadowBlur = 12

    ctx.fill()

    ctx.shadowBlur = 0
  }
}

// ==================================
// RANDOM PARTICIPANT
// ==================================

function randomIndex(total) {
  return Math.floor(Math.random() * total)
}

// ==================================
// LIVE NAME SHUFFLE
// ==================================

function startNameShuffle(names) {
  const startedAt = performance.now()

  function shuffle() {
    const elapsed =
      performance.now() - startedAt

    if (elapsed >= SPIN_DURATION - 150) {
      return
    }

    currentName.value =
      names[randomIndex(names.length)]

    const progress =
      elapsed / SPIN_DURATION

    // Slow down near the end

    const delay =
      55 + Math.pow(progress, 5) * 350

    shuffleTimer = setTimeout(
      shuffle,
      delay
    )
  }

  shuffle()
}

// ==================================
// SPIN WHEEL
// ==================================

function spin() {
  if (
    isSpinning.value ||
    props.participants.length === 0
  ) {
    return
  }

  const names = [...props.participants]

  const winnerIndex = randomIndex(names.length)
  const winnerName = names[winnerIndex]

  isSpinning.value = true

  emit('spinning', true)

  startNameShuffle(names)

  const extraRotation =
    2160 + Math.random() * 360

  rotation.value += extraRotation

  // Wheel berhenti setelah 5 detik
  winnerTimer = setTimeout(() => {
    clearTimeout(shuffleTimer)

    // Tampilkan nama pemenang
    currentName.value = winnerName

    // Tunggu 2 detik sebelum popup
    popupTimer = setTimeout(() => {
      isSpinning.value = false

      emit('spinning', false)

      emit('winner', {
        name: winnerName,
        index: winnerIndex,
      })

    }, 2000)

  }, SPIN_DURATION)
}

// ==================================
// LIFECYCLE
// ==================================

onMounted(() => {
  drawWheel()
})

watch(
  () => props.participants,
  () => {
    if (!isSpinning.value) {
      currentName.value = ''
    }
  },
  { deep: true }
)

onBeforeUnmount(() => {
  clearTimeout(shuffleTimer)
  clearTimeout(winnerTimer)
  clearTimeout(popupTimer)
})

defineExpose({
  spin,
})
</script>

<template>
  <div class="wheel-container">

    <!-- GOLDEN WHEEL -->

    <div class="wheel-visual">

      <!-- POINTER -->

      <div class="wheel-pointer"></div>

      <!-- ROTATING WHEEL -->

      <div
        class="wheel-rotator"
        :style="{
          transform: `rotate(${rotation}deg)`
        }"
      >

        <canvas
          ref="canvas"
          class="wheel-canvas"
        ></canvas>

      </div>

      <!-- CENTER STAR -->

      <div class="wheel-center">

        <span class="center-star">
          ✦
        </span>

      </div>

    </div>

    <!-- LIVE NAME SHUFFLE -->

    <div
      class="name-display"
      :class="{
        'name-spinning': isSpinning
      }"
    >

      <p class="name-label">

        {{
          isSpinning
            ? 'SELECTING A WINNER'
            : participants.length === 0
              ? 'DRAW COMPLETED'
              : 'CHRISTMAS LUCKY DRAW'
        }}

      </p>

      <h2
        class="live-name"
        aria-live="off"
      >

        {{
          currentName ||
          (
            participants.length
              ? 'Ready to Spin'
              : 'All Done!'
          )
        }}

      </h2>

      <div class="name-decoration">

        <span></span>

        <span class="small-star">
          ✦
        </span>

        <span></span>

      </div>

    </div>

  </div>
</template>

<style scoped>

/* ==================================
   WHEEL CONTAINER
================================== */

.wheel-container {
  width: min(100%, 750px);

  display: flex;
  flex-direction: column;
  align-items: center;

  gap: 6px;

  flex-shrink: 0;
}

/* ==================================
   WHEEL VISUAL
================================== */

.wheel-visual {
  position: relative;

  width: 100%;

  aspect-ratio: 1;

  filter: drop-shadow(
    0 0 20px #d4a64e44
  );
}

.wheel-rotator {
  width: 100%;
  height: 100%;

  transition:
    transform 5s
    cubic-bezier(
      0.12,
      0.75,
      0.15,
      1
    );

  will-change: transform;
}

.wheel-canvas {
  display: block;

  width: 100%;
  height: 100%;
}

/* ==================================
   GOLDEN POINTER
================================== */

.wheel-pointer {
  position: absolute;

  top: -2px;
  left: 50%;

  transform: translateX(-50%);

  width: clamp(
    25px,
    4dvh,
    42px
  );

  height: clamp(
    32px,
    5dvh,
    52px
  );

  background: linear-gradient(
    135deg,
    #FFF5DF,
    #FFD78A,
    #D4A64E
  );

  clip-path: polygon(
    0 0,
    100% 0,
    50% 100%
  );

  filter: drop-shadow(
    0 0 8px #FFD78A
  );

  z-index: 5;
}

/* ==================================
   CENTER STAR
================================== */

.wheel-center {
  position: absolute;

  top: 50%;
  left: 50%;

  transform: translate(-50%, -50%);

  width: 19%;

  aspect-ratio: 1;

  display: flex;
  align-items: center;
  justify-content: center;

  border-radius: 50%;

  background: radial-gradient(
    circle,
    #FFD78A,
    #D4A64E,
    #A87828
  );

  border: 3px solid #FFF5DF;

  box-shadow:
    0 0 25px #D4A64E88,
    inset 0 0 12px #FFF5DF55;

  z-index: 4;
}

.center-star {
  font-size: clamp(
    20px,
    5dvh,
    48px
  );

  color: #071724;

  line-height: 1;
}

/* ==================================
   LIVE NAME DISPLAY
================================== */

.name-display {
  width: 100%;

  padding: 6px 10px;

  text-align: center;

  border: 1px solid #D4A64E44;

  border-radius: 12px;

  background: linear-gradient(
    135deg,
    #102A40CC,
    #071724CC
  );

  box-shadow:
    0 0 20px #D4A64E15;

  flex-shrink: 0;
}

.name-label {
  font-family: 'Cinzel', serif;

  font-size: 9px;

  letter-spacing: 3px;

  color: #D4A64E;

  margin-bottom: 3px;
}

.live-name {
  font-family: 'Playfair Display', serif;

  font-size: clamp(
    16px,
    3dvh,
    30px
  );

  font-weight: 700;

  color: #FFF5DF;

  text-shadow:
    0 0 15px #FFD78A55;

  line-height: 1.2;

  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.name-decoration {
  display: flex;

  align-items: center;
  justify-content: center;

  gap: 8px;

  margin-top: 3px;
}

.name-decoration span:not(.small-star) {
  width: 35px;
  height: 1px;

  background: linear-gradient(
    90deg,
    transparent,
    #D4A64E,
    transparent
  );
}

.small-star {
  color: #FFD78A;
  font-size: 10px;
}

/* ==================================
   ANIMATION DURING SPIN
================================== */

.name-spinning {
  border-color: #FFD78A;

  animation:
    name-glow 1.5s
    ease-in-out infinite alternate;
}

@keyframes name-glow {
  from {
    box-shadow:
      0 0 10px #D4A64E22;
  }

  to {
    box-shadow:
      0 0 25px #D4A64E66;
  }
}

/* ==================================
   MOBILE
================================== */

@media (max-width: 767px) {
  .name-display {
    padding: 4px 8px;
  }

  .name-label {
    font-size: 8px;
    letter-spacing: 2px;
  }

  .live-name {
    font-size: 18px;
  }

  .wheel-container {
    gap: 3px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .name-spinning {
    animation: none;
  }
}

</style>