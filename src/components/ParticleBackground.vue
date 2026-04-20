<template>
  <canvas ref="bgCanvas" class="particle-canvas"></canvas>
</template>

<script>
export default {
  name: 'ParticleBackground',
  data() {
    return {
      particles: [],
      mouse: { x: 0, y: 0 },
      animFrame: null
    }
  },
  mounted() {
    this.initCanvas()
    window.addEventListener('mousemove', this.handleMouse)
    window.addEventListener('resize', this.handleResize)
  },
  beforeUnmount() {
    if (this.animFrame) cancelAnimationFrame(this.animFrame)
    window.removeEventListener('mousemove', this.handleMouse)
    window.removeEventListener('resize', this.handleResize)
  },
  methods: {
    handleMouse(e) {
      this.mouse.x = e.clientX
      this.mouse.y = e.clientY
    },
    handleResize() {
      const canvas = this.$refs.bgCanvas
      if (canvas) {
        canvas.width = window.innerWidth
        canvas.height = window.innerHeight
      }
    },
    initCanvas() {
      const canvas = this.$refs.bgCanvas
      if (!canvas) return
      const ctx = canvas.getContext('2d')
      canvas.width = window.innerWidth
      canvas.height = window.innerHeight

      const count = Math.min(100, Math.floor(window.innerWidth / 15))
      for (let i = 0; i < count; i++) {
        this.particles.push({
          x: Math.random() * canvas.width,
          y: Math.random() * canvas.height,
          size: Math.random() * 1.5 + 0.5,
          speedX: (Math.random() - 0.5) * 0.3,
          speedY: (Math.random() - 0.5) * 0.3,
          opacity: Math.random() * 0.4 + 0.1
        })
      }

      const animate = () => {
        ctx.clearRect(0, 0, canvas.width, canvas.height)

        this.particles.forEach((p, i) => {
          // Draw particle
          ctx.beginPath()
          ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2)
          ctx.fillStyle = `rgba(0, 210, 255, ${p.opacity})`
          ctx.fill()

          // Mouse interaction
          const dx = this.mouse.x - p.x
          const dy = this.mouse.y - p.y
          const dist = Math.sqrt(dx * dx + dy * dy)
          if (dist < 150) {
            p.x -= dx * 0.01
            p.y -= dy * 0.01
            p.opacity = Math.min(0.8, p.opacity + 0.02)
          } else {
            p.opacity = Math.max(0.1, p.opacity - 0.005)
          }

          // Connect nearby particles
          for (let j = i + 1; j < this.particles.length; j++) {
            const p2 = this.particles[j]
            const d = Math.sqrt((p.x - p2.x) ** 2 + (p.y - p2.y) ** 2)
            if (d < 120) {
              ctx.beginPath()
              ctx.moveTo(p.x, p.y)
              ctx.lineTo(p2.x, p2.y)
              ctx.strokeStyle = `rgba(0, 210, 255, ${0.08 * (1 - d / 120)})`
              ctx.lineWidth = 0.5
              ctx.stroke()
            }
          }

          // Move
          p.x += p.speedX
          p.y += p.speedY
          if (p.x > canvas.width) p.x = 0
          if (p.x < 0) p.x = canvas.width
          if (p.y > canvas.height) p.y = 0
          if (p.y < 0) p.y = canvas.height
        })

        this.animFrame = requestAnimationFrame(animate)
      }
      animate()
    }
  }
}
</script>
