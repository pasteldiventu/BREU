<template>
  <nav class="navigation" :class="{ 'scrolled': isScrolled }">
    <div class="nav-brand">BREU</div>
    <ul class="nav-links" :class="{ 'mobile-open': mobileMenuOpen }">
      <li><a href="#hero" @click="scrollTo('hero')">INÍCIO</a></li>
      <li><a href="#about" @click="scrollTo('about')">SOBRE</a></li>
      <li><a href="#gallery" @click="scrollTo('gallery')">GALERIA</a></li>
      <li><a href="#news" @click="scrollTo('news')">NOVIDADES</a></li>
      <li><a href="#contact" @click="scrollTo('contact')">CONTATO</a></li>
    </ul>
    <button class="nav-toggle" @click="toggleMobileMenu" :aria-expanded="mobileMenuOpen">
      <span></span>
      <span></span>
      <span></span>
    </button>
  </nav>
</template>

<script>
export default {
  name: 'Navigation',
  data() {
    return {
      isScrolled: false,
      mobileMenuOpen: false
    }
  },
  mounted() {
    window.addEventListener('scroll', this.handleScroll)
  },
  beforeUnmount() {
    window.removeEventListener('scroll', this.handleScroll)
  },
  methods: {
    handleScroll() {
      this.isScrolled = window.scrollY > 50
    },
    scrollTo(sectionId) {
      const element = document.getElementById(sectionId)
      if (element) {
        element.scrollIntoView({ behavior: 'smooth' })
        this.mobileMenuOpen = false
      }
    },
    toggleMobileMenu() {
      this.mobileMenuOpen = !this.mobileMenuOpen
    }
  }
}
</script>

<style scoped>
.navigation {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background-color: var(--color-black);
  border-bottom: var(--border-thick) solid var(--color-white);
  padding: var(--spacing-sm) var(--spacing-lg);
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 1000;
  transition: all 0.3s ease;
  box-shadow: 0 4px 0 var(--color-gray-medium);
}

.navigation.scrolled {
  box-shadow: 0 8px 0 var(--color-gray-medium);
}

.nav-brand {
  font-size: var(--font-size-lg);
  font-weight: 900;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--color-white);
}

.nav-links {
  display: flex;
  list-style: none;
  gap: var(--spacing-lg);
  margin: 0;
  padding: 0;
}

.nav-links a {
  color: var(--color-white);
  font-weight: 700;
  text-transform: uppercase;
  font-size: 0.9rem;
  letter-spacing: 0.05em;
  padding: var(--spacing-sm) 0;
  border-bottom: 2px solid transparent;
  transition: all 0.3s ease;
}

.nav-links a:hover {
  border-bottom-color: var(--color-white);
  transform: translateY(-2px);
}

.nav-toggle {
  display: none;
  flex-direction: column;
  background: none;
  border: none;
  cursor: pointer;
  padding: 0;
  width: 30px;
  height: 24px;
  justify-content: space-between;
}

.nav-toggle span {
  width: 100%;
  height: 3px;
  background-color: var(--color-white);
  transition: all 0.3s ease;
}

@media (max-width: 768px) {
  .nav-toggle {
    display: flex;
  }
  
  .nav-links {
    position: fixed;
    top: 60px;
    left: 0;
    width: 100%;
    background-color: var(--color-black);
    border-bottom: var(--border-thick) solid var(--color-white);
    flex-direction: column;
    padding: var(--spacing-md);
    gap: var(--spacing-sm);
    transform: translateX(-100%);
    transition: transform 0.3s ease;
    box-shadow: 0 8px 0 var(--color-gray-medium);
  }
  
  .nav-links.mobile-open {
    transform: translateX(0);
  }
  
  .nav-toggle[aria-expanded="true"] span:nth-child(1) {
    transform: rotate(45deg) translate(8px, 8px);
  }
  
  .nav-toggle[aria-expanded="true"] span:nth-child(2) {
    opacity: 0;
  }
  
  .nav-toggle[aria-expanded="true"] span:nth-child(3) {
    transform: rotate(-45deg) translate(7px, -7px);
  }
}
</style>

