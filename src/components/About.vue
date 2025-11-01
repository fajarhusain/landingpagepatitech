<template>
  <section id="about" class="about">
    <div class="container">
      <h2>Tentang Kami</h2>
      <div class="about-content">
        <div class="about-text">
          <p>Kami adalah perusahaan yang berkomitmen memberikan solusi digital inovatif untuk membantu bisnis tumbuh dan berkembang. Dengan pengalaman bertahun-tahun, kami menghadirkan layanan berkualitas tinggi dan berorientasi pada hasil.</p>
          <p>Tim kami terdiri dari profesional berpengalaman yang selalu mengikuti perkembangan teknologi terbaru. Kami percaya bahwa kolaborasi dan inovasi adalah kunci untuk menciptakan nilai yang berkelanjutan bagi klien kami.</p>
        </div>
        <div class="about-image">
          <img src="https://images.unsplash.com/photo-1522205408450-add114ad53fe?auto=format&fit=crop&w=1170&q=80" alt="Tim profesional bekerja bersama" class="about-img">
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about {
  padding: 100px 0;
  background: linear-gradient(135deg, #e3f2fd 0%, #bbdefb 100%);
}

.about h2 {
  text-align: center;
  font-size: 36px;
  margin-bottom: 60px;
  color: #0d47a1;
  position: relative;
  font-weight: 700;
}

.about h2::after {
  content: '';
  display: block;
  width: 80px;
  height: 4px;
  background-color: #1976d2;
  margin: 12px auto 0;
  border-radius: 2px;
}

.about-content {
  display: flex;
  align-items: center;
  gap: 60px;
}

.about-text p {
  font-size: 18px;
  line-height: 1.8;
  color: #0d47a1;
  margin-bottom: 20px;
}

.about-img {
  width: 100%;
  max-width: 420px;
  height: auto;
  border-radius: 12px;
  box-shadow: 0 6px 16px rgba(33, 150, 243, 0.3);
  border: 4px solid #2196f3;
}

@media (max-width: 768px) {
  .about-content {
    flex-direction: column;
    text-align: center;
  }

  .about-img {
    max-width: 100%;
  }
}
</style>
