<template>
  <header class="header">
    <div class="container">
      <div class="logo">
        <a href="#hero">
          <img src="/assets/patitech-logo.png" alt="PATITECH Logo" />
        </a>
      </div>
      <nav class="nav">
        <div class="hamburger" @click="toggleMenu" :class="{ active: isMenuOpen }">
          <span></span>
          <span></span>
          <span></span>
        </div>
        <ul :class="{ active: isMenuOpen }">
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
import { ref } from 'vue'

const isMenuOpen = ref(false)

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }
</script>

<style scoped>
/* Header putih + neon glow */
.header {
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 1000;
  background: #ffffff;
  box-shadow: 0 0 15px rgba(0, 191, 255, 0.15), 0 4px 20px rgba(0,0,0,0.05);
  border-bottom: 2px solid #00bfff; /* neon tipis */
  overflow: hidden;
  transition: all 0.3s ease;
}

/* Glow halus di belakang header */
.header::before {
  content:'';
  position:absolute;
  top:-50%; left:-50%;
  width:200%; height:200%;
  background: linear-gradient(45deg,#00fff7,#0077ff,#00bfff);
  background-size:400% 400%;
  animation: gradientMove 25s linear infinite;
  opacity:0.07;
  z-index:0;
}

/* Container */
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 25px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 90px;
  position: relative; /* agar konten di atas glow */
  z-index: 2;
}

/* Logo */
.logo img {
  height: 70px;
  transition: transform 0.3s ease, filter 0.3s ease;
}
.logo img:hover {
  transform: scale(1.1);
  filter: drop-shadow(0 0 12px #00bfff);
}

/* Navigation */
.nav ul {
  list-style: none;
  display: flex;
  margin: 0;
  padding: 0;
}
.nav li { margin-left: 30px; }
.nav a {
  text-decoration: none;
  color: #222;
  font-weight: 600;
  font-size: 16px;
  transition: all 0.3s ease;
}
.nav a:hover {
  color: #00bfff;
  text-shadow: 0 0 6px #00bfff;
}

/* Hamburger */
.hamburger {
  display: none;
  flex-direction: column;
  cursor: pointer;
  padding: 5px;
  z-index: 3;
}
.hamburger span {
  width: 26px;
  height: 3px;
  background: #222;
  margin: 3px 0;
  border-radius: 2px;
  transition: 0.3s;
}
.hamburger.active span:nth-child(1) { transform: rotate(-45deg) translate(-5px,6px); }
.hamburger.active span:nth-child(2) { opacity: 0; }
.hamburger.active span:nth-child(3) { transform: rotate(45deg) translate(-5px,-6px); }

/* Responsive */
@media (max-width: 768px) {
  .hamburger { display: flex; }
  .nav ul {
    position: fixed;
    top: 90px;
    left: -100%;
    width: 100%;
    height: calc(100vh - 90px);
    background: #ffffff;
    flex-direction: column;
    justify-content: flex-start;
    align-items: center;
    padding-top: 50px;
    transition: left 0.3s ease;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    z-index: 2;
  }
  .nav ul.active { left: 0; }
  .nav li { margin: 20px 0; }
  .nav a { font-size: 1.2rem; }
}

/* Animasi gradient */
@keyframes gradientMove{
  0%{background-position:0% 50%;}
  50%{background-position:100% 50%;}
  100%{background-position:0% 50%;}
}
</style>
