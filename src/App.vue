<template>
  <div>
    <!-- Splash Screen -->
    <SplashScreen v-if="showSplash" @enter="hideSplash" />

    <!-- Main Content -->
    <div v-show="!showSplash" class="main-content">
      <ParticleBackground />
      <NavBar :active-section="activeSection" />
      <HeroSection />
      <AboutSection />
      <SkillsSection />
      <ProjectsSection />
      <ContactSection />
      <FooterSection />
    </div>
  </div>
</template>

<script>
import SplashScreen from './components/SplashScreen.vue'
import ParticleBackground from './components/ParticleBackground.vue'
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import SkillsSection from './components/SkillsSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
import ContactSection from './components/ContactSection.vue'
import FooterSection from './components/FooterSection.vue'

export default {
  name: 'App',
  components: {
    SplashScreen,
    ParticleBackground,
    NavBar,
    HeroSection,
    AboutSection,
    SkillsSection,
    ProjectsSection,
    ContactSection,
    FooterSection
  },
  data() {
    return {
      showSplash: true,
      activeSection: 'home'
    }
  },
  methods: {
    hideSplash() {
      this.showSplash = false
      this.$nextTick(() => {
        this.initScrollObserver()
      })
    },
    initScrollObserver() {
      const sections = document.querySelectorAll('section[id]')
      const observer = new IntersectionObserver(
        (entries) => {
          entries.forEach((entry) => {
            if (entry.isIntersecting) {
              this.activeSection = entry.target.id
            }
          })
        },
        { threshold: 0.3 }
      )
      sections.forEach((section) => observer.observe(section))

      // Fade-in animation observer
      const fadeElements = document.querySelectorAll('.fade-in-up')
      const fadeObserver = new IntersectionObserver(
        (entries) => {
          entries.forEach((entry) => {
            if (entry.isIntersecting) {
              entry.target.classList.add('visible')
            }
          })
        },
        { threshold: 0.1 }
      )
      fadeElements.forEach((el) => fadeObserver.observe(el))
    }
  }
}
</script>

<style>
.main-content {
  position: relative;
  z-index: 1;
}
</style>
