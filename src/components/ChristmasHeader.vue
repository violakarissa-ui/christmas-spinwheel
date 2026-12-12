<script setup>
defineProps({
  compact: {
    type: Boolean,
    default: false
  }
})
</script>

<template>
  <header
    class="christmas-header"
    :class="{ 'header-compact': compact }"
  >
    <div class="christmas-title-frame">
      <span class="header-snowflake">❄</span>

      <div>
        <h1 class="christmas-title">
          IBADAH NATAL
        </h1>

        <h2 class="christmas-language">
          HOKKIAN-MANDARIN
        </h2>
      </div>

      <span class="header-snowflake">❄</span>
    </div>

    <h2 class="chinese-title" lang="zh-Hans">
      黑暗中的光明
    </h2>

    <p v-if="!compact" class="pinyin-title">
      Hēi’àn zhōng de guāng míng
    </p>

    <h3 class="christmas-subtitle">
      TERANG DI TENGAH KEGELAPAN
    </h3>

    <div v-if="!compact" class="bible-verse">
      ✦ &nbsp; Yohanes 1 : 5 &nbsp; ✦
    </div>
  </header>
</template>

<style>
/* ========================================
   HOKKIAN-MANDARIN CHRISTMAS THEME
   ======================================== */

:root {
  --christmas-night: #020b35;
  --christmas-blue: #092578;
  --christmas-red: #b90e19;
  --christmas-dark-red: #570409;
  --christmas-gold: #ffc52e;
  --christmas-light-gold: #ffe49a;
  --christmas-white: #fff8e9;
  --christmas-green: #14552e;

  --christmas-red-gradient:
    linear-gradient(
      180deg,
      #d81926 0%,
      #920b16 50%,
      #570409 100%
    );

  --christmas-gold-gradient:
    linear-gradient(
      135deg,
      #d99519,
      #fff4b5,
      #ffc52e,
      #c88710
    );

  --christmas-green-gradient:
    linear-gradient(
      145deg,
      #196b38,
      #092e20
    );

  --christmas-panel:
    linear-gradient(
      145deg,
      rgba(9, 37, 120, 0.94),
      rgba(2, 11, 53, 0.96)
    );
}


/* ========================================
   BACKGROUND LANGIT NATAL
   ======================================== */

.home-page,
.wall-page,
.draw-overlay {
  color: var(--christmas-white) !important;

  background:
    radial-gradient(
      2px 2px at 20px 30px,
      #ffffff 70%,
      transparent
    ),
    radial-gradient(
      1px 1px at 70px 80px,
      #ffe49a 70%,
      transparent
    ),
    radial-gradient(
      2px 2px at 130px 50px,
      #87ceff 60%,
      transparent
    ),
    radial-gradient(
      1px 1px at 170px 120px,
      #ffffff 70%,
      transparent
    ),
    radial-gradient(
      ellipse at top,
      #1548a8 0%,
      #092578 30%,
      #020b35 75%,
      #01051c 100%
    ) !important;

  background-size:
    190px 170px,
    230px 210px,
    270px 250px,
    310px 290px,
    100% 100% !important;
}

.home-page,
.wall-page,
.draw-overlay {
  isolation: isolate;
}


/* ========================================
   DEKORASI NATAL SUDUT LAYAR
   ======================================== */

.home-page::before,
.home-page::after,
.wall-page::before,
.wall-page::after,
.draw-overlay::before,
.draw-overlay::after {
  content: "";
  position: absolute;
  top: 0;

  width: min(27vw, 360px);
  height: min(15vw, 180px);

  background-image:
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 300 150'%3E%3Cpath d='M0 4 Q90 18 270 0 M0 16 Q80 45 210 15 M0 35 Q60 65 140 40' fill='none' stroke='%235f421a' stroke-width='5'/%3E%3Cg fill='%2314552e'%3E%3Cpath d='M0 0 L290 0 L145 30 Z M0 0 L220 30 L80 36 Z M0 14 L180 55 L55 55 Z M0 28 L120 78 L30 72 Z M0 40 L65 105 L0 85 Z'/%3E%3C/g%3E%3Cg fill='%2337813c'%3E%3Cpath d='M0 4 L160 12 L95 24 Z M0 23 L130 43 L46 44 Z M0 39 L70 68 L17 65 Z'/%3E%3C/g%3E%3Cg stroke='%23ffc52e' stroke-width='1'%3E%3Cpath d='M60 18 V62 M155 18 V45 M220 8 V29'/%3E%3C/g%3E%3Cg fill='%23b90e19' stroke='%23ffc52e'%3E%3Ccircle cx='60' cy='75' r='13'/%3E%3Ccircle cx='155' cy='55' r='10'/%3E%3Ccircle cx='220' cy='38' r='9'/%3E%3C/g%3E%3Cg fill='%23fff4a0'%3E%3Ccircle cx='20' cy='45' r='4'/%3E%3Ccircle cx='95' cy='25' r='4'/%3E%3Ccircle cx='140' cy='34' r='3'/%3E%3Ccircle cx='190' cy='12' r='4'/%3E%3Ccircle cx='260' cy='9' r='3'/%3E%3C/g%3E%3C/svg%3E");

  background-repeat: no-repeat;
  background-size: contain;
  background-position: top left;

  filter: drop-shadow(
    0 0 8px rgba(255, 197, 46, 0.45)
  );

  pointer-events: none;
  z-index: -1;
}

