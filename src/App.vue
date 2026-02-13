<template>
  <div class="valentine-page">
    <!-- Floating hearts background -->
    <div class="hearts-bg" aria-hidden="true">
      <span v-for="i in 12" :key="i" class="heart-float" :style="heartStyle(i)">♥</span>
    </div>

    <!-- Мультяшные коты на фоне -->
    <div class="cats-bg" aria-hidden="true">
      <span v-for="(cat, i) in cats" :key="'bg-' + i" class="cat-float" :class="'cat-float--' + (i + 1)">
        <component :is="cat" class="cat-svg" />
      </span>
    </div>

    <div class="card-wrapper">
      <Transition name="card-open" mode="out-in">
        <button
          v-if="!opened"
          key="btn"
          class="open-btn"
          @click="openCard"
          type="button"
        >
          <span class="open-btn-text">Гы, открытка</span>
          <span class="open-btn-heart">♥</span>
        </button>
        <div
          v-else
          key="card"
          class="card"
          :class="{ 'is-revealed': innerOpened }"
          role="button"
          tabindex="0"
          @click="flipCard"
          @keydown.enter.space.prevent="flipCard"
        >
          <div class="card-inner" :class="{ revealed: innerOpened }">
            <div class="card-front">
              <span class="card-cat card-cat--tl" aria-hidden="true"><CatSide /></span>
              <span class="card-cat card-cat--br" aria-hidden="true"><CatSide class="cat-flipped" /></span>
              <div class="card-header-gif-wrap">
                <img :src="gifUrl" alt="" class="card-header-gif" />
              </div>
              <p class="date">14 февраля</p>
              <h1 class="title">С Днём святого Валентина</h1>
              <p class="hint">Нажми, чтобы прочитать</p>
            </div>
            <div class="card-back">
              <img
                :src="photoUrl"
                alt=""
                class="card-photo"
              />
              <p class="message-handwritten">{{ message }}</p>
              <p class="signature">С любовью ♥</p>
            </div>
          </div>
        </div>
      </Transition>
    </div>
  </div>
</template>

<script setup>
import { ref, h } from 'vue'
import photoUrl from '../Cmwujm7qFPPqLayQD_e45YzcqlRQg8B-Wi4Pd8TIOh4OMUz24Ykc9OpWEg4bvFsOqykx5q5Z-5xlaZsdCoWSp9rQ.jpg'
import gifUrl from '../80f6c81428c8f3edf1aaf55fdfdbafb4.gif'

// Мультяшные коты — кошачьи морды (щелевидные зрачки, треугольный нос)
const CatFace = () => h('svg', { viewBox: '0 0 80 80', xmlns: 'http://www.w3.org/2000/svg', class: 'cat-inline' }, [
  h('ellipse', { cx: '40', cy: '48', rx: '28', ry: '26', fill: '#f4a6c1' }),
  h('circle', { cx: '40', cy: '42', r: '22', fill: '#ffc8db' }),
  h('path', { d: 'M 22 28 L 28 8 L 34 28 Z', fill: '#f4a6c1' }),
  h('path', { d: 'M 46 28 L 52 8 L 58 28 Z', fill: '#f4a6c1' }),
  h('ellipse', { cx: '32', cy: '40', rx: '2', ry: '5', fill: '#5c3d4e' }),
  h('ellipse', { cx: '48', cy: '40', rx: '2', ry: '5', fill: '#5c3d4e' }),
  h('path', { d: 'M 38 46 L 40 50 L 42 46 Z', fill: '#e88ba3' }),
  h('path', { d: 'M 40 50 L 40 52', stroke: '#5c3d4e', 'stroke-width': '1', fill: 'none', 'stroke-linecap': 'round' }),
  h('path', { d: 'M 24 38 L 20 37 M 56 38 L 60 37 M 26 42 L 22 42 M 54 42 L 58 42', stroke: '#8b4a5c', 'stroke-width': '1', fill: 'none' }),
])

