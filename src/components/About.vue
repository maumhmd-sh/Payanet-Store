<template>
  <section id="about" class="about-section bg-soft">
    <div class="container">

      <!-- HEADER -->
      <div class="about-header">
        <h2>Kenapa Memilih PayaNet?</h2>
        <p>
          PayaNet hadir sebagai solusi Cloud VPS dan Hosting
          yang dirancang untuk performa tinggi, keamanan maksimal,
          serta kemudahan pengelolaan server untuk berbagai kebutuhan.
        </p>
      </div>

      <!-- FEATURE GRID -->
      <div class="feature-grid">
        <div class="card feature-card">
          <h3>⚡ Performa Tinggi</h3>
          <p>
            Infrastruktur modern dengan resource dedicated
            untuk memastikan kecepatan dan stabilitas optimal.
          </p>
          <ul>
            <li>NVMe SSD Enterprise</li>
            <li>CPU Dedicated Core</li>
            <li>Jaringan Low Latency</li>
          </ul>
        </div>

        <div class="card feature-card">
          <h3>🔒 Keamanan Berlapis</h3>
          <p>
            Data dan layanan Anda dilindungi sistem keamanan
            berlapis untuk meminimalkan risiko gangguan.
          </p>
          <ul>
            <li>Firewall Aktif</li>
            <li>Proteksi DDoS</li>
            <li>Monitoring 24/6</li>
          </ul>
        </div>

        <div class="card feature-card">
          <h3>☁ Infrastruktur Cloud</h3>
          <p>
            Infrastruktur cloud fleksibel yang siap diskalakan
            sesuai pertumbuhan kebutuhan Anda.
          </p>
          <ul>
            <li>High Availability</li>
            <li>Auto Resource Scaling</li>
            <li>Cloud Ready</li>
          </ul>
        </div>

        <div class="card feature-card">
          <h3>💬 Support Profesional</h3>
          <p>
            Tim teknis berpengalaman siap membantu Anda
            dengan respon cepat dan solusi tepat.
          </p>
          <ul>
            <li>Support 24/6</li>
            <li>Tim Berpengalaman</li>
            <li>Fast Response</li>
          </ul>
        </div>
      </div>

      <!-- WHY PAYANET (STACKED, NOT SIDE) -->
      <div class="about-block">
        <div class="card">
          <h3>Siapa yang Cocok Menggunakan PayaNet?</h3>
          <p>
            Layanan PayaNet cocok untuk berbagai kebutuhan,
            mulai dari personal project hingga sistem berskala besar.
          </p>

          <div class="tag-list">
            <span>Website Bisnis</span>
            <span>Toko Online</span>
            <span>Aplikasi Web</span>
            <span>API & Backend</span>
            <span>Server Game</span>
            <span>Project AI</span>
          </div>
        </div>
      </div>

      <!-- COMMITMENT -->
      <div class="about-block">
        <div class="card highlight">
          <h3>Komitmen Kami</h3>
          <p>
            Kami berkomitmen memberikan layanan server yang stabil,
            aman, dan terus ditingkatkan sesuai kebutuhan pengguna.
          </p>
          <p class="uptime">
            <strong>Uptime 98.0%</strong> dengan infrastruktur
            handal dan monitoring berkelanjutan.
          </p>
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
/* ===== BASE ===== */
.about-section {
  position: relative;
}

.container {
  max-width: 1200px;
  margin: auto;
  padding: 0 16px;
}

/* ===== HEADER ===== */
.about-header {
  max-width: 760px;
  margin-bottom: 56px;
}

.about-header h2 {
  font-size: 36px;
  margin-bottom: 14px;
}

.about-header p {
  font-size: 17px;
  color: var(--text-muted);
}

/* ===== FEATURE GRID ===== */
.feature-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 28px;
  margin-bottom: 64px;
}

.feature-card h3 {
  margin-bottom: 10px;
}

.feature-card p {
  font-size: 15px;
}

.feature-card ul {
  margin-top: 14px;
  padding-left: 18px;
}

.feature-card li {
  margin-bottom: 8px;
  font-size: 14px;
  color: var(--text-muted);
}

/* ===== STACKED BLOCK ===== */
.about-block {
  margin-bottom: 32px;
}

.tag-list {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 14px;
}

.tag-list span {
  background: rgba(59,130,246,.15);
  color: var(--secondary);
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 14px;
}

.highlight {
  background: linear-gradient(
    135deg,
    rgba(59,130,246,.25),
    rgba(56,189,248,.15)
  );
}

.uptime {
  margin-top: 10px;
}

/* ===== RESPONSIVE ===== */
@media (max-width: 1024px) {
  .feature-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .about-header h2 {
    font-size: 26px;
  }

  .about-header p {
    font-size: 15px;
  }

  .feature-grid {
    grid-template-columns: 1fr;
  }
}
</style>
