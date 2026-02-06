<template>
  <div id="app">
    <SpiralLoader @loaded="onLoaderComplete" />
    <Navigation />
    <HeroSection />
    <AboutSection />
    <GallerySection />
    <NewsSection />
    <ContactSection />
  </div>
</template>

<script>
import SpiralLoader from './components/SpiralLoader.vue'
import Navigation from './components/Navigation.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import GallerySection from './components/GallerySection.vue'
import NewsSection from './components/NewsSection.vue'
import ContactSection from './components/ContactSection.vue'

export default {
  name: 'App',
  components: {
    SpiralLoader,
    Navigation,
    HeroSection,
    AboutSection,
    GallerySection,
    NewsSection,
    ContactSection
  },
  methods: {
    onLoaderComplete() {
      // Animação de entrada concluída
      document.body.style.overflow = ''
    }
  },
  mounted() {
    // Previne scroll durante a animação de entrada
    document.body.style.overflow = 'hidden'
  }
}
</script>

<style>
/* Estilos globais já estão em main.css */
</style>

