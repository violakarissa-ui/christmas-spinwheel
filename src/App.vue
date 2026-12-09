<script setup>
import StarEffect from './components/StarEffect.vue'
</script>

<template>
  <StarEffect />

  <RouterView />

  <!-- Watermark -->
  <div class="watermark">
    Developed by krs
  </div>
</template>

<style scoped>
.watermark {
  position: fixed;
  bottom: 8px;
  right: 14px;

  font-family: 'Poppins', sans-serif;
  font-size: 9px;
  font-weight: 300;
  letter-spacing: 0.8px;

  color: #D4A64E;
  opacity: 0.45;

  z-index: 40;
  pointer-events: none;
  user-select: none;
}

/* Responsive Mobile */
@media (max-width: 767px) {
  .watermark {
    bottom: 5px;
    right: 8px;
    font-size: 7px;
    letter-spacing: 0.4px;
  }
}
</style>