.home-page::before,
.wall-page::before,
.draw-overlay::before {
  left: 0;
}

.home-page::after,
.wall-page::after,
.draw-overlay::after {
  right: 0;
  transform: scaleX(-1);
}


/* ========================================
   HEADER UTAMA
   ======================================== */

.christmas-header {
  position: relative;

  width: 100%;
  max-width: 800px;

  display: flex;
  flex-direction: column;
  align-items: center;

  flex-shrink: 0;

  text-align: center;
  margin: 5px auto 15px;
}

.christmas-title-frame {
  position: relative;

  display: flex;
  align-items: center;
  justify-content: center;

  gap: clamp(8px, 2vw, 20px);
  padding: 10px clamp(12px, 4vw, 35px);

  max-width: 100%;

  border: 2px solid var(--christmas-gold);
  border-radius: 15px;

  background: var(--christmas-red-gradient);

  box-shadow:
    0 0 8px #ffc52e,
    0 0 20px rgba(255, 197, 46, 0.35),
    inset 0 0 15px rgba(255, 197, 46, 0.2);

  font-family: Georgia, "Times New Roman", serif;
}

.christmas-title {
  font-size: clamp(19px, 3.4vw, 38px);
  font-weight: 900;
  line-height: 1.1;

  color: var(--christmas-white);

  text-shadow:
    0 2px 3px #000000,
    0 0 8px rgba(255, 197, 46, 0.5);

  margin: 0;
}

.christmas-language {
  font-size: clamp(13px, 2.4vw, 26px);
  font-weight: 900;
  line-height: 1.2;

  color: var(--christmas-light-gold);

  margin: 3px 0 0;
}

.header-snowflake {
  font-size: clamp(14px, 2.5vw, 28px);
  color: var(--christmas-white);

  text-shadow: 0 0 10px #ffc52e;
}


/* ========================================
   JUDUL MANDARIN
   ======================================== */

.chinese-title {
  font-family:
    "STKaiti",
    "KaiTi",
    "Noto Serif CJK SC",
    "SimSun",
    "Microsoft YaHei",
    serif;

  font-size: clamp(28px, 5vw, 58px);
  font-weight: 900;

  line-height: 1.15;
  letter-spacing: 4px;

  color: #ffdf63;

  text-shadow:
    0 2px 0 #bb7209,
    0 4px 3px #301000,
    0 0 15px rgba(255, 197, 46, 0.7);

  margin: 8px 0 3px;
}

.pinyin-title {
  font-family: Georgia, serif;
  font-size: clamp(12px, 1.8vw, 18px);

  font-weight: 600;
  font-style: italic;

  color: var(--christmas-white);

  margin: 0;
}

.christmas-subtitle {
  font-family: Georgia, "Times New Roman", serif;

  font-size: clamp(11px, 2vw, 20px);
  font-weight: 900;

  color: var(--christmas-light-gold);

  letter-spacing: 0.5px;

  text-shadow: 0 2px 4px #000000;

  margin: 7px 0;
}

.bible-verse {
  padding: 4px 22px;

  background: var(--christmas-red-gradient);

  border: 1px solid var(--christmas-gold);
  border-radius: 7px;

  font-family: Georgia, serif;

  font-size: 14px;
  font-weight: bold;
  font-style: italic;

  color: var(--christmas-white);

  box-shadow: 0 0 10px rgba(255, 197, 46, 0.3);
}


