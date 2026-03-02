<script setup>
import { ref } from 'vue'
import DiscoverButton from './components/DiscoverButton.vue'
import FakeTerminal from './components/FakeTerminal.vue'
import Countdown from './components/Countdown.vue'
import FridayCelebration from './components/FridayCelebration.vue'

const state = ref('initial') // 'initial' | 'suspense' | 'result'
const isFriday = ref(false)

function checkIfFriday() {
  const today = new Date()
  return today.getDay() === 5
}

function getMillisecondsUntilFriday() {
  const now = new Date()
  const dayOfWeek = now.getDay()

  let daysUntilFriday = (5 - dayOfWeek + 7) % 7
  if (daysUntilFriday === 0 && now.getHours() >= 0) {
    daysUntilFriday = 7
  }

  const nextFriday = new Date(now)
  nextFriday.setDate(now.getDate() + daysUntilFriday)
  nextFriday.setHours(0, 0, 0, 0)

  return nextFriday.getTime() - now.getTime()
}

async function onDiscover() {
  state.value = 'suspense'

  await new Promise(resolve => setTimeout(resolve, 4000))

  isFriday.value = checkIfFriday()
  state.value = 'result'
}

function reset() {
  state.value = 'initial'
  isFriday.value = false
}
</script>

<template>
  <div class="container">
    <template v-if="state === 'initial'">
      <h1 class="title">Est-ce que nous sommes vendredi ?</h1>
      <DiscoverButton @click="onDiscover" />
    </template>

    <template v-else-if="state === 'suspense'">
      <div class="suspense">
        <p class="suspense-text">Calcul en cours...</p>
        <FakeTerminal />
      </div>
    </template>

    <template v-else-if="state === 'result'">
      <template v-if="isFriday">
        <FridayCelebration />
      </template>
      <template v-else>
        <div class="not-friday">
          <h1 class="sad-title">Non... 😢</h1>
          <p class="patience">Patience, vendredi arrive dans :</p>
          <Countdown :get-milliseconds="getMillisecondsUntilFriday" />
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

.not-friday {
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
