<template>
  <section id="home" class="hero">
    <div class="container hero-grid">

      <!-- TEXT UTAMA -->
      <div class="hero-text">
        <h1>
          Cloud VPS & Hosting
          <span>Performa Tinggi di Indonesia</span>
        </h1>

        <p class="subtitle">
          PayaNet menyediakan layanan Cloud VPS dan Web Hosting
          dengan infrastruktur modern, stabil, dan aman.
          Cocok untuk website bisnis, aplikasi, server game,
          hingga kebutuhan developer profesional.
        </p>

        <!-- KEY POINTS -->
        <ul class="points">
          <li>⚡ NVMe SSD Super Cepat</li>
          <li>☁ Infrastruktur Cloud Terdistribusi</li>
          <li>🔒 Proteksi Keamanan & Backup Otomatis</li>
          <li>📈 Mudah Upgrade Resource Kapan Saja</li>
        </ul>

        <!-- CTA -->
        <div class="actions">
          <a href="#vps" class="btn">Lihat Paket VPS</a>
          <a href="#contact" class="btn outline">Hubungi Sales</a>
        </div>

        <!-- TRUST -->
        <div class="trust">
          <div>
            <h3>37+</h3>
            <p>Client Aktif</p>
          </div>
          <div>
            <h3>98.0%</h3>
            <p>Uptime Server</p>
          </div>
          <div>
            <h3>24/6</h3>
            <p>Technical Support</p>
          </div>
        </div>
      </div>

      <!-- INFO CARD -->
      <div class="hero-card">
        <div class="card">
          <h3>Kenapa Pilih PayaNet?</h3>

          <p>
            Kami membangun layanan server dengan fokus pada
            kecepatan, kestabilan, dan kemudahan penggunaan.
            Seluruh server menggunakan hardware terbaru
            dan jaringan berkualitas tinggi.
          </p>

          <ul class="mini-points">
            <li>✔ Data Center Indonesia</li>
            <li>✔ Full Root Access</li>
            <li>✔ Pilihan OS Windows & Linux</li>
            <li>✔ Support Ramah & Responsif</li>
          </ul>
        </div>
      </div>

    </div>
  </section>
</template>

<style scoped>
/* ===== HERO BASE ===== */
.hero {
  min-height: 100vh;
  padding: 140px 0 80px;
  background: linear-gradient(
    135deg,
    #1e3a8a 0%,
    #0b1220 60%
  );
}

.hero-grid {
  max-width: 1200px;
  margin: auto;
  padding: 0 16px;

  display: grid;
  grid-template-columns: 1.3fr 1fr;
  gap: 56px;
  align-items: center;
}

/* ===== TEXT ===== */
.hero-text h1 {
  font-size: 44px;
  line-height: 1.25;
  margin-bottom: 20px;
}

.hero-text span {
  display: block;
  color: var(--secondary);
}

.subtitle {
  font-size: 17px;
  margin-bottom: 26px;
  color: var(--text-muted);
}

/* ===== POINTS ===== */
.points {
  list-style: none;
  padding: 0;
  margin-bottom: 30px;
}

.points li {
  margin-bottom: 10px;
}

/* ===== CTA ===== */
.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  margin-bottom: 36px;
}

/* ===== TRUST ===== */
.trust {
  display: flex;
  gap: 32px;
}

.trust h3 {
  font-size: 26px;
  color: var(--secondary);
}

.trust p {
  font-size: 14px;
  color: var(--text-muted);
}

/* ===== CARD ===== */
.hero-card .card {
  background: rgba(19, 32, 66, 0.92);
  backdrop-filter: blur(14px);
}

/* ===== MINI POINTS ===== */
.mini-points {
  margin-top: 16px;
  padding-left: 18px;
}

.mini-points li {
  margin-bottom: 8px;
  font-size: 14px;
  color: var(--text-muted);
}

/* ===================== */
/* ===== RESPONSIVE ===== */
/* ===================== */

@media (max-width: 1024px) {
  .hero-grid {
    grid-template-columns: 1fr;
  }

  .hero-card {
    margin-top: 32px;
  }
}

@media (max-width: 640px) {
  .hero {
    padding-top: 120px;
  }

  .hero-text h1 {
    font-size: 30px;
  }

  .subtitle {
    font-size: 15px;
  }

  .trust {
    flex-wrap: wrap;
    gap: 20px;
  }
}
</style>