const CatSide = (_, { attrs = {} }) => h('svg', { viewBox: '0 0 60 70', xmlns: 'http://www.w3.org/2000/svg', class: ['cat-inline', attrs.class] }, [
  h('ellipse', { cx: '30', cy: '42', rx: '22', ry: '24', fill: '#f4a6c1' }),
  h('circle', { cx: '30', cy: '38', r: '16', fill: '#ffc8db' }),
  h('path', { d: 'M 14 24 L 20 6 L 26 24 Z', fill: '#f4a6c1' }),
  h('path', { d: 'M 34 22 L 40 4 L 46 22 Z', fill: '#f4a6c1' }),
  h('ellipse', { cx: '24', cy: '36', rx: '1.5', ry: '4', fill: '#5c3d4e' }),
  h('ellipse', { cx: '36', cy: '36', rx: '1.5', ry: '4', fill: '#5c3d4e' }),
  h('path', { d: 'M 28 44 L 30 48 L 32 44 Z', fill: '#e88ba3' }),
  h('path', { d: 'M 30 48 L 30 50', stroke: '#5c3d4e', 'stroke-width': '1', fill: 'none', 'stroke-linecap': 'round' }),
  h('path', { d: 'M 18 38 L 14 37 M 42 38 L 46 37', stroke: '#8b4a5c', 'stroke-width': '1', fill: 'none' }),
])

const cats = [CatFace, CatFace, CatSide]

const opened = ref(false)
const innerOpened = ref(false)

const message = ref(
  'Ты моя любимая задница, и всегда ею останешься. Я очень рад, что ты появилась в моей жизни, никто еще не давал настолько много красок и долбанутости. Надеюсь мы одинаково состаримся до ворчащих разваливающихся дедов.'
)

function openCard() {
  opened.value = true
}

function flipCard() {
  if (opened.value) innerOpened.value = true
}

function heartStyle(i) {
  const delay = (i - 1) * 0.7
  const left = 5 + (i * 7) % 90
  const duration = 4 + (i % 3)
  return {
    '--delay': `${delay}s`,
    '--left': `${left}%`,
    '--duration': `${duration}s`,
  }
}

</script>

