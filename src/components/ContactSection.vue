<template>
  <section id="contact" class="contact-section">
    <div class="container">
      <div class="text-center mb-5 fade-in-up">
        <h2 class="section-title glow-text">Contact</h2>
        <div class="section-line"></div>
        <p class="text-secondary mt-3" style="font-family:var(--font-mono);font-size:0.85rem;">
          Hãy liên hệ với mình nếu bạn có câu hỏi hoặc muốn hợp tác!
        </p>
      </div>
      <div class="row justify-content-center">
        <div class="col-lg-8">
          <div class="glass p-4 p-lg-5 fade-in-up">
            <!-- Social Links -->
            <div class="d-flex justify-content-center gap-3 mb-4">
              <a v-for="s in socials" :key="s.icon" :href="s.url" target="_blank"
                class="social-link glass" :title="s.name" :id="'social-'+s.name.toLowerCase()">
                <i :class="s.icon" style="color:var(--text-secondary);"></i>
              </a>
            </div>

            <!-- Contact Form -->
            <form class="contact-form" @submit.prevent="submitForm">
              <div class="row g-3">
                <div class="col-md-6">
                  <input type="text" class="form-control" placeholder="Họ tên" id="contact-name" required />
                </div>
                <div class="col-md-6">
                  <input type="email" class="form-control" placeholder="Email" id="contact-email" required />
                </div>
                <div class="col-12">
                  <input type="text" class="form-control" placeholder="Tiêu đề" id="contact-subject" />
                </div>
                <div class="col-12">
                  <textarea class="form-control" rows="5" placeholder="Nội dung tin nhắn..." id="contact-message" required></textarea>
                </div>
                <div class="col-12 text-center">
                  <button type="submit" class="btn btn-glow" id="contact-submit">
                    <i class="bi bi-send me-2"></i>Gửi tin nhắn
                  </button>
                </div>
              </div>
            </form>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ContactSection',
  data() {
    return {
      socials: [
        { name: 'GitHub', icon: 'bi bi-github', url: 'https://github.com/DuyDC22V7N506' },
        { name: 'Facebook', icon: 'bi bi-facebook', url: 'https://facebook.com/' },
        { name: 'LinkedIn', icon: 'bi bi-linkedin', url: 'https://linkedin.com/' },
        { name: 'Instagram', icon: 'bi bi-instagram', url: 'https://instagram.com/' },
        { name: 'Email', icon: 'bi bi-envelope-fill', url: 'mailto:duydc22v7n506@vlvh.ctu.edu.vn' }
      ]
    }
  },
  methods: {
    submitForm() {
      alert('Cảm ơn bạn đã liên hệ! 🎉')
    }
  }
}
</script>
