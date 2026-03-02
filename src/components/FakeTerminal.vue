<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const lines = ref([])
const terminalRef = ref(null)
let intervalId = null

const calculations = [
  () => `Analyzing temporal flux... ${Math.random().toFixed(8)}`,
  () => `Checking calendar.sys... [OK]`,
  () => `Loading friday_detector_v${Math.floor(Math.random() * 99)}.dll`,
  () => `Parsing weekday matrix: [${Array(7).fill(0).map(() => Math.random().toFixed(2)).join(', ')}]`,
  () => `Quantum date verification: ${Math.random() > 0.5 ? 'STABLE' : 'FLUCTUATING'}`,
  () => `Synchronizing with atomic clock... ${Date.now()}ms`,
  () => `Running deep_friday_analysis()... iteration ${Math.floor(Math.random() * 9999)}`,
  () => `Calculating probability: ${(Math.random() * 100).toFixed(6)}%`,
  () => `Scanning parallel universes for friday status...`,
  () => `Hash: ${Math.random().toString(36).substring(2, 15)}${Math.random().toString(36).substring(2, 15)}`,
  () => `Verifying result against blockchain...`,
  () => `Temporal coordinates: [${Math.random().toFixed(4)}, ${Math.random().toFixed(4)}, ${Math.random().toFixed(4)}]`,
  () => `Cross-referencing with NASA calendar API...`,
  () => `Decrypting day_of_week cipher: ██████████ 100%`,
  () => `Memory allocated: ${Math.floor(Math.random() * 9999)}MB`,
  () => `Processing batch #${Math.floor(Math.random() * 999999)}`,
  () => `Consulting ancient friday prophecies...`,
  () => `Neural network confidence: ${(Math.random() * 100).toFixed(4)}%`,
  () => `Validating spacetime continuum...`,
  () => `Friday detection algorithm v4.2.0 initialized`,
  () => `Pinging friday-verification-server.com... ${Math.floor(Math.random() * 50)}ms`,
  () => `Compiling results from ${Math.floor(Math.random() * 50)} satellites...`,
  () => `Entropy level: ${Math.random().toFixed(12)}`,
  () => `Running Monte Carlo simulation #${Math.floor(Math.random() * 10000)}`,
  () => `Fetching data from CERN temporal database...`,
]

function addLine() {
  const calc = calculations[Math.floor(Math.random() * calculations.length)]
  lines.value.push({
    id: Date.now() + Math.random(),
    text: `> ${calc()}`
  })

  if (lines.value.length > 15) {
    lines.value.shift()
  }

  if (terminalRef.value) {
    terminalRef.value.scrollTop = terminalRef.value.scrollHeight
  }
}

onMounted(() => {
  addLine()
  intervalId = setInterval(addLine, 80)
})

onUnmounted(() => {
  if (intervalId) clearInterval(intervalId)
})
</script>

<template>
  <div class="terminal-container">
    <div class="terminal-header">
      <span class="terminal-dot red"></span>
      <span class="terminal-dot yellow"></span>
      <span class="terminal-dot green"></span>
      <span class="terminal-title">friday_detector.exe</span>
    </div>
    <div ref="terminalRef" class="terminal-body">
      <TransitionGroup name="line">
        <div v-for="line in lines" :key="line.id" class="terminal-line">
          {{ line.text }}
        </div>
      </TransitionGroup>
      <span class="cursor">_</span>
    </div>
  </div>
</template>

<style scoped>
.terminal-container {
  width: 100%;
  max-width: 600px;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 10px 40px rgba(0, 255, 0, 0.2);
  font-family: 'Courier New', monospace;
}

.terminal-header {
  background: #2d2d2d;
  padding: 8px 12px;
  display: flex;
  align-items: center;
  gap: 6px;
}

.terminal-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
}

.terminal-dot.red { background: #ff5f56; }
.terminal-dot.yellow { background: #ffbd2e; }
.terminal-dot.green { background: #27ca40; }

.terminal-title {
  margin-left: 8px;
  color: #888;
  font-size: 0.8rem;
}

.terminal-body {
  background: #1a1a1a;
  padding: 16px;
  height: 300px;
  overflow-y: auto;
  scrollbar-width: none;
}

.terminal-body::-webkit-scrollbar {
  display: none;
}

.terminal-line {
  color: #00ff00;
  font-size: 0.85rem;
  line-height: 1.4;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.cursor {
  color: #00ff00;
  animation: blink 0.5s infinite;
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

.line-enter-active {
  transition: all 0.1s ease-out;
}

.line-enter-from {
  opacity: 0;
  transform: translateX(-10px);
}
</style>
