<template>
  <section id="about" class="about-section">
    <div class="about-container">
      <h2 class="section-title">QUEM SOMOS</h2>
      <div class="about-content">
        <div class="about-text">
          <p>
            BREU é uma gravadora independente que nasceu das ruas para chegar ao topo. 
            Acreditamos no poder da música autêntica, da arte que vem das periferias 
            e das vozes que precisam ser ouvidas.
          </p>
          <p>
            Nossa missão é descobrir e promover talentos que representam a verdadeira 
            essência do hip-hop, trap e música urbana brasileira. Somos mais que uma 
            gravadora - somos um movimento cultural.
          </p>
        </div>
        <div class="about-features">
          <div class="feature-box">
            <h3>INDEPENDENTE</h3>
            <p>100% autônoma e focada em artistas</p>
          </div>
          <div class="feature-box">
            <h3>DA RUA</h3>
            <p>Raízes nas periferias e comunidades</p>
          </div>
          <div class="feature-box">
            <h3>PRO TOPO</h3>
            <p>Amplificando vozes para o mundo</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'AboutSection'
}
</script>

<style scoped>
.about-section {
  background-color: var(--color-gray-dark);
  position: relative;
}

.about-section::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: 
    repeating-linear-gradient(45deg, transparent, transparent 10px, rgba(255,255,255,0.02) 10px, rgba(255,255,255,0.02) 20px);
  pointer-events: none;
}

.about-container {
  max-width: 1200px;
  width: 100%;
  z-index: 1;
  position: relative;
}

.section-title {
  text-align: center;
  margin-bottom: var(--spacing-xl);
  color: var(--color-white);
  font-size: 3rem;
  border-bottom: var(--border-thick) solid var(--color-white);
  padding-bottom: var(--spacing-md);
}

.about-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-xl);
  align-items: start;
}

.about-text {
  font-size: var(--font-size-md);
  line-height: 2;
}

.about-text p {
  margin-bottom: var(--spacing-md);
  color: var(--color-gray-lighter);
}

.about-features {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
}

.feature-box {
  background-color: var(--color-black);
  border: var(--border-thick) solid var(--color-white);
  padding: var(--spacing-lg);
  box-shadow: 8px 8px 0 var(--color-gray-medium);
  transition: all 0.3s ease;
}

.feature-box:hover {
  transform: translate(-4px, -4px);
  box-shadow: 12px 12px 0 var(--color-gray-medium);
}

.feature-box h3 {
  color: var(--color-white);
  margin-bottom: var(--spacing-sm);
  font-size: 1.8rem;
}

.feature-box p {
  color: var(--color-gray-light);
  font-size: var(--font-size-sm);
}

@media (max-width: 968px) {
  .about-content {
    grid-template-columns: 1fr;
  }
  
  .section-title {
    font-size: 2rem;
  }
}
</style>

