<script setup>
const stars = Array.from({ length: 90 }, (_, i) => ({
  id: i,
  left: Math.random() * 100 + '%',
  top: Math.random() * 100 + '%',
  size: Math.random() * 3 + 1 + 'px',
  delay: Math.random() * 5 + 's',
  duration: Math.random() * 3 + 2 + 's',
}))
</script>

<template>
  <div class="stars">
    <span
      v-for="star in stars"
      :key="star.id"
      class="star"
      :style="{
        left: star.left,
        top: star.top,
        width: star.size,
        height: star.size,
        animationDelay: star.delay,
        animationDuration: star.duration,
      }"
    ></span>
  </div>
</template>

<style scoped>
.stars {
  position: fixed;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
  z-index: 0;
}

.star {
  position: absolute;
  border-radius: 50%;
  background: #FFD78A;
  box-shadow: 0 0 8px #D4A64E;
  animation: twinkle infinite alternate ease-in-out;
}

@keyframes twinkle {
  from {
    opacity: 0.1;
    transform: scale(0.5);
  }

  to {
    opacity: 0.9;
    transform: scale(1.3);
  }
}
</style>