<template>
  <section id="about" class="about-section">
    <div class="container">
      <div class="text-center mb-5 fade-in-up">
        <h2 class="section-title glow-text">About Me</h2>
        <div class="section-line"></div>
      </div>

      <div class="row justify-content-center">
        <div class="col-lg-10">
          <div class="glass p-4 p-lg-5 fade-in-up">
            <div class="row align-items-center">
              <!-- Terminal-style intro -->
              <div class="col-lg-6 mb-4 mb-lg-0">
                <div class="p-3 rounded-3" style="background: rgba(0,0,0,0.3); border: 1px solid var(--glass-border);">
                  <div class="d-flex align-items-center gap-2 mb-3 pb-2" style="border-bottom: 1px solid var(--glass-border);">
                    <span style="width:12px;height:12px;border-radius:50%;background:#ff5f57;"></span>
                    <span style="width:12px;height:12px;border-radius:50%;background:#ffbd2e;"></span>
                    <span style="width:12px;height:12px;border-radius:50%;background:#28c840;"></span>
                    <span class="ms-2" style="font-family:var(--font-mono);font-size:0.75rem;color:var(--text-muted);">about.sh</span>
                  </div>
                  <div style="font-family:var(--font-mono);font-size:0.85rem;line-height:2;">
                    <p class="mb-1"><span style="color:var(--accent-cyan);">$</span> cat intro.txt</p>
                    <p class="mb-1" style="color:var(--text-secondary);">
                      Xin chào! Mình là <span style="color:var(--accent-cyan);">Khánh Duy</span> 👋
                    </p>
                    <p class="mb-1" style="color:var(--text-secondary);">
                      Sinh viên CNTT tại ĐH Cần Thơ (DC22V7N506)
                    </p>
                    <p class="mb-1" style="color:var(--text-secondary);">
                      Đam mê lập trình web & thiết kế UI
                    </p>
                    <p class="mb-0"><span style="color:var(--accent-cyan);">$</span> <span class="typing-cursor"></span></p>
                  </div>
                </div>
              </div>

              <!-- Info Grid -->
              <div class="col-lg-6">
                <div class="info-grid">
                  <div class="info-item" v-for="info in infoList" :key="info.label">
                    <div class="info-label">{{ info.label }}</div>
                    <div class="info-value">
                      <i :class="info.icon" class="me-1" style="color:var(--accent-cyan);"></i>
                      {{ info.value }}
                    </div>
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
  name: 'AboutSection',
  data() {
    return {
      infoList: [
        { label: 'Họ tên', value: 'Nguyễn Khánh Duy', icon: 'bi bi-person-fill' },
        { label: 'MSSV', value: 'DC22V7N506', icon: 'bi bi-card-text' },
        { label: 'Trường', value: 'ĐH Cần Thơ (VLVH)', icon: 'bi bi-mortarboard-fill' },
        { label: 'Ngành', value: 'Công nghệ Thông tin', icon: 'bi bi-cpu-fill' },
        { label: 'Email', value: 'duydc22v7n506@vlvh.ctu.edu.vn', icon: 'bi bi-envelope-fill' },
        { label: 'GitHub', value: 'DuyDC22V7N506', icon: 'bi bi-github' }
      ]
    }
  }
}
</script>
