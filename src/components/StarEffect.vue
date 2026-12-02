<script setup>
const stars = Array.from(
  { length: 120 },
  (_, index) => ({
    id: index,
    left: Math.random() * 100,
    size: Math.random() * 3 + 1,
    duration: Math.random() * 20 + 15,
    delay: -(Math.random() * 35),
    twinkle: Math.random() * 4 + 2,
    drift: Math.random() * 100 - 50,
  })
)

const shootingStars = Array.from(
  { length: 5 },
  (_, index) => ({
    id: index,
    top: Math.random() * 60,
    left: Math.random() * 80,
    delay: index * 3,
    duration: Math.random() * 4 + 7,
  })
)
</script>

<template>
  <div
    class="star-background"
    aria-hidden="true"
  >

    <!-- Ambient Golden Glow -->
    <div class="ambient-glow glow-one"></div>
    <div class="ambient-glow glow-two"></div>

    <!-- Floating Stars -->
    <span
      v-for="star in stars"
      :key="star.id"
      class="floating-star"
      :style="{
        left: `${star.left}%`,
        width: `${star.size}px`,
        height: `${star.size}px`,
        '--duration': `${star.duration}s`,
        '--delay': `${star.delay}s`,
        '--twinkle': `${star.twinkle}s`,
        '--drift': `${star.drift}px`,
      }"
    ></span>

    <!-- Shooting Stars -->
    <span
      v-for="star in shootingStars"
      :key="`shooting-${star.id}`"
      class="shooting-star"
      :style="{
        top: `${star.top}%`,
        left: `${star.left}%`,
        animationDelay: `${star.delay}s`,
        animationDuration: `${star.duration}s`,
      }"
    ></span>

  </div>
</template>

<style scoped>

/* ==============================
   BACKGROUND
============================== */

.star-background {
  position: fixed;
  inset: 0;

  width: 100%;
  height: 100%;

  overflow: hidden;

  pointer-events: none;

  z-index: 0;

  background: radial-gradient(
    ellipse at 50% 35%,
    #193b53 0%,
    #102a40 35%,
    #071724 85%
  );
}

/* ==============================
   FLOATING STARS
============================== */

.floating-star {
  position: absolute;

  bottom: -10px;

  border-radius: 50%;

  background: #ffd78a;

  box-shadow:
    0 0 5px #ffd78a,
    0 0 10px #d4a64e88;

  animation:
    float-up var(--duration)
    linear var(--delay) infinite,

    twinkle var(--twinkle)
    ease-in-out var(--delay) infinite;

  will-change: transform, opacity;
}

.floating-star:nth-of-type(3n) {
  background: #fff5df;

  box-shadow:
    0 0 6px #fff5df,
    0 0 12px #ffd78a;
}

@keyframes float-up {
  from {
    transform: translate3d(
      0,
      0,
      0
    );
  }

  to {
    transform: translate3d(
      var(--drift),
      -110dvh,
      0
    );
  }
}

@keyframes twinkle {
  0%,
  100% {
    opacity: 0.15;
  }

  50% {
    opacity: 1;
  }
}

/* ==============================
   SHOOTING STARS
============================== */

.shooting-star {
  position: absolute;

  width: 130px;
  height: 2px;

  border-radius: 50%;

  background: linear-gradient(
    90deg,
    transparent,
    #d4a64e88,
    #fff5df
  );

  box-shadow:
    0 0 6px #ffd78a66;

  opacity: 0;

  animation-name: shooting;

  animation-timing-function: linear;

  animation-iteration-count: infinite;

  will-change: transform, opacity;
}

.shooting-star::after {
  content: '';

  position: absolute;

  right: 0;
  top: -1px;

  width: 4px;
  height: 4px;

  border-radius: 50%;

  background: #fff5df;

  box-shadow:
    0 0 10px #ffd78a,
    0 0 20px #ffd78a;
}

@keyframes shooting {
  0%,
  65% {
    opacity: 0;

    transform:
      translate(-150px, -100px)
      rotate(35deg);
  }

  70% {
    opacity: 1;
  }

  90%,
  100% {
    opacity: 0;

    transform:
      translate(450px, 320px)
      rotate(35deg);
  }
}

/* ==============================
   AMBIENT LIGHT
============================== */

.ambient-glow {
  position: absolute;

  width: 450px;
  height: 450px;

  border-radius: 50%;

  background: radial-gradient(
    circle,
    #d4a64e15,
    transparent 70%
  );

  animation:
    glow-movement 12s
    ease-in-out infinite alternate;
}

.glow-one {
  top: -150px;
  left: -100px;
}

.glow-two {
  bottom: -150px;
  right: -100px;

  animation-delay: -6s;
}

@keyframes glow-movement {
  from {
    transform: translate(0, 0)
      scale(1);

    opacity: 0.4;
  }

  to {
    transform: translate(80px, 50px)
      scale(1.3);

    opacity: 0.9;
  }
}

/* ==============================
   MOBILE RESPONSIVE
============================== */

@media (max-width: 767px) {
  .floating-star:nth-of-type(2n) {
    display: none;
  }

  .ambient-glow {
    width: 250px;
    height: 250px;
  }

  .shooting-star {
    width: 80px;
  }
}

/* Accessibility */

@media (prefers-reduced-motion: reduce) {
  .floating-star {
    animation: none;
    bottom: auto;
    top: calc(var(--drift) + 50%);
    opacity: 0.5;
  }

  .shooting-star {
    display: none;
  }

  .ambient-glow {
    animation: none;
  }
}

</style>