<template>
  <section id="testimonials" class="testimonials">
    <div class="container">
      <h2>Apa Kata Klien Kami</h2>
      <div class="testimonials-grid">
        <div class="testimonial-card" v-for="(item, i) in testimonials" :key="i">
          <div class="testimonial-content">
            <p>"{{ item.text }}"</p>
          </div>
          <div class="testimonial-author">
            <img :src="item.image" alt="Client" class="author-image" />
            <div class="author-info">
              <h4>{{ item.name }}</h4>
              <p>{{ item.position }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const testimonials = [
  {
    text: "PATITECH membantu digitalisasi layanan kami dengan sistem yang efisien dan mudah digunakan.",
    image: "https://joyokusumo.sch.id/wp-content/uploads/2023/11/k-afandi.jpeg",
    name: "MOKH. AFANDI",
    position: "Ketua Yayasan Joyo Kusumo"
  },
  {
    text: "Layanan PATITECH cepat, profesional, dan hasilnya sangat memuaskan. Kami kini lebih siap menghadapi era digital.",
    image: "https://mtsn2makassar.patitech.id/wp-content/uploads/2025/10/aset-web-mtsn2makassar-9.png",
    name: "Kamaluddin, S.Ag",
    position: "Kepala MTsN 2 Makassar"
  },
  {
    text: "Kolaborasi dengan PATITECH memberikan dampak besar terhadap produktivitas tim kami.",
    image: "https://images.murianews.com/data/2024/06/image-20240624062223.jpg",
    name: "KH Yusuf Hasyim, Lc",
    position: "Ketua PCNU Pati"
  }
];
</script>

<style scoped>
.testimonials {
  background: linear-gradient(135deg, #e6f0ff, #ffffff);
  padding: 80px 0;
}

.testimonials h2 {
  text-align: center;
  margin-bottom: 60px;
  color: #004aad;
  font-size: 2rem;
  font-weight: 700;
}

.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 30px;
}

.testimonial-card {
  background: white;
  border-left: 5px solid #007bff;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 5px 15px rgba(0, 75, 160, 0.1);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.testimonial-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 25px rgba(0, 75, 160, 0.2);
}

.testimonial-content p {
  font-style: italic;
  color: #333;
  margin-bottom: 20px;
  font-size: 1.1rem;
  line-height: 1.7;
}

.testimonial-author {
  display: flex;
  align-items: center;
}

.author-image {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  border: 3px solid #007bff;
  margin-right: 15px;
  object-fit: cover;
}

.author-info h4 {
  margin: 0;
  color: #004aad;
  font-size: 1.1rem;
  font-weight: 600;
}

.author-info p {
  margin: 0;
  color: #666;
  font-size: 0.9rem;
}

@media (max-width: 768px) {
  .testimonials-grid {
    grid-template-columns: 1fr;
  }

  .testimonial-card {
    padding: 20px;
  }
}
</style>
