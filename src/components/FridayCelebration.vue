<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const videoRef = ref(null)
const musicAudio = ref(null)

onMounted(() => {
  musicAudio.value = new Audio('/assets/friday-music.mp3')
  musicAudio.value.loop = true

  if (videoRef.value) {
    videoRef.value.play().catch(() => {})
  }
})

function onVideoEnded() {
  musicAudio.value?.play().catch(() => {})
}

onUnmounted(() => {
  if (musicAudio.value) {
    musicAudio.value.pause()
    musicAudio.value = null
  }
})
</script>

<template>
  <div class="celebration">
    <h1 class="friday-title">OUI !!! 🎉</h1>
    <p class="friday-subtitle">C'EST VENDREDI !</p>

    <video
      ref="videoRef"
      class="friday-video"
      src="/assets/friday-video.mp4"
      @ended="onVideoEnded"
      controls
    />
  </div>
</template>

<style scoped>
.celebration {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; transform: scale(0.8); }
  to { opacity: 1; transform: scale(1); }
}

.friday-title {
  font-size: 5rem;
  margin: 0;
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: bounce 0.5s ease-in-out infinite;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.friday-subtitle {
  font-size: 2rem;
  color: #f5576c;
  margin: 0;
  letter-spacing: 5px;
}

.friday-video {
  max-width: 100%;
  width: 600px;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
  margin-top: 1rem;
}
</style>
