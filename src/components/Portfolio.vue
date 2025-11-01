<template>
  <section id="portfolio" class="portfolio">
    <div class="container">
      <h2>Portofolio Kami</h2>
      <p class="subtitle">
        Berikut beberapa proyek unggulan PATITECH dalam pengembangan sistem informasi, aplikasi, dan solusi digital.
      </p>

      <div class="filter-buttons">
        <button
          v-for="category in categories"
          :key="category"
          @click="setActiveCategory(category)"
          :class="{ 'active': activeCategory === category }"
          class="filter-btn"
        >
          {{ category }}
        </button>
      </div>

      <div class="portfolio-grid">
        <div
          v-for="project in filteredProjects"
          :key="project.id"
          class="portfolio-item"
          @click="openModal(project)"
        >
          <div class="portfolio-image">
            <img :src="project.image" :alt="project.title" />
            <div class="portfolio-overlay">
              <div class="overlay-content">
                <h3>{{ project.title }}</h3>
                <p>{{ project.category }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Modal -->
      <div v-if="selectedProject" class="modal" @click="closeModal">
        <div class="modal-content" @click.stop>
          <span class="close" @click="closeModal">&times;</span>
          <div class="modal-body">
            <img :src="selectedProject.image" :alt="selectedProject.title" class="modal-image" />
            <div class="modal-details">
              <h3>{{ selectedProject.title }}</h3>
              <p class="project-category">{{ selectedProject.category }}</p>
              <p class="project-description">{{ selectedProject.description }}</p>
              <div class="project-tech">
                <strong>Teknologi:</strong> {{ selectedProject.technologies.join(', ') }}
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

const activeCategory = ref('All')
const selectedProject = ref(null)

const categories = ['All', 'Web Development', 'Mobile Apps', 'E-commerce', 'Cloud Solutions']

const projects = ref([
  {
    id: 1,
    title: 'E-commerce Platform',
    category: 'E-commerce',
    image: 'https://images.unsplash.com/photo-1563013544-824ae1b704d3?w=400&h=300&fit=crop',
    description: 'Platform e-commerce dengan sistem manajemen stok, pembayaran digital, dan dashboard analitik.',
    technologies: ['Vue.js', 'Node.js', 'MongoDB', 'Stripe API']
  },
  {
    id: 2,
    title: 'Healthcare Management System',
    category: 'Web Development',
    image: 'https://images.unsplash.com/photo-1559757148-5c350d0d3c56?w=400&h=300&fit=crop',
    description: 'Sistem informasi klinik untuk mengelola data pasien, jadwal, dan layanan telemedisin.',
    technologies: ['React', 'Python', 'PostgreSQL', 'WebRTC']
  },
  {
    id: 3,
    title: 'Fitness Tracking App',
    category: 'Mobile Apps',
    image: 'https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=400&h=300&fit=crop',
    description: 'Aplikasi fitness lintas platform dengan fitur pelacakan latihan dan komunitas sosial.',
    technologies: ['React Native', 'Firebase', 'Node.js']
  },
  {
    id: 4,
    title: 'Financial Dashboard',
    category: 'Web Development',
    image: 'https://images.unsplash.com/photo-1611974789855-9c2a0a7236a3?w=400&h=300&fit=crop',
    description: 'Dashboard keuangan real-time dengan data pasar, analitik, dan laporan otomatis.',
    technologies: ['Vue.js', 'D3.js', 'Python']
  },
  {
    id: 5,
    title: 'Cloud Migration Service',
    category: 'Cloud Solutions',
    image: 'https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=400&h=300&fit=crop',
    description: 'Solusi migrasi cloud lengkap dengan deployment otomatis dan monitoring performa.',
    technologies: ['AWS', 'Docker', 'Kubernetes', 'Terraform']
  }
])

const filteredProjects = computed(() => {
  if (activeCategory.value === 'All') return projects.value
  return projects.value.filter(project => project.category === activeCategory.value)
})

const setActiveCategory = (category) => {
  activeCategory.value = category
}

const openModal = (project) => {
  selectedProject.value = project
}

const closeModal = () => {
  selectedProject.value = null
}
</script>

<style scoped>
.portfolio {
  padding: 100px 0;
  background: linear-gradient(135deg, #e3f2fd 0%, #bbdefb 100%);
}

.portfolio h2 {
  text-align: center;
  margin-bottom: 10px;
  color: #0d47a1;
  font-size: 2.2rem;
  font-weight: 700;
}

.subtitle {
  text-align: center;
  max-width: 700px;
  margin: 0 auto 50px;
  color: #1565c0;
  font-size: 1rem;
  line-height: 1.6;
}

.filter-buttons {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 50px;
}

.filter-btn {
  padding: 10px 24px;
  border: 2px solid #1e88e5;
  background: transparent;
  color: #1e88e5;
  border-radius: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-weight: 500;
}

.filter-btn:hover,
.filter-btn.active {
  background: #1e88e5;
  color: white;
  box-shadow: 0 4px 10px rgba(30, 136, 229, 0.3);
}

.portfolio-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 25px;
}

.portfolio-item {
  cursor: pointer;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(13, 71, 161, 0.15);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.portfolio-item:hover {
  transform: translateY(-6px);
  box-shadow: 0 8px 20px rgba(13, 71, 161, 0.25);
}

.portfolio-image {
  position: relative;
  height: 230px;
  overflow: hidden;
}

.portfolio-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.portfolio-item:hover .portfolio-image img {
  transform: scale(1.1);
}

.portfolio-overlay {
  position: absolute;
  inset: 0;
  background: rgba(30, 136, 229, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.portfolio-item:hover .portfolio-overlay {
  opacity: 1;
}

.overlay-content {
  text-align: center;
  color: white;
}

.overlay-content h3 {
  margin: 0 0 5px 0;
  font-size: 1.1rem;
}

.overlay-content p {
  margin: 0;
  font-size: 0.9rem;
}

/* Modal */
.modal {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.85);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 999;
}

.modal-content {
  background: #fff;
  border-radius: 12px;
  max-width: 800px;
  width: 90%;
  overflow: hidden;
  animation: fadeIn 0.3s ease;
  position: relative;
}

.close {
  position: absolute;
  top: 10px;
  right: 18px;
  font-size: 28px;
  color: #0d47a1;
  cursor: pointer;
  transition: color 0.2s;
}

.close:hover {
  color: #1565c0;
}

.modal-image {
  width: 100%;
  height: 300px;
  object-fit: cover;
}

.modal-details {
  padding: 30px;
}

.modal-details h3 {
  color: #0d47a1;
  margin-bottom: 8px;
}

.project-category {
  color: #1565c0;
  font-weight: 500;
  margin-bottom: 10px;
}

.project-description {
  color: #444;
  margin-bottom: 15px;
}

.project-tech {
  color: #222;
  font-size: 0.95rem;
}

@keyframes fadeIn {
  from { opacity: 0; transform: scale(0.95); }
  to { opacity: 1; transform: scale(1); }
}

@media (max-width: 768px) {
  .portfolio-grid {
    grid-template-columns: 1fr;
  }

  .modal-details {
    padding: 20px;
  }
}
</style>
