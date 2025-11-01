<template>
  <section id="services" class="services">
    <div class="container">
      <h2>Layanan Kami</h2>
      <p class="subtitle">
        PATITECH menyediakan berbagai layanan teknologi informasi untuk mendukung transformasi digital, efisiensi operasional, dan inovasi bisnis Anda.
      </p>

      <div class="services-grid">
        <div class="service-card">
          <i class="fas fa-globe"></i>
          <h3>Pengembangan Website</h3>
          <p>Kami membangun website modern, cepat, dan responsif sesuai kebutuhan bisnis dan organisasi Anda.</p>
        </div>
        <div class="service-card">
          <i class="fas fa-mobile-alt"></i>
          <h3>Aplikasi Mobile</h3>
          <p>Mengembangkan aplikasi Android & iOS berbasis native maupun hybrid untuk kemudahan akses di mana saja.</p>
        </div>
        <div class="service-card">
          <i class="fas fa-lightbulb"></i>
          <h3>Konsultasi Teknologi</h3>
          <p>Dapatkan solusi dan strategi terbaik dalam pengembangan sistem serta transformasi digital.</p>
        </div>
        <div class="service-card">
          <i class="fas fa-headset"></i>
          <h3>Dukungan Teknis</h3>
          <p>Layanan support 24/7 untuk memastikan sistem Anda berjalan lancar tanpa gangguan.</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.services {
  padding: 100px 0;
  background: linear-gradient(135deg, #e3f2fd 0%, #bbdefb 100%);
}

.services h2 {
  text-align: center;
  font-size: 36px;
  margin-bottom: 15px;
  color: #0d47a1;
  font-weight: 700;
}

.subtitle {
  text-align: center;
  max-width: 700px;
  margin: 0 auto 60px;
  color: #1565c0;
  font-size: 1rem;
  line-height: 1.6;
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
}

.service-card {
  background-color: #ffffff;
  padding: 35px 25px;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 4px 10px rgba(33, 150, 243, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  border-top: 4px solid #42a5f5;
}

.service-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 8px 20px rgba(33, 150, 243, 0.2);
}

.service-card i {
  font-size: 2.5rem;
  color: #1976d2;
  margin-bottom: 20px;
  transition: color 0.3s;
}

.service-card:hover i {
  color: #0d47a1;
}

.service-card h3 {
  font-size: 22px;
  margin-bottom: 12px;
  color: #0d47a1;
}

.service-card p {
  color: #333;
  font-size: 0.95rem;
  line-height: 1.6;
}

@media (max-width: 768px) {
  .services h2 {
    font-size: 1.8rem;
  }

  .service-card {
    padding: 25px;
  }
}
</style>
