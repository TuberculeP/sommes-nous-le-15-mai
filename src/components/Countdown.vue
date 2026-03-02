<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  getMilliseconds: {
    type: Function,
    required: true
  }
})

const milliseconds = ref(0)
let animationFrameId = null

function updateCountdown() {
  milliseconds.value = props.getMilliseconds()
  animationFrameId = requestAnimationFrame(updateCountdown)
}

onMounted(() => {
  updateCountdown()
})

onUnmounted(() => {
  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId)
  }
})
</script>

<template>
  <div class="countdown">
    <span class="ms-value">{{ milliseconds.toLocaleString('fr-FR') }}</span>
    <span class="ms-label">millisecondes</span>
  </div>
</template>

<style scoped>
.countdown {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  padding: 1.5rem 2rem;
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
  border-radius: 12px;
  border: 2px solid #e94560;
  box-shadow: 0 0 20px rgba(233, 69, 96, 0.3);
}

.ms-value {
  font-family: 'Courier New', monospace;
  font-size: 2.5rem;
  font-weight: bold;
  color: #e94560;
  letter-spacing: 2px;
  text-shadow: 0 0 10px rgba(233, 69, 96, 0.5);
  animation: flicker 0.1s ease-in-out infinite;
}

@keyframes flicker {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.8; }
}

.ms-label {
  font-size: 0.9rem;
  color: #888;
  text-transform: uppercase;
  letter-spacing: 3px;
}
</style>
