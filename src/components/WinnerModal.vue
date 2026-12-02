<script setup>
import {
  Trophy,
  Sparkles,
  Check,
  Trash2,
} from 'lucide-vue-next'

defineProps({
  show: Boolean,
  winner: String,
})

defineEmits(['close'])
</script>

<template>
  <Transition name="popup">

    <div
      v-if="show"
      class="fixed inset-0 z-50 flex items-center
      justify-center bg-black/75 backdrop-blur-sm p-4"
    >

      <div
        role="dialog"
        aria-modal="true"
        aria-label="Winner announcement"
        class="relative w-full max-w-lg rounded-3xl
        border-2 border-gold bg-linear-to-b
        from-navy to-midnight p-6 md:p-8
        text-center shadow-[0_0_60px_#d4a64e44]
        max-h-[95dvh] overflow-y-auto"
      >

        <!-- Decorations -->
        <Sparkles
          class="absolute top-5 left-5 text-gold"
          :size="25"
        />

        <Sparkles
          class="absolute top-5 right-5 text-gold"
          :size="25"
        />

        <!-- Trophy -->
        <div
          class="w-16 h-16 md:w-20 md:h-20
          mx-auto rounded-full bg-gold/15
          border border-gold flex items-center
          justify-center mb-4"
        >

          <Trophy
            class="text-champagne"
            :size="38"
          />

        </div>

        <!-- Congratulations -->
        <p
          class="font-cinzel text-xs
          tracking-[4px] text-champagne"
        >
          CONGRATULATIONS
        </p>

        <h2
          class="font-playfair italic
          text-2xl md:text-3xl text-ivory mt-2"
        >
          We Have a Winner!
        </h2>

        <div
          class="w-20 h-px bg-gold mx-auto my-4"
        ></div>

        <!-- Winner Name -->
        <h1
          class="font-cinzel font-bold text-3xl
          md:text-5xl text-champagne break-words"
        >
          {{ winner }}
        </h1>

        <p class="text-sm text-ivory/60 mt-3">
          May His light shine upon you.
        </p>

        <!-- Divider -->
        <div class="w-full h-px bg-gold/20 my-5"></div>

        <!-- Question -->
        <p class="text-sm text-ivory/80 mb-4">
          Would you like to remove this name
          from the wheel?
        </p>

        <!-- Action Buttons -->
        <div class="grid grid-cols-2 gap-3">

          <!-- Keep Name -->
          <button
            @click="$emit('close', false)"
            class="flex items-center justify-center
            gap-2 rounded-xl py-3 px-2
            border border-gold text-champagne
            text-sm font-semibold
            hover:bg-gold/15 transition"
          >

            <Check :size="18" />

            Keep Name

          </button>

          <!-- Remove Name -->
          <button
            @click="$emit('close', true)"
            class="flex items-center justify-center
            gap-2 rounded-xl py-3 px-2
            bg-linear-to-r from-gold
            via-champagne to-gold
            text-midnight text-sm font-semibold
            hover:brightness-110 transition"
          >

            <Trash2 :size="18" />

            Remove Name

          </button>

        </div>

        <!-- Button Description -->
        <div class="grid grid-cols-2 gap-3 mt-2">

          <p class="text-[10px] text-ivory/40">
            Keep in the next draw
          </p>

          <p class="text-[10px] text-ivory/40">
            Exclude from the next draw
          </p>

        </div>

      </div>

    </div>

  </Transition>
</template>

<style scoped>
.popup-enter-active,
.popup-leave-active {
  transition: all 0.35s ease;
}

.popup-enter-from,
.popup-leave-to {
  opacity: 0;
  transform: scale(0.95);
}
</style>