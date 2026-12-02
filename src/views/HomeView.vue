<script setup>
import { ref, computed } from 'vue'

import { useRouter } from 'vue-router'

import {
  Users,
  ArrowRight,
  Trash2,
} from 'lucide-vue-next'

import ChristmasHeader from '../components/ChristmasHeader.vue'

const router = useRouter()

// ==================================
// Participant Names
// ==================================

const names = ref(
  JSON.parse(
    localStorage.getItem('participants') || '[]'
  ).join('\n')
)

// ==================================
// Participant List
// ==================================

const participants = computed(() => {
  return names.value
    .split('\n')
    .map(name => name.trim())
    .filter(name => name !== '')
})

// ==================================
// Start Wheel
// ==================================

function startWheel() {
  if (participants.value.length < 2) {
    alert(
      'Please enter at least 2 participants.'
    )

    return
  }

  // Save participants
  localStorage.setItem(
    'participants',
    JSON.stringify(participants.value)
  )

  // Clear previous winner history
  localStorage.setItem(
    'winners',
    '[]'
  )

  // Clear previous removed participants
  localStorage.setItem(
    'removedParticipants',
    '[]'
  )

  // Navigate to Spin Page
  router.push('/spin')
}

// ==================================
// Clear Names
// ==================================

function clearNames() {
  names.value = ''
}
</script>

<template>
  <main class="home-page">

    <!-- HEADER -->
    <ChristmasHeader />

    <!-- PARTICIPANT CARD -->
    <section
      class="w-full max-w-xl mx-auto rounded-2xl
      border border-gold/40 bg-navy/60
      backdrop-blur-xl p-4 md:p-5
      shadow-2xl"
    >

      <!-- CARD TITLE -->
      <div class="flex items-center gap-2 mb-1">

        <Users
          class="text-champagne"
          :size="21"
        />

        <h2
          class="font-cinzel text-lg
          font-semibold text-champagne"
        >
          Participant List
        </h2>

      </div>

      <p class="text-xs text-ivory/60 mb-3">
        Enter participant names, one name per line.
      </p>

      <!-- INPUT NAMES -->
      <textarea
        v-model="names"
        placeholder="Enter participant names here..."
        class="participant-input w-full
        resize-none rounded-xl bg-midnight/80
        border border-gold/30 p-3
        text-ivory text-sm outline-none
        focus:border-champagne
        placeholder:text-ivory/30 transition"
      ></textarea>

      <!-- PARTICIPANT COUNT -->
      <div
        class="flex justify-between items-center
        mt-2 mb-3"
      >

        <span class="text-xs text-champagne">
          {{ participants.length }} Participants
        </span>

        <!-- CLEAR ALL -->
        <button
          @click="clearNames"
          class="flex items-center gap-1.5
          text-xs text-ivory/50
          hover:text-red-400 transition
          cursor-pointer"
        >

          <Trash2 :size="14" />

          Clear All

        </button>

      </div>

      <!-- START SPIN BUTTON -->
      <button
        @click="startWheel"
        :disabled="participants.length < 2"
        class="w-full flex items-center justify-center
        gap-2 rounded-xl py-3 text-sm
        font-semibold text-midnight
        bg-linear-to-r from-gold
        via-champagne to-gold
        hover:brightness-110 transition
        disabled:opacity-40
        disabled:cursor-not-allowed
        cursor-pointer"
      >

        START SPIN WHEEL

        <ArrowRight :size="18" />

      </button>

    </section>

    <!-- FOOTER -->
    <footer class="text-center mt-3 shrink-0">

      <p
        class="font-cinzel text-[10px]
        tracking-widest text-gold"
      >
        12 DECEMBER 2026
      </p>

      <p class="text-[10px] text-ivory/40 mt-1">
        Unified Christmas Celebration
      </p>

    </footer>

  </main>
</template>

<style scoped>
.home-page {
  position: relative;

  z-index: 10;

  width: 100%;
  min-height: 100dvh;

  display: flex;
  flex-direction: column;

  align-items: center;
  justify-content: center;

  padding: 8px 16px;
}

.participant-input {
  height: clamp(
    90px,
    22dvh,
    190px
  );

  scrollbar-width: thin;

  scrollbar-color:
    #D4A64E
    #071724;
}
</style>