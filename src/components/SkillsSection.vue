<template>
  <section id="skills" class="skills-section">
    <div class="container">
      <div class="text-center mb-5 fade-in-up">
        <h2 class="section-title glow-text">Skills</h2>
        <div class="section-line"></div>
      </div>
      <div class="row justify-content-center">
        <div class="col-lg-10">
          <div class="glass p-4 p-lg-5 fade-in-up">
            <div class="row">
              <div class="col-md-6 mb-4" v-for="cat in categories" :key="cat.name">
                <div class="skill-category">
                  <div class="skill-category-title">{{ cat.name }}</div>
                  <div>
                    <span class="skill-tag glass" v-for="s in cat.skills" :key="s.name">
                      <i :class="s.icon" :style="{color:s.color}"></i>{{ s.name }}
                    </span>
                  </div>
                </div>
              </div>
            </div>
            <div class="mt-4 pt-4" style="border-top:1px solid var(--glass-border);">
              <div class="skill-category-title mb-3">Proficiency</div>
              <div class="row">
                <div class="col-md-6 mb-3" v-for="b in bars" :key="b.name">
                  <div class="d-flex justify-content-between mb-1">
                    <span style="font-family:var(--font-mono);font-size:0.8rem;">{{ b.name }}</span>
                    <span style="font-family:var(--font-mono);font-size:0.8rem;color:var(--accent-cyan);">{{ b.level }}%</span>
                  </div>
                  <div class="skill-bar-wrapper">
                    <div class="skill-bar" :style="{width:(anim?b.level:0)+'%'}"></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'SkillsSection',
  data() {
    return {
      anim: false,
      categories: [
        { name: 'Frontend', skills: [
          { name: 'HTML5', icon: 'bi bi-filetype-html', color: '#e34f26' },
          { name: 'CSS3', icon: 'bi bi-filetype-css', color: '#1572b6' },
          { name: 'JavaScript', icon: 'bi bi-filetype-js', color: '#f7df1e' },
          { name: 'Vue.js', icon: 'bi bi-hexagon', color: '#42b883' },
          { name: 'Bootstrap', icon: 'bi bi-bootstrap', color: '#7952b3' }
        ]},
        { name: 'Backend', skills: [
          { name: 'Node.js', icon: 'bi bi-server', color: '#339933' },
          { name: 'Python', icon: 'bi bi-filetype-py', color: '#3776ab' },
          { name: 'PHP', icon: 'bi bi-filetype-php', color: '#777bb4' }
        ]},
        { name: 'Database', skills: [
          { name: 'MySQL', icon: 'bi bi-database', color: '#4479a1' },
          { name: 'MongoDB', icon: 'bi bi-database-fill', color: '#47a248' }
        ]},
        { name: 'Tools', skills: [
          { name: 'Git', icon: 'bi bi-git', color: '#f05032' },
          { name: 'VS Code', icon: 'bi bi-code-square', color: '#007acc' },
          { name: 'Figma', icon: 'bi bi-vector-pen', color: '#f24e1e' }
        ]}
      ],
      bars: [
        { name: 'HTML / CSS', level: 90 },
        { name: 'JavaScript', level: 80 },
        { name: 'Vue.js', level: 75 },
        { name: 'Node.js', level: 70 },
        { name: 'Python', level: 65 },
        { name: 'Database', level: 70 }
      ]
    }
  },
  mounted() {
    const obs = new IntersectionObserver(e => {
      if (e[0].isIntersecting) { this.anim = true; obs.disconnect() }
    }, { threshold: 0.3 })
    obs.observe(this.$el)
  }
}
</script>
