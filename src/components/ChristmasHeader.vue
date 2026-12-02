<script setup>
defineProps({
  compact: {
    type: Boolean,
    default: false,
  },
})
</script>

<template>
  <header
    class="relative text-center shrink-0"
    :class="compact ? 'pt-2 pb-1' : 'pt-4 pb-3'"
  >

    <!-- LOGOS -->
    <div
      class="flex justify-center items-center gap-5 md:gap-7 pt-2"
      :class="compact ? 'mb-1' : 'mb-3'"
    >

      <!-- Youth Pentecost -->
      <img
        src="/logo-youth-pentecost.png"
        alt="Youth Pentecost"
        class="object-contain"
        :class="compact
          ? 'w-11 h-11'
          : 'w-14 h-14 md:w-16 md:h-16'"
      />

      <!-- Gihon -->
      <img
        src="/logo-gihon.jpeg"
        alt="Gihon"
        class="object-contain rounded-full -translate-y-2"
        :class="compact
          ? 'w-14 h-14'
          : 'w-16 h-16 md:w-20 md:h-20'"
      />

      <!-- Junior Church -->
      <img
        src="/logo-junior-church.jpeg"
        alt="Junior Church"
        class="object-contain"
        :class="compact
          ? 'w-11 h-11'
          : 'w-14 h-14 md:w-16 md:h-16'"
      />

    </div>

    <!-- EVENT TITLE -->
    <p
      class="font-cinzel text-[10px] md:text-xs
      tracking-[3px] text-ivory"
    >
      UNIFIED CHRISTMAS CELEBRATION
    </p>

    <!-- CHRISTMAS THEME -->
    <h1
      class="font-playfair italic leading-tight mt-1"
      :class="compact
        ? 'text-xl md:text-3xl'
        : 'text-3xl md:text-5xl'"
    >
      <span class="gold-text">Shine</span> His Light,
      <br v-if="!compact" />
      <span class="gold-text">Share</span> His Love
    </h1>

    <!-- SPINWHEEL TITLE -->
    <div class="flex items-center justify-center gap-3 mt-2">

      <div class="w-10 h-px bg-gold"></div>

      <p
        class="font-cinzel text-[10px]
        tracking-[3px] text-champagne"
      >
        CHRISTMAS SPINWHEEL
      </p>

      <div class="w-10 h-px bg-gold"></div>

    </div>

  </header>
</template>

<style scoped>
.gold-text {
  background: linear-gradient(
    135deg,
    #fff1b8,
    #d4a64e,
    #ffd78a,
    #a66c22
  );

  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
</style>