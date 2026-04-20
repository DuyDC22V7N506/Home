<template>
  <nav class="navbar navbar-expand-lg navbar-dark navbar-tech fixed-top" id="main-navbar">
    <div class="container">
      <a class="navbar-brand glow-text" href="#home">
        <i class="bi bi-terminal-fill me-2"></i>DEV
      </a>
      <button
        class="navbar-toggler border-0"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#navbarNav"
        aria-controls="navbarNav"
        aria-expanded="false"
        aria-label="Toggle navigation"
        id="navbar-toggler"
      >
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarNav">
        <ul class="navbar-nav ms-auto">
          <li class="nav-item" v-for="item in navItems" :key="item.id">
            <a
              class="nav-link"
              :class="{ active: activeSection === item.id }"
              :href="'#' + item.id"
              :id="'nav-' + item.id"
            >
              <i :class="item.icon" class="me-1"></i>{{ item.label }}
            </a>
          </li>
        </ul>
      </div>
    </div>
  </nav>
</template>

<script>
export default {
  name: 'NavBar',
  props: {
    activeSection: {
      type: String,
      default: 'home'
    }
  },
  data() {
    return {
      navItems: [
        { id: 'home', label: 'Home', icon: 'bi bi-house' },
        { id: 'about', label: 'About', icon: 'bi bi-person' },
        { id: 'skills', label: 'Skills', icon: 'bi bi-code-slash' },
        { id: 'projects', label: 'Projects', icon: 'bi bi-folder' },
        { id: 'contact', label: 'Contact', icon: 'bi bi-envelope' }
      ]
    }
  }
}
</script>
