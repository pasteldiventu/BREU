<template>
  <section id="gallery" class="gallery-section">
    <h2 class="section-title">GALERIA</h2>
    <div class="gallery-grid">
      <div 
        v-for="(item, index) in galleryItems" 
        :key="index"
        class="gallery-item"
        :class="{ 'large': index % 5 === 0 }"
        @click="openModal(index)"
      >
        <div class="gallery-placeholder">
          <span class="gallery-number">{{ String(index + 1).padStart(2, '0') }}</span>
        </div>
        <div class="gallery-overlay">
          <span class="gallery-label">VER MAIS</span>
        </div>
      </div>
    </div>
    
    <div v-if="selectedImage !== null" class="modal" @click="closeModal">
      <div class="modal-content" @click.stop>
        <button class="modal-close" @click="closeModal">×</button>
        <div class="modal-image">
          <div class="gallery-placeholder large">
            <span class="gallery-number">{{ String(selectedImage + 1).padStart(2, '0') }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'GallerySection',
  data() {
    return {
      selectedImage: null,
      galleryItems: Array(12).fill(null) // 12 itens de exemplo
    }
  },
  methods: {
    openModal(index) {
      this.selectedImage = index
      document.body.style.overflow = 'hidden'
    },
    closeModal() {
      this.selectedImage = null
      document.body.style.overflow = ''
    }
  }
}
</script>

<style scoped>
.gallery-section {
  background-color: var(--color-black);
  padding-bottom: var(--spacing-xl);
}

.section-title {
  text-align: center;
  margin-bottom: var(--spacing-xl);
  color: var(--color-white);
  font-size: 3rem;
  border-bottom: var(--border-thick) solid var(--color-white);
  padding-bottom: var(--spacing-md);
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: var(--spacing-md);
  max-width: 1400px;
  margin: 0 auto;
}

.gallery-item {
  position: relative;
  aspect-ratio: 1;
  background-color: var(--color-gray-dark);
  border: var(--border-thick) solid var(--color-white);
  cursor: pointer;
  overflow: hidden;
  transition: all 0.3s ease;
  box-shadow: 6px 6px 0 var(--color-gray-medium);
}

.gallery-item.large {
  grid-column: span 2;
  grid-row: span 2;
}

.gallery-item:hover {
  transform: translate(-4px, -4px);
  box-shadow: 10px 10px 0 var(--color-gray-medium);
  border-width: 6px;
}

.gallery-placeholder {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: 
    repeating-linear-gradient(45deg, var(--color-gray-dark), var(--color-gray-dark) 10px, var(--color-gray-medium) 10px, var(--color-gray-medium) 20px);
  position: relative;
}

.gallery-placeholder::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-image: 
    radial-gradient(circle at center, rgba(255,255,255,0.1) 0%, transparent 70%);
}

.gallery-number {
  font-size: 4rem;
  font-weight: 900;
  color: var(--color-white);
  z-index: 1;
  opacity: 0.3;
}

.gallery-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.gallery-item:hover .gallery-overlay {
  opacity: 1;
}

.gallery-label {
  color: var(--color-white);
  font-size: var(--font-size-md);
  font-weight: 900;
  text-transform: uppercase;
  border: var(--border-thick) solid var(--color-white);
  padding: var(--spacing-sm) var(--spacing-md);
  background-color: var(--color-black);
}

.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.95);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fade-in 0.3s ease;
}

@keyframes fade-in {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal-content {
  position: relative;
  max-width: 90%;
  max-height: 90%;
  background-color: var(--color-black);
  border: var(--border-thick) solid var(--color-white);
  padding: var(--spacing-lg);
}

.modal-close {
  position: absolute;
  top: -20px;
  right: -20px;
  width: 50px;
  height: 50px;
  font-size: 2.5rem;
  line-height: 1;
  z-index: 1001;
}

.modal-image {
  width: 100%;
  height: 100%;
}

.gallery-placeholder.large .gallery-number {
  font-size: 8rem;
}

@media (max-width: 768px) {
  .gallery-grid {
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  }
  
  .gallery-item.large {
    grid-column: span 1;
    grid-row: span 1;
  }
  
  .gallery-number {
    font-size: 2rem;
  }
  
  .section-title {
    font-size: 2rem;
  }
}
</style>

