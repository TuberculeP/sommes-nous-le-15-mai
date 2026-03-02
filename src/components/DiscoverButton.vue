<script setup>
defineEmits(['click'])
</script>

<template>
  <button class="discover-btn" @click="$emit('click')">
    Découvrir
  </button>
</template>

<style scoped>
.discover-btn {
  padding: 1.2rem 3rem;
  font-size: 1.5rem;
  font-weight: bold;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 50px;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}

.discover-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 6px 20px rgba(102, 126, 234, 0.6);
}

.discover-btn:active {
  transform: translateY(0);
}
</style>
