<template>
  <section id="faq" class="faq">
    <div class="container">
      <h2>FAQ - Pertanyaan Umum</h2>
      <div class="faq-list">
        <div class="faq-item" v-for="(faq, index) in faqs" :key="index">
          <div class="faq-question" @click="toggleFAQ(index)">
            <h3>{{ faq.question }}</h3>
            <span class="faq-icon" :class="{ 'active': activeIndex === index }">+</span>
          </div>
          <div class="faq-answer" :class="{ 'active': activeIndex === index }">
            <p>{{ faq.answer }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const activeIndex = ref(null)

const faqs = ref([
  {
    question: "Layanan apa saja yang disediakan PATITECH.ID?",
    answer: "Kami menyediakan solusi digital lengkap, termasuk pengembangan web, mobile app, layanan cloud, digital marketing, dan konsultasi TI. Semua solusi dirancang sesuai kebutuhan bisnis Anda."
  },
  {
    question: "Berapa lama rata-rata waktu pengerjaan proyek?",
    answer: "Waktu pengerjaan bergantung pada kompleksitas. Website sederhana 2–4 minggu, aplikasi kompleks 3–6 bulan. Timeline rinci diberikan saat konsultasi awal."
  },
  {
    question: "Apakah ada dukungan setelah proyek selesai?",
    answer: "Ya, kami menyediakan dukungan teknis 24/7 dan paket maintenance agar solusi tetap aman, terupdate, dan optimal setelah pengembangan."
  },
  {
    question: "Bagaimana proses pengembangan proyek?",
    answer: "Kami menggunakan metodologi agile dengan milestone: Discovery & Planning, Design, Development, Testing, Deployment, dan Ongoing Support. Komunikasi transparan selama proses berlangsung."
  },
  {
    question: "Bagaimana cara memastikan kualitas proyek?",
    answer: "Kualitas menjadi prioritas utama. Kami melakukan pengujian, review kode, dan mengikuti praktik terbaik industri. Setiap proyek melewati beberapa fase quality assurance sebelum diserahkan."
  },
  {
    question: "Apakah bisa menyesuaikan dengan sistem yang sudah ada?",
    answer: "Tentu. Kami ahli dalam integrasi sistem dan dapat menyesuaikan solusi dengan infrastruktur, database, dan layanan pihak ketiga yang ada."
  }
])

const toggleFAQ = (index) => {
  activeIndex.value = activeIndex.value === index ? null : index
}
</script>

<style scoped>
.faq {
  background-color: #fefcf7;
  padding: 80px 0;
}

.faq h2 {
  text-align: center;
  margin-bottom: 60px;
  color: #065f46; /* hijau NU */
}

.faq-list {
  max-width: 800px;
  margin: 0 auto;
}

.faq-item {
  background: white;
  margin-bottom: 15px;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.faq-question {
  padding: 25px 30px;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: background-color 0.3s;
}

.faq-question:hover {
  background-color: #f0fdf4;
}

.faq-question h3 {
  margin: 0;
  font-size: 1.1rem;
  color: #065f46; /* hijau NU */
}

.faq-icon {
  font-size: 1.5rem;
  font-weight: bold;
  color: #15803d; /* hijau aksen */
  transition: transform 0.3s;
}

.faq-icon.active {
  transform: rotate(45deg);
  color: #facc15; /* emas */
}

.faq-answer {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease;
  background-color: #f0fdf4;
}

.faq-answer.active {
  max-height: 200px;
}

.faq-answer p {
  margin: 0;
  padding: 0 30px 25px 30px;
  color: #4b5563;
  line-height: 1.6;
}

@media (max-width: 768px) {
  .faq-question {
    padding: 20px;
  }

  .faq-answer p {
    padding: 0 20px 20px 20px;
  }
}
</style>