/* ========================================
   COMPACT HEADER UNTUK SPIN VIEW
   ======================================== */

.header-compact {
  max-width: 560px;
  margin: 2px auto 5px;
}

.header-compact .christmas-title-frame {
  padding: 4px 22px;
  border-width: 1px;
  border-radius: 9px;
}

.header-compact .christmas-title {
  font-size: clamp(13px, 2vw, 22px);
}

.header-compact .christmas-language {
  font-size: clamp(10px, 1.5vw, 15px);
}

.header-compact .chinese-title {
  font-size: clamp(21px, 3vw, 32px);
  margin: 4px 0 2px;
}

.header-compact .christmas-subtitle {
  font-size: clamp(9px, 1.3vw, 12px);
  margin: 2px 0;
}

.header-compact .header-snowflake {
  font-size: 15px;
}


/* ========================================
   OVERRIDE WARNA DAN FONT LAMA
   ======================================== */

:is(.home-page, .wall-page, .draw-overlay)
.text-gold {
  color: var(--christmas-gold) !important;
}

:is(.home-page, .wall-page, .draw-overlay)
.text-champagne {
  color: var(--christmas-light-gold) !important;
}

:is(.home-page, .wall-page, .draw-overlay)
.text-ivory {
  color: var(--christmas-white) !important;
}

:is(.home-page, .wall-page, .draw-overlay)
.text-ivory\/40 {
  color: rgba(255, 248, 233, 0.65) !important;
}

:is(.home-page, .wall-page, .draw-overlay)
.text-ivory\/50 {
  color: rgba(255, 248, 233, 0.70) !important;
}

:is(.home-page, .wall-page, .draw-overlay)
.text-ivory\/60 {
  color: rgba(255, 248, 233, 0.80) !important;
}

:is(.home-page, .wall-page, .draw-overlay)
.text-ivory\/70 {
  color: rgba(255, 248, 233, 0.90) !important;
}

:is(.home-page, .wall-page, .draw-overlay)
.font-cinzel {
  font-family:
    Georgia,
    "Times New Roman",
    "SimSun",
    serif !important;
}


/* ========================================
   HOME VIEW - INPUT PESERTA
   ======================================== */

.home-page > section {
  background: var(--christmas-panel) !important;

  border: 1px solid var(--christmas-gold) !important;

  box-shadow:
    0 0 20px rgba(255, 197, 46, 0.20),
    0 10px 35px rgba(0, 0, 0, 0.40) !important;
}

.home-page .participant-input {
  background: rgba(1, 8, 38, 0.9) !important;

  border-color:
    rgba(255, 197, 46, 0.5) !important;

  color: var(--christmas-white) !important;

  scrollbar-color: #ffc52e #020b35 !important;
}

.home-page .participant-input:focus {
  border-color: var(--christmas-gold) !important;

  box-shadow: 0 0 12px rgba(255, 197, 46, 0.25);
}

.home-page .participant-input::placeholder {
  color: rgba(255, 248, 233, 0.4);
}


/* ========================================
   TOMBOL UTAMA
   ======================================== */

.home-page > section > button,
.wall-page .random-button,
.draw-overlay .start-draw-button {
  background: var(--christmas-red-gradient) !important;

  color: var(--christmas-white) !important;

  border: 1px solid var(--christmas-gold) !important;

  font-weight: 900;

  box-shadow:
    0 0 12px rgba(255, 197, 46, 0.3),
    inset 0 0 8px rgba(255, 197, 46, 0.12) !important;

  text-shadow: 0 2px 2px rgba(0, 0, 0, 0.5);

  transition:
    filter 0.2s,
    box-shadow 0.2s;
}

.home-page > section > button:hover:not(:disabled),
.wall-page .random-button:hover:not(:disabled),
.draw-overlay .start-draw-button:hover:not(:disabled) {
  filter: brightness(1.2);

  box-shadow:
    0 0 22px rgba(255, 197, 46, 0.6) !important;
}

:is(.home-page, .wall-page, .draw-overlay)
button:not(:disabled) {
  cursor: pointer;
}


/* ========================================
   NAME WALL
   ======================================== */

.wall-page .wall-main {
  background: var(--christmas-panel) !important;

  border: 1px solid rgba(255, 197, 46, 0.6) !important;

  box-shadow:
    0 0 15px rgba(255, 197, 46, 0.15) !important;
}

