<template>
  <div class="splash-screen" :class="{ 'fade-out': fading }" @click="enter">
    <canvas ref="splashCanvas" class="particle-canvas"></canvas>
    <div class="text-center position-relative" style="z-index: 2">
      <div class="splash-icon mx-auto">
        <i class="bi bi-cpu"></i>
      </div>
      <h1 class="splash-name glow-text">PORTFOLIO</h1>
      <div class="splash-dots">
        <span></span><span></span><span></span><span></span>
      </div>
      <button class="splash-enter mt-3" id="splash-enter-btn">
        Click to enter<span class="typing-cursor"></span>
      </button>
      <p class="splash-subtitle">❖ Tech Portfolio ❖</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SplashScreen',
  emits: ['enter'],
  data() {
    return {
      fading: false,
      particles: [],
      animFrame: null
    }
  },
  mounted() {
    this.initParticles()
  },
  beforeUnmount() {
    if (this.animFrame) cancelAnimationFrame(this.animFrame)
  },
  methods: {
    enter() {
      this.fading = true
      setTimeout(() => {
        this.$emit('enter')
      }, 800)
    },
    initParticles() {
      const canvas = this.$refs.splashCanvas
      if (!canvas) return
      const ctx = canvas.getContext('2d')
      canvas.width = window.innerWidth
      canvas.height = window.innerHeight

      for (let i = 0; i < 80; i++) {
        this.particles.push({
          x: Math.random() * canvas.width,
          y: Math.random() * canvas.height,
          size: Math.random() * 2 + 0.5,
          speedX: (Math.random() - 0.5) * 0.5,
          speedY: Math.random() * 0.5 + 0.2,
          opacity: Math.random() * 0.5 + 0.2
        })
      }

      const animate = () => {
        ctx.clearRect(0, 0, canvas.width, canvas.height)
        this.particles.forEach(p => {
          ctx.beginPath()
          ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2)
          ctx.fillStyle = `rgba(0, 210, 255, ${p.opacity})`
          ctx.fill()
          p.x += p.speedX
          p.y += p.speedY
          if (p.y > canvas.height) { p.y = 0; p.x = Math.random() * canvas.width }
          if (p.x > canvas.width) p.x = 0
          if (p.x < 0) p.x = canvas.width
        })
        this.animFrame = requestAnimationFrame(animate)
      }
      animate()

      window.addEventListener('resize', () => {
        canvas.width = window.innerWidth
        canvas.height = window.innerHeight
      })
    }
  }
}
</script>
