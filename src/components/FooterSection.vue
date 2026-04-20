<template>
  <footer class="footer-tech text-center">
    <div class="container">
      <p class="mb-1">
        <i class="bi bi-code-slash me-1" style="color:var(--accent-cyan);"></i>
        Built with <span class="glow-text">Vue.js</span> & <span class="glow-text">Bootstrap</span>
      </p>
      <p class="mb-0">&copy; {{ year }} Khánh Duy. All rights reserved.</p>
    </div>
  </footer>
</template>

<script>
export default {
  name: 'FooterSection',
  computed: {
    year() { return new Date().getFullYear() }
  }
}
</script>