.wall-page .back-button {
  color: var(--christmas-light-gold) !important;
}

.wall-page .participant-count strong {
  color: var(--christmas-gold) !important;
  font-family: Georgia, serif !important;
}

.wall-page .participant-count span {
  color: var(--christmas-white) !important;
}

.wall-page .animation-status {
  background: var(--christmas-green-gradient) !important;

  border-color: var(--christmas-gold) !important;

  color: var(--christmas-light-gold) !important;
}

.wall-page .welcome-panel {
  color: var(--christmas-light-gold) !important;
}

.wall-page .welcome-panel svg {
  color: var(--christmas-gold) !important;

  filter:
    drop-shadow(0 0 10px rgba(255, 197, 46, 0.5));
}

.wall-page .name-card {
  background: var(--christmas-panel) !important;

  border-color: rgba(255, 197, 46, 0.4) !important;
}

.wall-page .name-label {
  color: var(--christmas-white) !important;
}

.wall-page .name-number {
  color: var(--christmas-light-gold) !important;
}


/* ========================================
   DRAW CONTROLS
   ======================================== */

.wall-page .draw-controls label {
  color: var(--christmas-light-gold) !important;
}

.wall-page .draw-controls input {
  background: var(--christmas-night) !important;

  border-color: var(--christmas-gold) !important;

  color: var(--christmas-light-gold) !important;
}


/* ========================================
   SIDEBAR
   ======================================== */

.wall-page .sidebar-card,
.wall-page .history-card {
  background: var(--christmas-panel) !important;

  border: 1px solid rgba(255, 197, 46, 0.6) !important;

  box-shadow:
    0 0 12px rgba(255, 197, 46, 0.15);
}

.wall-page .history-count {
  background: var(--christmas-red-gradient) !important;

  color: var(--christmas-white) !important;

  border: 1px solid var(--christmas-gold);
}

.wall-page .history-item {
  background: rgba(2, 11, 53, 0.8) !important;

  border-color: rgba(255, 197, 46, 0.25) !important;
}

.wall-page .history-number {
  background: var(--christmas-red-gradient) !important;

  color: var(--christmas-white) !important;

  border: 1px solid var(--christmas-gold);
}

.wall-page .history-name {
  color: var(--christmas-white) !important;
}

.wall-page .empty-history {
  color: rgba(255, 248, 233, 0.6) !important;
}

.wall-page .reset-button {
  color: var(--christmas-light-gold) !important;

  background: rgba(87, 4, 9, 0.6) !important;

  border-color: var(--christmas-gold) !important;
}


/* ========================================
   FULLSCREEN DRAW
   ======================================== */

.draw-overlay .draw-topbar {
  border-bottom: 1px solid
    rgba(255, 197, 46, 0.55) !important;
}

.draw-overlay .close-draw-button {
  background: var(--christmas-red-gradient) !important;

  border-color: var(--christmas-gold) !important;

  color: var(--christmas-white) !important;
}

.draw-overlay .draw-title {
  color: var(--christmas-light-gold) !important;

  font-family: Georgia, serif !important;

  text-shadow: 0 0 10px rgba(255, 197, 46, 0.5);
}


/* ========================================
   KARTU NAMA PESERTA
   ======================================== */

.draw-overlay .draw-name {
  background:
    linear-gradient(
      145deg,
      #123b87,
      #061544
    ) !important;

  border-color: rgba(255, 197, 46, 0.4) !important;

  color: var(--christmas-white) !important;
}


/* NAMA YANG SUDAH TERPILIH */

.draw-overlay .draw-selected {
  background: var(--christmas-green-gradient) !important;

  border-color: var(--christmas-gold) !important;

  color: var(--christmas-white) !important;

  box-shadow:
    inset 0 0 8px rgba(255, 197, 46, 0.2);
}


/* ANIMASI PENGACAKAN NAMA */

.draw-overlay .draw-active {
  background: var(--christmas-gold-gradient) !important;

  color: #3b1200 !important;

  border: 2px solid #fff7c6 !important;

  font-weight: 900;

  box-shadow:
    0 0 12px #ffc52e,
    0 0 25px #ffc52e,
    0 0 35px rgba(255, 197, 46, 0.5) !important;
}


/* ========================================
   STATUS PENGUNDIAN
   ======================================== */

.draw-overlay .draw-progress,
.draw-overlay .drawing-label {
  color: var(--christmas-light-gold) !important;
}

