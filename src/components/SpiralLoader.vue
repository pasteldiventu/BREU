<template>
  <div v-if="isVisible" class="spiral-loader" :class="{ 'fade-out': !isLoading }">
    <div class="spiral-container">
      <div class="spiral spiral-1"></div>
      <div class="spiral spiral-2"></div>
      <div class="spiral spiral-3"></div>
      <div class="spiral spiral-4"></div>
    </div>
    <div class="loader-text">BREU</div>
  </div>
</template>

<script>
export default {
  name: 'SpiralLoader',
  data() {
    return {
      isLoading: true,
      isVisible: true
    }
  },
  mounted() {
    setTimeout(() => {
      this.isLoading = false
      setTimeout(() => {
        this.isVisible = false
        this.$emit('loaded')
      }, 500)
    }, 2000)
  }
}
</script>

<style scoped>
.spiral-loader {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: var(--color-black);
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  z-index: 10000;
  transition: opacity 0.5s ease;
  pointer-events: auto;
}

.spiral-loader.fade-out {
  pointer-events: none;
}

.spiral-loader.fade-out {
  opacity: 0;
}

.spiral-container {
  position: relative;
  width: 300px;
  height: 300px;
}

.spiral {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  border: 3px solid var(--color-white);
  border-radius: 50%;
  animation: spiral-expand 2s ease-in-out infinite;
}

.spiral-1 {
  width: 50px;
  height: 50px;
  animation-delay: 0s;
  border-color: var(--color-white);
}

.spiral-2 {
  width: 100px;
  height: 100px;
  animation-delay: 0.2s;
  border-color: var(--color-gray-lighter);
}

.spiral-3 {
  width: 150px;
  height: 150px;
  animation-delay: 0.4s;
  border-color: var(--color-gray-light);
}

.spiral-4 {
  width: 200px;
  height: 200px;
  animation-delay: 0.6s;
  border-color: var(--color-gray-medium);
}

@keyframes spiral-expand {
  0% {
    transform: translate(-50%, -50%) scale(0.5) rotate(0deg);
    opacity: 1;
  }
  50% {
    transform: translate(-50%, -50%) scale(1.2) rotate(180deg);
    opacity: 0.7;
  }
  100% {
    transform: translate(-50%, -50%) scale(0.5) rotate(360deg);
    opacity: 1;
  }
}

.loader-text {
  margin-top: 3rem;
  font-size: 3rem;
  font-weight: 900;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--color-white);
  animation: text-pulse 1.5s ease-in-out infinite;
}

@keyframes text-pulse {
  0%, 100% {
    opacity: 1;
    transform: scale(1);
  }
  50% {
    opacity: 0.6;
    transform: scale(1.05);
  }
}

@media (max-width: 768px) {
  .spiral-container {
    width: 200px;
    height: 200px;
  }
  
  .spiral-4 {
    width: 150px;
    height: 150px;
  }
  
  .spiral-3 {
    width: 100px;
    height: 100px;
  }
  
  .spiral-2 {
    width: 75px;
    height: 75px;
  }
  
  .spiral-1 {
    width: 40px;
    height: 40px;
  }
  
  .loader-text {
    font-size: 2rem;
  }
}
</style>

