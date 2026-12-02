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
    required: true,
  },
})

const emit = defineEmits([
  'winner',
  'spinning',
])

const canvas = ref(null)
const rotation = ref(0)
const spinning = ref(false)

let timer = null

const colors = [
  '#102A40',
  '#D4A64E',
  '#193B56',
  '#FFD78A',
]

function drawWheel() {
  if (!canvas.value) return

  const ctx = canvas.value.getContext('2d')

  const size = 1000
  const center = size / 2
  const radius = 480

  ctx.clearRect(0, 0, size, size)

  const names = props.participants
  const total = names.length

  // Empty wheel
  if (!total) {
    ctx.beginPath()

    ctx.arc(
      center,
      center,
      radius,
      0,
      Math.PI * 2
    )

    ctx.fillStyle = '#102A40'
    ctx.fill()

    ctx.strokeStyle = '#FFD78A'
    ctx.lineWidth = 12
    ctx.stroke()

    ctx.fillStyle = '#FFD78A'
    ctx.font = 'bold 40px Poppins, sans-serif'
    ctx.textAlign = 'center'
    ctx.textBaseline = 'middle'

    ctx.fillText(
      'All Done!',
      center,
      center - 120
    )

    return
  }

  const arc = (Math.PI * 2) / total

  names.forEach((name, index) => {
    const start = index * arc
    const end = start + arc

    // Draw segment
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

    ctx.fillStyle =
      colors[index % colors.length]

    ctx.fill()

    ctx.strokeStyle = '#D4A64E'
    ctx.lineWidth = 2
    ctx.stroke()

    // Draw participant name
    ctx.save()

    ctx.translate(center, center)
    ctx.rotate(start + arc / 2)

    const fontSize = Math.max(
      12,
      Math.min(38, 600 / total)
    )

    ctx.font =
      `600 ${fontSize}px Poppins, sans-serif`

    ctx.fillStyle =
      index % 2 === 0
        ? '#FFF5DF'
        : '#071724'

    ctx.textAlign = 'right'
    ctx.textBaseline = 'middle'

    const displayName =
      name.length > 25
        ? name.substring(0, 23) + '...'
        : name

    ctx.fillText(
      displayName,
      radius - 45,
      0,
      350
    )

    ctx.restore()
  })

  // Outer gold border
  const borderGradient =
    ctx.createLinearGradient(
      0,
      0,
      size,
      size
    )

  borderGradient.addColorStop(
    0,
    '#FFF5DF'
  )

  borderGradient.addColorStop(
    0.3,
    '#D4A64E'
  )

  borderGradient.addColorStop(
    0.6,
    '#FFD78A'
  )

  borderGradient.addColorStop(
    1,
    '#A66C22'
  )

  ctx.beginPath()

  ctx.arc(
    center,
    center,
    radius,
    0,
    Math.PI * 2
  )

  ctx.strokeStyle = borderGradient
  ctx.lineWidth = 15
  ctx.stroke()

  // Decorative lights
  for (let i = 0; i < 48; i++) {
    const angle =
      (i * Math.PI * 2) / 48

    ctx.beginPath()

    ctx.arc(
      center + radius * Math.cos(angle),
      center + radius * Math.sin(angle),
      5,
      0,
      Math.PI * 2
    )

    ctx.fillStyle = '#FFF5DF'
    ctx.fill()
  }
}

function spin() {
  if (
    spinning.value ||
    !props.participants.length
  ) {
    return
  }

  spinning.value = true

  emit('spinning', true)

  const total = props.participants.length

  // Select random winner
  const winnerIndex = Math.floor(
    Math.random() * total
  )

  const winnerName =
    props.participants[winnerIndex]

  const segmentAngle = 360 / total

  const targetAngle =
    winnerIndex * segmentAngle +
    segmentAngle / 2

  const finalAngle =
    ((270 - targetAngle) % 360 + 360) % 360

  const currentAngle =
    ((rotation.value % 360) + 360) % 360

  const extraRotation =
    (finalAngle - currentAngle + 360) % 360

  rotation.value +=
    360 * 6 + extraRotation

  timer = setTimeout(() => {
    spinning.value = false

    emit('winner', {
      name: winnerName,
      index: winnerIndex,
    })

    emit('spinning', false)
  }, 5000)
}

watch(
  () => props.participants,
  drawWheel,
  { deep: true }
)

onMounted(() => {
  drawWheel()

  document.fonts?.ready.then(() => {
    drawWheel()
  })
})

onBeforeUnmount(() => {
  clearTimeout(timer)
})

defineExpose({
  spin,
})
</script>

<template>
  <div class="wheel-container">

    <!-- GOLD POINTER -->
    <div class="pointer"></div>

    <!-- WHEEL -->
    <div
      class="wheel-rotator"
      :style="{
        transform: `rotate(${rotation}deg)`
      }"
    >

      <canvas
        ref="canvas"
        width="1000"
        height="1000"
        class="w-full h-full block"
      ></canvas>

    </div>

    <!-- CENTER DECORATION -->
    <div class="wheel-center">
      <span>✦</span>
    </div>

  </div>
</template>

<style scoped>
.wheel-container {
  position: relative;

  width: min(
    100%,
    750px,
    65dvh
  );

  aspect-ratio: 1;
  flex-shrink: 0;

  margin: 4px auto;
  border-radius: 50%;

  filter: drop-shadow(
    0 0 25px #d4a64e55
  );
}

.wheel-rotator {
  width: 100%;
  height: 100%;

  border-radius: 50%;

  transition: transform 5s cubic-bezier(
    0.12,
    0.75,
    0.15,
    1
  );
}

.pointer {
  position: absolute;

  top: -6px;
  left: 50%;

  transform: translateX(-50%);

  width: clamp(25px, 4dvh, 42px);
  height: clamp(32px, 5dvh, 52px);

  background: linear-gradient(
    135deg,
    #fff5df,
    #ffd78a,
    #b78127
  );

  clip-path: polygon(
    0 0,
    100% 0,
    50% 100%
  );

  z-index: 20;
}

.wheel-center {
  position: absolute;

  top: 50%;
  left: 50%;

  transform: translate(-50%, -50%);

  width: 15%;
  aspect-ratio: 1;

  border-radius: 50%;

  background: linear-gradient(
    135deg,
    #fff5df,
    #d4a64e,
    #a66c22
  );

  border: 3px solid #fff5df;

  display: flex;
  align-items: center;
  justify-content: center;

  box-shadow: 0 0 20px #0008;

  z-index: 10;
}

.wheel-center span {
  font-size: clamp(
    20px,
    5dvh,
    45px
  );

  color: #071724;
}
</style>