.draw-overlay .drawing-label {
  font-family: Georgia, serif !important;
}

.draw-overlay .draw-grid-scroll {
  scrollbar-color: #ffc52e #020b35 !important;
}


/* ========================================
   HASIL PEMENANG
   ======================================== */

.draw-overlay .results-content h1 {
  font-family: Georgia, serif !important;

  font-weight: 900;

  color: var(--christmas-gold) !important;

  text-shadow:
    0 2px 0 #875000,
    0 0 15px rgba(255, 197, 46, 0.7),
    0 0 35px rgba(255, 197, 46, 0.3);
}

.draw-overlay .winner-result-card {
  background: var(--christmas-red-gradient) !important;

  border: 2px solid var(--christmas-gold) !important;

  color: var(--christmas-light-gold) !important;

  box-shadow:
    0 0 10px rgba(255, 197, 46, 0.6),
    0 0 25px rgba(255, 197, 46, 0.3),
    inset 0 0 15px rgba(255, 197, 46, 0.15) !important;

  animation: christmas-winner-glow 2s infinite alternate;
}

.draw-overlay .winner-result-card strong {
  color: var(--christmas-white) !important;

  font-family: Georgia, serif !important;

  font-weight: 900;

  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.6);
}

.draw-overlay .winner-result-card svg {
  color: var(--christmas-gold) !important;

  filter: drop-shadow(0 0 8px #ffc52e);
}

.draw-overlay .winner-result-card span {
  color: var(--christmas-light-gold) !important;
}


/* ========================================
   TOMBOL KEEP DAN REMOVE WINNERS
   ======================================== */

.draw-overlay .keep-button {
  background: var(--christmas-green-gradient) !important;

  color: var(--christmas-white) !important;

  border: 1px solid var(--christmas-gold) !important;
}

.draw-overlay .remove-button {
  background: var(--christmas-red-gradient) !important;

  color: var(--christmas-white) !important;

  border: 1px solid var(--christmas-gold) !important;
}

.draw-overlay .keep-button:hover,
.draw-overlay .remove-button:hover {
  filter: brightness(1.2);

  box-shadow: 0 0 15px rgba(255, 197, 46, 0.4);
}


/* ========================================
   ANIMASI GLOW PEMENANG
   ======================================== */

@keyframes christmas-winner-glow {
  from {
    box-shadow:
      0 0 10px rgba(255, 197, 46, 0.3),
      inset 0 0 10px rgba(255, 197, 46, 0.1);
  }

  to {
    box-shadow:
      0 0 25px rgba(255, 197, 46, 0.7),
      inset 0 0 15px rgba(255, 197, 46, 0.2);
  }
}


/* ========================================
   SCROLLBAR
   ======================================== */

:is(.home-page, .wall-page, .draw-overlay)
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}

:is(.home-page, .wall-page, .draw-overlay)
::-webkit-scrollbar-track {
  background: #020b35;
}

:is(.home-page, .wall-page, .draw-overlay)
::-webkit-scrollbar-thumb {
  background: #ffc52e;
  border-radius: 10px;
}


/* ========================================
   FOCUS
   ======================================== */

:is(.home-page, .wall-page, .draw-overlay)
button:focus-visible,
:is(.home-page, .wall-page, .draw-overlay)
input:focus-visible,
:is(.home-page, .wall-page, .draw-overlay)
textarea:focus-visible {
  outline: 2px solid #ffe49a;
  outline-offset: 3px;
}


/* ========================================
   RESPONSIVE MOBILE
   ======================================== */

@media (max-width: 650px) {
  .christmas-header {
    margin-bottom: 8px;
  }

  .christmas-title-frame {
    padding: 6px 12px;
    gap: 8px;
  }

  .chinese-title {
    letter-spacing: 2px;
  }

  .header-compact {
    max-width: 72%;
  }

  .header-compact .christmas-title-frame {
    padding: 4px 8px;
  }

  .header-compact .header-snowflake {
    display: none;
  }

  .home-page::before,
  .home-page::after,
  .wall-page::before,
  .wall-page::after,
  .draw-overlay::before,
  .draw-overlay::after {
    width: 28vw;
    height: 16vw;
  }
}

@media (max-height: 540px) {
  .christmas-header {
    margin-bottom: 4px;
  }

  .header-compact .chinese-title {
    font-size: 20px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .draw-overlay .winner-result-card {
    animation: none;
  }
}
</style>