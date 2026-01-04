<template>
  <section id="contact" class="contact-section">
    <div class="container">

      <!-- HEADER -->
      <div class="section-header">
        <h2>Apa Kata Mereka?</h2>
        <p>
          Beberapa pengguna telah mempercayakan server dan hosting mereka kepada PayaNet untuk kebutuhan bisnis dan aplikasi.
        </p>
      </div>

      <!-- REVIEWS -->
      <div class="grid reviews">
        <div class="card review-card" v-for="r in reviews" :key="r.name">
          <div class="stars">⭐⭐⭐⭐⭐</div>
          <p class="review-text">"{{ r.text }}"</p>
          <strong class="review-name"> {{ r.name }}</strong>
        </div>
      </div>

      <!-- CONTACT -->
      <div class="contact-box">
        <h3>Hubungi PayaNet</h3>
        <p>
          Butuh bantuan, konsultasi server, atau penawaran khusus?
          Tim kami siap membantu Anda.
        </p>

        <div class="contact-grid">
          <div class="contact-item">
            <h4>📱 WhatsApp</h4>
            <p>
              <a href="https://wa.me/6281234567890" target="_blank">
                +62 895-4055-01970
              </a>
            </p>
            <small>Fast response 24/6</small>
          </div>

          <div class="contact-item">
            <h4>📧 Email</h4>
            <p>
              <a href="mailto:cs.payanet@gmail.com">
                cs.payanet@gmail.com
              </a>
            </p>
            <small>Respon maksimal 1x24 jam</small>
          </div>

          <div class="contact-item">
            <h4>🏢 Alamat</h4>
            <p>
              Desa Lam Lumpu, Kec Peukan Bada<br />
              Aceh Besar, Indonesia
            </p>
            <small>UMKM Local</small>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>

<script setup>
const reviews = [
  {
    name: 'M. Revanza Auqia Rasya',
    text: 'VPS sangat stabil, uptime bagus, dan supportnya cepat membantu.'
  },
  {
    name: 'Rizky Maulana',
    text: 'Harga terjangkau tapi performanya setara provider besar.'
  },
  {
    name: 'Khalisah Khairi',
    text: 'Deploy website dan aplikasi jadi super cepat dan mudah.'
  },
  {
    name: 'Bima Saputra',
    text: 'Support ramah, dijelasin dari nol sampai paham.'
  }
]
</script>

<style scoped>
.section-header {
  max-width: 720px;
  margin-bottom: 40px;
}

.grid {
  display: grid;
  gap: 24px;
}

.reviews {
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  margin-bottom: 60px;
}

.review-card {
  text-align: center;
}

.stars {
  font-size: 18px;
  margin-bottom: 10px;
}

.review-text {
  font-style: italic;
  margin-bottom: 12px;
}

.review-name {
  color: var(--primary);
}

.contact-box {
  background: linear-gradient(
    135deg,
    rgba(30, 58, 138, 0.15),
    rgba(11, 18, 32, 0.2)
  );
  padding: 40px;
  border-radius: 20px;
}

.contact-box h3 {
  margin-bottom: 10px;
}

.contact-box p {
  max-width: 700px;
  margin-bottom: 30px;
}

.contact-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 24px;
}

.contact-item h4 {
  margin-bottom: 6px;
}

.contact-item a {
  color: var(--secondary);
  text-decoration: none;
  font-weight: 600;
}

.contact-item a:hover {
  text-decoration: underline;
}

.contact-item small {
  color: var(--text-muted);
}
</style>
