<script setup>
defineProps({
  isReleased: {
    type: Boolean,
    default: false
  }
})

const steamUrl = 'https://store.steampowered.com/app/2483190'
const imageUrl = 'https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/2483190/3c05b21ad51cf3b20c6dc521dcffe93646c7e50d/page_bg_raw.jpg'
</script>

<template>
  <div class="celebration">
    <template v-if="isReleased">
      <h1 class="may-title">C'EST SORTI ! 🎮</h1>
      <p class="may-subtitle">CLAIR OBSCUR: EXPEDITION 33 EST DISPONIBLE</p>
      <p class="go-play">Fonce y jouer !</p>
    </template>
    <template v-else>
      <h1 class="may-title">OUI !!! 🎉</h1>
      <p class="may-subtitle">C'EST LE 15 MAI 2026 !</p>
    </template>

    <a :href="steamUrl" target="_blank" rel="noopener noreferrer" class="steam-link">
      <img :src="imageUrl" alt="Clair Obscur: Expedition 33" class="game-image" />
    </a>

    <a :href="steamUrl" target="_blank" rel="noopener noreferrer" class="steam-btn">
      Voir sur Steam
    </a>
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

.may-title {
  font-size: 4rem;
  margin: 0;
  background: linear-gradient(135deg, #00d4ff 0%, #7b2ff7 50%, #f107a3 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  animation: bounce 0.5s ease-in-out infinite;
  text-align: center;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.may-subtitle {
  font-size: 1.8rem;
  color: #7b2ff7;
  margin: 0;
  letter-spacing: 3px;
  text-align: center;
}

.go-play {
  font-size: 1.4rem;
  color: #00d4ff;
  margin: 0;
  animation: pulse 1s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.6; }
}

.steam-link {
  display: block;
  margin-top: 1rem;
}

.game-image {
  max-width: 100%;
  width: 700px;
  border-radius: 12px;
  box-shadow: 0 10px 40px rgba(123, 47, 247, 0.4);
  transition: transform 0.3s, box-shadow 0.3s;
}

.game-image:hover {
  transform: scale(1.02);
  box-shadow: 0 15px 50px rgba(123, 47, 247, 0.6);
}

.steam-btn {
  margin-top: 1rem;
  padding: 1rem 2.5rem;
  font-size: 1.2rem;
  font-weight: bold;
  background: linear-gradient(135deg, #1b2838 0%, #2a475e 100%);
  color: #66c0f4;
  border: 2px solid #66c0f4;
  border-radius: 8px;
  text-decoration: none;
  transition: all 0.3s;
}

.steam-btn:hover {
  background: #66c0f4;
  color: #1b2838;
}
</style>
