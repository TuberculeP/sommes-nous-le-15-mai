<script setup>
import { ref } from 'vue'
import DiscoverButton from './components/DiscoverButton.vue'
import FakeTerminal from './components/FakeTerminal.vue'
import Countdown from './components/Countdown.vue'
import MayCelebration from './components/MayCelebration.vue'

const state = ref('initial') // 'initial' | 'suspense' | 'result'
const dateStatus = ref('before') // 'before' | 'today' | 'released'

const RELEASE_DATE = new Date(2026, 4, 15, 0, 0, 0, 0)

function checkDateStatus() {
  const now = new Date()
  const releaseDay = new Date(2026, 4, 15)
  const dayAfterRelease = new Date(2026, 4, 16)

  if (now >= dayAfterRelease) {
    return 'released'
  } else if (now >= releaseDay) {
    return 'today'
  }
  return 'before'
}

function getMillisecondsUntilMay15() {
  const now = new Date()
  return Math.max(0, RELEASE_DATE.getTime() - now.getTime())
}

async function onDiscover() {
  state.value = 'suspense'

  await new Promise(resolve => setTimeout(resolve, 4000))

  dateStatus.value = checkDateStatus()
  state.value = 'result'
}

function reset() {
  state.value = 'initial'
  dateStatus.value = 'before'
}
</script>

<template>
  <div class="container">
    <template v-if="state === 'initial'">
      <h1 class="title">Est-ce que nous sommes le 15 mai ?</h1>
      <DiscoverButton @click="onDiscover" />
    </template>

    <template v-else-if="state === 'suspense'">
      <div class="suspense">
        <p class="suspense-text">Calcul en cours...</p>
        <FakeTerminal />
      </div>
    </template>

    <template v-else-if="state === 'result'">
      <template v-if="dateStatus === 'today' || dateStatus === 'released'">
        <MayCelebration :is-released="dateStatus === 'released'" />
      </template>
      <template v-else>
        <div class="not-may">
          <h1 class="sad-title">Non... 😢</h1>
          <p class="patience">Patience, le 15 mai 2026 arrive dans :</p>
          <Countdown :get-milliseconds="getMillisecondsUntilMay15" />
          <button class="retry-btn" @click="reset">Réessayer</button>
        </div>
      </template>
    </template>
  </div>
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 80vh;
  gap: 2rem;
}

.title {
  font-size: 2.5rem;
  text-align: center;
  margin: 0;
}

.suspense {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
  width: 100%;
  max-width: 650px;
}

.suspense-text {
  font-size: 1.2rem;
  color: #00ff00;
  font-family: 'Courier New', monospace;
  margin: 0;
}

.not-may {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5rem;
}

.sad-title {
  font-size: 4rem;
  margin: 0;
}

.patience {
  font-size: 1.2rem;
  color: #888;
  margin: 0;
}

.retry-btn {
  margin-top: 2rem;
  padding: 0.8rem 2rem;
  font-size: 1rem;
  background: #333;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.2s;
}

.retry-btn:hover {
  background: #555;
}
</style>