<style scoped>
.valentine-page {
  min-height: 100vh;
  background: linear-gradient(160deg, #ffe4ec 0%, #ffd6e0 25%, #ffecf0 50%, #ffe0e9 75%, #ffdde6 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.5rem;
  position: relative;
}

.hearts-bg {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}

/* Коты на фоне */
.cats-bg {
  position: fixed;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
  z-index: 0;
}

.cat-float {
  position: absolute;
  width: 64px;
  height: 64px;
  opacity: 0.5;
  animation: cat-bob 5s ease-in-out infinite;
}

.cat-float--1 { left: 8%; bottom: 18%; animation-delay: 0s; }
.cat-float--2 { right: 10%; bottom: 28%; animation-delay: 1.5s; width: 56px; height: 56px; opacity: 0.45; }
.cat-float--3 { left: 12%; top: 22%; animation-delay: 0.8s; width: 48px; height: 48px; opacity: 0.4; }

.cat-svg {
  width: 100%;
  height: 100%;
  filter: drop-shadow(0 2px 8px rgba(184, 107, 130, 0.25));
}

.cat-inline {
  width: 100%;
  height: 100%;
  display: block;
}

@keyframes cat-bob {
  0%, 100% { transform: translateY(0) rotate(-2deg); }
  50% { transform: translateY(-12px) rotate(2deg); }
}

/* Коты на открытке (лицевая сторона) */
.card-front {
  position: relative;
}

.card-cat {
  position: absolute;
  width: 44px;
  height: 44px;
  opacity: 0.85;
  z-index: 1;
}

.card-cat--tl {
  top: 12px;
  left: 12px;
}

.card-cat--br {
  bottom: 12px;
  right: 12px;
}

.cat-flipped {
  transform: scaleX(-1);
}

.card-cat .cat-inline {
  filter: drop-shadow(0 1px 4px rgba(139, 74, 92, 0.2));
}

.heart-float {
  position: absolute;
  bottom: -1em;
  left: var(--left, 10%);
  font-size: clamp(1rem, 2.5vw, 1.5rem);
  color: rgba(244, 143, 177, 0.45);
  animation: float-up var(--duration, 5s) ease-in-out var(--delay, 0s) infinite;
}

@keyframes float-up {
  0%, 100% {
    transform: translateY(0) scale(0.8);
    opacity: 0.3;
  }
  50% {
    transform: translateY(-15vh) scale(1);
    opacity: 0.6;
  }
}

.card-wrapper {
  position: relative;
  z-index: 1;
  min-height: 320px;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Плавное исчезновение кнопки и появление открытки */
.card-open-leave-active {
  transition: opacity 0.4s ease, transform 0.4s ease;
}
.card-open-leave-from {
  opacity: 1;
  transform: translate(-50%, -50%) scale(1);
}
.card-open-leave-to {
  opacity: 0;
  transform: translate(-50%, -50%) scale(0.95);
}

.card-open-enter-active {
  transition: opacity 0.6s cubic-bezier(0.34, 1.56, 0.64, 1),
    transform 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.card-open-enter-from {
  opacity: 0;
  transform: scale(0.82);
}
.card-open-enter-to {
  opacity: 1;
  transform: scale(1);
}

.open-btn {
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  padding: 1rem 2rem;
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.25rem;
  font-weight: 600;
  color: #fff;
  background: linear-gradient(135deg, #f8b4c4 0%, #f093b0 50%, #eb7a9e 100%);
  border: 2px solid rgba(255, 255, 255, 0.6);
  border-radius: 2rem;
  cursor: pointer;
  transition: opacity 0.5s ease, transform 0.3s ease;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  box-shadow: 0 8px 32px rgba(240, 140, 170, 0.45);
}

.open-btn:hover {
  transform: translate(-50%, -50%) scale(1.05);
}

.open-btn-heart {
  font-size: 1.4rem;
  animation: pulse 1.2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { transform: scale(1); }
  50% { transform: scale(1.2); }
}

.card {
  width: min(420px, 92vw);
  height: calc(min(420px, 92vw) * 4 / 3);
  perspective: 1200px;
  cursor: pointer;
  position: relative;
  z-index: 2;
  outline: none;
  transition: height 0.8s cubic-bezier(0.4, 0, 0.2, 1);
}

.card.is-revealed {
  height: min(840px, 92vh);
}

.card-inner {
  position: relative;
  width: 100%;
  height: 100%;
  transition: transform 0.8s cubic-bezier(0.4, 0, 0.2, 1);
  transform-style: preserve-3d;
}

.card-inner.revealed {
  transform: rotateY(180deg);
}

.card-front,
.card-back {
  position: absolute;
  inset: 0;
  backface-visibility: hidden;
  border-radius: 16px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  box-shadow: 0 16px 48px rgba(244, 143, 177, 0.25);
}

.card-front {
  background: linear-gradient(145deg, #ffd6e4 0%, #ffc8db 40%, #ffb8d0 100%);
  border: 2px solid rgba(255, 255, 255, 0.7);
  box-shadow: 0 20px 60px rgba(244, 143, 177, 0.2);
}

.card-header-gif-wrap {
  width: 100%;
  margin-bottom: 0.5rem;
  border-radius: 20px;
  overflow: hidden;
  box-shadow:
    0 0 0 1px rgba(255, 255, 255, 0.5),
    0 0 24px 8px rgba(255, 240, 248, 0.9),
    0 0 48px 24px rgba(255, 220, 235, 0.6),
    0 0 72px 40px rgba(255, 200, 220, 0.35),
    0 0 96px 56px rgba(248, 184, 208, 0.15);
}

.card-header-gif {
  display: block;
  width: 100%;
  height: auto;
  object-fit: contain;
  vertical-align: top;
  border-radius: 20px;
  background: #fff;
}

.card-back {
  background: linear-gradient(145deg, #ffdce8 0%, #ffd0df 40%, #ffc4d6 100%);
  border: 2px solid rgba(255, 255, 255, 0.7);
  transform: rotateY(180deg);
  box-shadow: 0 20px 60px rgba(244, 143, 177, 0.2);
  justify-content: flex-start;
  padding-top: 1rem;
  padding-bottom: 1.5rem;
  gap: 0.5rem;
}

.card-photo {
  width: 200px;
  height: 200px;
  object-fit: cover;
  border-radius: 50%;
  border: 3px solid rgba(255, 255, 255, 0.9);
  box-shadow: 0 4px 20px rgba(184, 107, 130, 0.35);
  flex-shrink: 0;
}

.date {
  font-size: 0.95rem;
  letter-spacing: 0.2em;
  color: #c75d7a;
  text-transform: uppercase;
  margin-bottom: 0.5rem;
}

.title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(1.6rem, 5vw, 2rem);
  font-weight: 600;
  color: #a64d6a;
  text-align: center;
  line-height: 1.3;
  margin-bottom: 1.5rem;
}

.hint {
  font-size: 0.9rem;
  color: #b86b82;
  font-style: italic;
}

.message-handwritten {
  font-family: 'Marck Script', cursive;
  font-size: clamp(1.35rem, 4vw, 1.75rem);
  color: #8b4a5c;
  text-align: center;
  line-height: 1.65;
  max-width: 90%;
  margin: 0;
}

.signature {
  margin-top: auto;
  font-family: 'Marck Script', cursive;
  font-size: 1.5rem;
  color: #b86b82;
}
</style>
