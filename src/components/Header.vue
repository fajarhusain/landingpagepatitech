<template>
  <header :class="{ 'scrolled': isScrolled }" class="header">
    <div class="container">
      <div class="logo">
        <a href="#hero">
          <img src="/assets/patitech-logo.png" alt="PATITECH Logo" />
        </a>
      </div>
      <nav class="nav">
        <div class="hamburger" @click="toggleMenu" :class="{ 'active': isMenuOpen }">
          <span></span>
          <span></span>
          <span></span>
        </div>
        <ul :class="{ 'active': isMenuOpen }">
          <li><a href="#hero" @click="closeMenu">Beranda</a></li>
          <li><a href="#about" @click="closeMenu">Tentang Kami</a></li>
          <li><a href="#services" @click="closeMenu">Layanan</a></li>
          <li><a href="#projects" @click="closeMenu">Proyek</a></li>
          <li><a href="#team" @click="closeMenu">Tim</a></li>
          <li><a href="#contact" @click="closeMenu">Kontak</a></li>
        </ul>
      </nav>
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isMenuOpen = ref(false)
const isScrolled = ref(false)

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.header {
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 1000;
  transition: all 0.4s ease;
  background: rgba(2, 27, 45, 0.4); /* semi-transparan */
  backdrop-filter: blur(10px); /* blur futuristik */
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

/* Gradient Neon Animasi */
.header::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: linear-gradient(
    45deg,
    #00fff7,
    #0077ff,
    #00ff94,
    #00bfff,
    #ff00ff
  );
  background-size: 400% 400%;
  animation: gradientMove 20s linear infinite;
  opacity: 0.3;
  z-index: 0;
}

@keyframes gradientMove {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

/* Container tetap di atas */
.container {
  position: relative;
  z-index: 2;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 25px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 80px;
}

/* Logo */
.logo img {
  height: 80px; /* diperbesar */
  filter: drop-shadow(0 0 12px #00fff7);
  transition: transform 0.3s ease, filter 0.3s ease;
}
.logo img:hover {
  transform: scale(1.15) rotate(-2deg);
  filter: drop-shadow(0 0 18px #00fff7);
}

/* Nav */
.nav li a {
  color: #00f4ff;
  font-weight: 600;
  text-shadow: 0 0 4px #00f4ff;
  transition: all 0.3s ease;
}
.nav li a:hover {
  text-shadow: 0 0 8px #00f4ff;
}

/* Hamburger */
.hamburger span {
  background: #00f4ff;
}
.hamburger.active span:nth-child(1) { transform: rotate(-45deg) translate(-5px, 6px); }
.hamburger.active span:nth-child(2) { opacity: 0; }
.hamburger.active span:nth-child(3) { transform: rotate(45deg) translate(-5px, -6px); }


.nav ul {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  gap: 30px;
}

.nav li a {
  text-decoration: none;
  color: #00fff7;
  font-weight: 600;
  font-size: 16px;
  transition: all 0.3s ease;
  position: relative;
}

.nav li a::after {
  content:'';
  position:absolute;
  width:0%;
  height:2px;
  bottom:-5px;
  left:0;
  background:#00fff7;
  transition: 0.3s;
}

.nav li a:hover::after {
  width:100%;
}

@media (max-width: 768px) {
  .hamburger {
    display: flex;
  }

  .nav ul {
    position: fixed;
    top: 90px;
    left: -100%;
    width: 100%;
    height: calc(100vh - 90px);
    background: #021b2d;
    flex-direction: column;
    justify-content: flex-start;
    align-items: center;
    padding-top: 60px;
    transition: left 0.4s ease;
    box-shadow: 0 5px 15px rgba(0,0,0,0.3);
  }

  .nav ul.active {
    left: 0;
  }

  .nav li {
    margin: 25px 0;
  }

  .nav li a {
    font-size: 1.4rem;
    color: #00fff7;
  }
}
</style>
