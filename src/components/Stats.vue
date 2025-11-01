<template>
  <section class="stats">
    <div class="container">
      <div class="stats-grid">
        <div class="stat-item" v-for="(item, index) in stats" :key="index">
          <div class="stat-number" :data-target="item.target">0</div>
          <div class="stat-label">{{ item.label }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { onMounted, ref } from 'vue'

const stats = ref([
  { target: 500, label: 'Proyek Selesai' },
  { target: 98, label: 'Kepuasan Klien (%)' },
  { target: 50, label: 'Anggota Tim' },
  { target: 24, label: 'Jam Dukungan' }
])

onMounted(() => {
  const observerOptions = {
    threshold: 0.5,
    rootMargin: '0px 0px -50px 0px'
  }

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        animateCounter(entry.target)
        observer.unobserve(entry.target)
      }
    })
  }, observerOptions)

  const statNumbers = document.querySelectorAll('.stat-number')
  statNumbers.forEach(number => observer.observe(number))

  function animateCounter(element) {
    const target = parseInt(element.getAttribute('data-target'))
    const duration = 2000 // 2 detik
    const step = target / (duration / 16)
    let current = 0

    const timer = setInterval(() => {
      current += step
      if (current >= target) {
        element.textContent = target + (element.nextElementSibling.textContent.includes('%') ? '%' : '+')
        clearInterval(timer)
      } else {
        element.textContent = Math.floor(current) + (element.nextElementSibling.textContent.includes('%') ? '%' : '+')
      }
    }, 16)
  }
})
</script>

<style scoped>
.stats {
  background: linear-gradient(135deg, #065f46 0%, #15803d 100%);
  color: white;
  padding: 100px 0;
  position: relative;
  overflow: hidden;
}

/* Aksen latar belakang bercahaya */
.stats::before {
  content: "";
  position: absolute;
  top: -50px;
  left: -50px;
  width: 200px;
  height: 200px;
  background: radial-gradient(circle, rgba(255, 215, 0, 0.3) 0%, transparent 70%);
  filter: blur(40px);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 40px;
  text-align: center;
}

.stat-item {
  padding: 25px;
  background-color: rgba(255, 255, 255, 0.08);
  border-radius: 16px;
  border: 1px solid rgba(255, 255, 255, 0.2);
  transition: all 0.4s ease;
}

.stat-item:hover {
  transform: translateY(-8px);
  background-color: rgba(255, 255, 255, 0.15);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
}

.stat-number {
  font-size: 3rem;
  font-weight: 800;
  margin-bottom: 10px;
  color: #facc15; /* warna emas */
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
}

.stat-label {
  font-size: 1.1rem;
  opacity: 0.9;
  letter-spacing: 0.5px;
  font-family: 'Poppins', sans-serif;
}

@media (max-width: 768px) {
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 25px;
  }

  .stat-number {
    font-size: 2.3rem;
  }
}
</style>
