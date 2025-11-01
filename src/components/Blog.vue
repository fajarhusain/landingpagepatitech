<template>
  <section id="blog" class="blog">
    <div class="container">
      <h2>Artikel & Studi Kasus Terbaru</h2>
      <div class="blog-grid">
        <article class="blog-card" v-for="post in blogPosts" :key="post.id">
          <div class="blog-image">
            <img :src="post.image" :alt="post.title" loading="lazy" />
            <div class="blog-category">{{ post.category }}</div>
          </div>
          <div class="blog-content">
            <h3>{{ post.title }}</h3>
            <p class="blog-excerpt">{{ post.excerpt }}</p>
            <div class="blog-meta">
              <span class="date">{{ post.date }}</span>
              <span class="read-time">{{ post.readTime }} min baca</span>
            </div>
            <a :href="post.link" class="read-more">Baca Selengkapnya <i class="fas fa-arrow-right"></i></a>
          </div>
        </article>
      </div>
      <div class="blog-cta">
        <a href="#contact" class="btn-primary">Konsultasi Gratis</a>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const blogPosts = ref([
  {
    id: 1,
    title: 'Tren Cloud Computing 2024 yang Perlu Diperhatikan',
    category: 'Teknologi',
    image: 'https://images.unsplash.com/photo-1451187580459-43490279c0fa?w=400&h=250&fit=crop',
    excerpt: 'Pelajari tren terbaru cloud computing, mulai dari serverless hingga integrasi AI.',
    date: '15 Des 2024',
    readTime: 5,
    link: '#'
  },
  {
    id: 2,
    title: 'Studi Kasus: TechCorp Capai 1 Juta Pengguna',
    category: 'Studi Kasus',
    image: 'https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=400&h=250&fit=crop',
    excerpt: 'Bagaimana strategi migrasi cloud dan optimasi membantu pertumbuhan TechCorp secara besar-besaran.',
    date: '10 Des 2024',
    readTime: 8,
    link: '#'
  },
  {
    id: 3,
    title: 'Praktik Terbaik Keamanan Siber untuk Bisnis Modern',
    category: 'Keamanan',
    image: 'https://images.unsplash.com/photo-1563013544-824ae1b704d3?w=400&h=250&fit=crop',
    excerpt: 'Langkah-langkah penting untuk melindungi bisnis dari ancaman siber terbaru.',
    date: '5 Des 2024',
    readTime: 6,
    link: '#'
  },
])
</script>

<style scoped>
.blog {
  padding: 80px 0;
  background-color: #fefcf7;
}

.blog h2 {
  text-align: center;
  margin-bottom: 60px;
  color: #065f46; /* hijau NU */
}

.blog-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
  gap: 30px;
  margin-bottom: 50px;
}

.blog-card {
  background: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s, box-shadow 0.3s;
}

.blog-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.15);
}

.blog-image {
  position: relative;
  height: 200px;
  overflow: hidden;
}

.blog-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s;
}

.blog-card:hover .blog-image img {
  transform: scale(1.05);
}

.blog-category {
  position: absolute;
  top: 15px;
  left: 15px;
  background: #15803d; /* hijau NU */
  color: #facc15; /* emas */
  padding: 5px 10px;
  border-radius: 15px;
  font-size: 0.8rem;
  font-weight: 500;
}

.blog-content {
  padding: 25px;
}

.blog-content h3 {
  margin: 0 0 15px 0;
  color: #065f46;
  font-size: 1.2rem;
  line-height: 1.4;
}

.blog-excerpt {
  color: #4b5563;
  line-height: 1.6;
  margin-bottom: 15px;
}

.blog-meta {
  display: flex;
  justify-content: space-between;
  font-size: 0.9rem;
  color: #6b7280;
  margin-bottom: 15px;
}

.read-more {
  color: #15803d;
  text-decoration: none;
  font-weight: 500;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  transition: color 0.3s;
}

.read-more:hover {
  color: #065f46;
}

.blog-cta {
  text-align: center;
}

.btn-primary {
  background: #15803d;
  color: #facc15; /* emas */
  padding: 15px 30px;
  border: none;
  border-radius: 5px;
  font-size: 1.1rem;
  font-weight: 500;
  cursor: pointer;
  text-decoration: none;
  display: inline-block;
  transition: background 0.3s, color 0.3s;
}

.btn-primary:hover {
  background: #065f46;
  color: #fcd34d;
}

@media (max-width: 768px) {
  .blog-grid {
    grid-template-columns: 1fr;
  }

  .blog-content {
    padding: 20px;
  }
}
</style>
