<template>
  <section id="projects" class="projects-section">
    <div class="container">
      <div class="text-center mb-5 fade-in-up">
        <h2 class="section-title glow-text">Projects</h2>
        <div class="section-line"></div>
      </div>
      <div class="row g-4 justify-content-center">
        <div class="col-md-6 col-lg-4 fade-in-up" v-for="(p,i) in projects" :key="i">
          <div class="glass project-card p-4">
            <div class="project-icon" :style="{background:p.iconBg,borderColor:p.iconBorder}">
              <i :class="p.icon" :style="{color:p.iconColor}"></i>
            </div>
            <h3 class="project-title">{{ p.title }}</h3>
            <p class="project-desc">{{ p.desc }}</p>
            <div class="project-tech">
              <span class="tech-badge" v-for="t in p.tech" :key="t">{{ t }}</span>
            </div>
            <div class="mt-3">
              <a v-if="p.link" :href="p.link" target="_blank" class="btn btn-sm btn-outline-light rounded-pill px-3"
                style="font-size:0.75rem;font-family:var(--font-mono);">
                <i class="bi bi-box-arrow-up-right me-1"></i>Demo
              </a>
              <a v-if="p.github" :href="p.github" target="_blank" class="btn btn-sm btn-outline-light rounded-pill px-3 ms-2"
                style="font-size:0.75rem;font-family:var(--font-mono);">
                <i class="bi bi-github me-1"></i>Code
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ProjectsSection',
  data() {
    return {
      projects: [
        {
          title: 'Portfolio Website',
          desc: 'Trang giới thiệu cá nhân với hiệu ứng particle, glassmorphism và thiết kế cyber-tech.',
          icon: 'bi bi-globe2',
          iconBg: 'rgba(0,210,255,0.1)',
          iconBorder: 'rgba(0,210,255,0.2)',
          iconColor: '#00d2ff',
          tech: ['Vue.js', 'Bootstrap', 'CSS3'],
          link: '',
          github: 'https://github.com/DuyDC22V7N506/Home'
        },
        {
          title: 'Frontend CT449',
          desc: 'Dự án Frontend cho môn Phát triển ứng dụng Web CT449 tại ĐH Cần Thơ.',
          icon: 'bi bi-window-stack',
          iconBg: 'rgba(66,184,131,0.1)',
          iconBorder: 'rgba(66,184,131,0.2)',
          iconColor: '#42b883',
          tech: ['Vue.js'],
          link: '',
          github: 'https://github.com/DuyDC22V7N506/DC22V7N506_NguyenKhanhDuy_Frontend'
        },
        {
          title: 'Backend 1',
          desc: 'Dự án Backend phần 1 cho môn Phát triển ứng dụng Web CT449.',
          icon: 'bi bi-server',
          iconBg: 'rgba(123,47,255,0.1)',
          iconBorder: 'rgba(123,47,255,0.2)',
          iconColor: '#7b2fff',
          tech: ['JavaScript', 'Node.js'],
          link: '',
          github: 'https://github.com/DuyDC22V7N506/DC22V7N506_NGUYENKHANHDUY_Backend1'
        },
        {
          title: 'Backend 2',
          desc: 'Dự án Backend phần 2 cho môn Phát triển ứng dụng Web CT449.',
          icon: 'bi bi-hdd-rack',
          iconBg: 'rgba(255,45,205,0.1)',
          iconBorder: 'rgba(255,45,205,0.2)',
          iconColor: '#ff2dcd',
          tech: ['JavaScript', 'Node.js'],
          link: '',
          github: 'https://github.com/DuyDC22V7N506/DC22V7N506_NguyenKhanhDuy_Backend2'
        },
        {
          title: 'Backend 1.2',
          desc: 'Phần mở rộng Backend 1 cho môn Phát triển ứng dụng Web CT449.',
          icon: 'bi bi-database-gear',
          iconBg: 'rgba(251,191,36,0.1)',
          iconBorder: 'rgba(251,191,36,0.2)',
          iconColor: '#fbbf24',
          tech: ['JavaScript', 'Node.js'],
          link: '',
          github: 'https://github.com/DuyDC22V7N506/Backend1_2'
        },
        {
          title: 'Niên luận ngành CT466',
          desc: 'Dự án niên luận ngành CT466 tại Đại học Cần Thơ.',
          icon: 'bi bi-journal-code',
          iconBg: 'rgba(58,123,255,0.1)',
          iconBorder: 'rgba(58,123,255,0.2)',
          iconColor: '#3a7bff',
          tech: ['Jupyter Notebook', 'Python'],
          link: '',
          github: 'https://github.com/DuyDC22V7N506/CT466_DC22V7N506_NguyenKhanhDuy'
        }
      ]
    }
  }
}
</script>
