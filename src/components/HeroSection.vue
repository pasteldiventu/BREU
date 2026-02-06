<template>
  <section id="hero" class="hero-section">
    <div class="hero-content">
      <h1 class="hero-title">
        <span class="title-line">BREU</span>
        <span class="title-slogan">DA RUA PRO TOPO</span>
      </h1>
      <div class="hero-subtitle">
        <p>Gravadora independente</p>
        <p>Música que vem das ruas</p>
      </div>
      <button class="scroll-down-btn" @click="scrollToSection('about')">
        ↓
      </button>
    </div>
  </section>
</template>

<script>
export default {
  name: 'HeroSection',
  methods: {
    scrollToSection(sectionId) {
      const element = document.getElementById(sectionId)
      if (element) {
        element.scrollIntoView({ behavior: 'smooth' })
      }
    }
  }
}
</script>

<style scoped>
.hero-section {
  background: linear-gradient(135deg, var(--color-black) 0%, var(--color-gray-dark) 100%);
  position: relative;
  overflow: hidden;
}

.hero-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: 
    radial-gradient(circle at 20% 50%, rgba(255,255,255,0.05) 0%, transparent 50%),
    radial-gradient(circle at 80% 80%, rgba(255,255,255,0.03) 0%, transparent 50%);
  pointer-events: none;
}

.hero-content {
  text-align: center;
  z-index: 1;
  position: relative;
  animation: fade-in-up 1s ease-out;
}

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero-title {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: var(--spacing-lg);
}

.title-line {
  font-size: 6rem;
  font-weight: 900;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--color-white);
  text-shadow: 4px 4px 0 var(--color-gray-medium);
  line-height: 1;
}

.title-slogan {
  font-size: 2.5rem;
  font-weight: 700;
  letter-spacing: 0.15em;
  color: var(--color-gray-lighter);
  text-transform: uppercase;
  border: var(--border-thick) solid var(--color-white);
  padding: var(--spacing-md);
  display: inline-block;
  box-shadow: 8px 8px 0 var(--color-gray-medium);
  background-color: var(--color-black);
}

.hero-subtitle {
  margin-top: var(--spacing-lg);
  font-size: var(--font-size-md);
  color: var(--color-gray-light);
}

.hero-subtitle p {
  margin: 0.5rem 0;
  font-weight: 400;
}

.scroll-down-btn {
  margin-top: var(--spacing-xl);
  width: 60px;
  height: 60px;
  border-radius: 50%;
  font-size: 2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  animation: bounce 2s infinite;
  background-color: var(--color-white);
  color: var(--color-black);
  border: var(--border-thick) solid var(--color-black);
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(10px);
  }
}

@media (max-width: 768px) {
  .title-line {
    font-size: 3.5rem;
  }
  
  .title-slogan {
    font-size: 1.5rem;
    padding: var(--spacing-sm);
  }
  
  .hero-subtitle {
    font-size: var(--font-size-sm);
  }
}
</style>

