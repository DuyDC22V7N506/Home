<template>
  <section id="home" class="hero-section">
    <div class="container">
      <div class="row align-items-center justify-content-center">
        <div class="col-lg-8 text-center">
          <!-- Avatar -->
          <div class="avatar-wrapper">
            <div class="avatar-ring"></div>
            <div class="avatar-ring-2"></div>
            <img src="/avatar.png" alt="Avatar" class="avatar-img" />
            <div class="status-dot" title="Online"></div>
          </div>

          <!-- Name -->
          <h1 class="hero-name">
            <span class="glow-text">{{ name }}</span>
          </h1>

          <!-- Typing Title -->
          <p class="hero-title">
            {{ displayedTitle }}<span class="typing-cursor"></span>
          </p>

          <!-- Bio -->
          <p class="hero-bio">
            {{ bio }}
          </p>

          <!-- Status Card -->
          <div class="glass status-card mx-auto mt-4" id="status-card">
            <div class="status-indicator">
              <span class="dot"></span>
              <span style="color: #22c55e;">Available</span>
            </div>
            <span class="text-secondary">|</span>
            <span>
              <i class="bi bi-geo-alt me-1" style="color: var(--accent-cyan);"></i>
              {{ location }}
            </span>
          </div>

          <!-- CTA Buttons -->
          <div class="mt-4 d-flex gap-3 justify-content-center flex-wrap">
            <a href="#contact" class="btn btn-glow" id="cta-contact">
              <i class="bi bi-send me-2"></i>Liên hệ
            </a>
            <a href="#projects" class="btn btn-outline-light rounded-pill px-4" id="cta-projects"
              style="font-family: var(--font-mono); font-size: 0.85rem; letter-spacing: 1px;">
              <i class="bi bi-folder2-open me-2"></i>Dự án
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'HeroSection',
  data() {
    return {
      name: 'KHÁNH DUY',
      bio: 'Sinh viên ngành Công nghệ Thông tin tại Đại học Cần Thơ (MSSV: DC22V7N506). Đam mê phát triển ứng dụng web với Vue.js, Node.js và khám phá các công nghệ mới.',
      location: 'Cần Thơ, Việt Nam',
      titles: [
        'Web Developer',
        'Vue.js Enthusiast',
        'Student @ CTU',
        'Full-Stack Learner'
      ],
      displayedTitle: '',
      titleIndex: 0,
      charIndex: 0,
      isDeleting: false,
      typeTimer: null
    }
  },
  mounted() {
    this.typeEffect()
  },
  beforeUnmount() {
    if (this.typeTimer) clearTimeout(this.typeTimer)
  },
  methods: {
    typeEffect() {
      const currentTitle = this.titles[this.titleIndex]

      if (!this.isDeleting) {
        this.displayedTitle = currentTitle.substring(0, this.charIndex + 1)
        this.charIndex++

        if (this.charIndex === currentTitle.length) {
          this.isDeleting = true
          this.typeTimer = setTimeout(() => this.typeEffect(), 2000)
          return
        }
      } else {
        this.displayedTitle = currentTitle.substring(0, this.charIndex - 1)
        this.charIndex--

        if (this.charIndex === 0) {
          this.isDeleting = false
          this.titleIndex = (this.titleIndex + 1) % this.titles.length
        }
      }

      const speed = this.isDeleting ? 50 : 100
      this.typeTimer = setTimeout(() => this.typeEffect(), speed)
    }
  }
}
</script>
