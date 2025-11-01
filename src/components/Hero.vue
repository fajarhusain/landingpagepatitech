<template>
  <section id="hero" class="hero">
    <div class="container hero-inner">
      <!-- Hero Text -->
      <div class="hero-text">
        <h1>Inovasi Teknologi untuk Masa Depan Anda</h1>
        <p>
          PATITECH menghadirkan solusi digital canggih untuk membantu bisnis, UMKM,
          dan lembaga berkembang lebih cepat di era digital — dari website, aplikasi,
          cloud, hingga keamanan TI.
        </p>
        <a href="#contact" class="btn-primary">Konsultasi Gratis</a>
      </div>

      <!-- Hero Logo -->
      <div class="hero-visual">
        <div class="logo-wrapper">
          <img src="/assets/patitech-logo.png" alt="Logo PATITECH" />
        </div>
      </div>
    </div>

    <!-- Particles -->
    <canvas id="heroCanvas"></canvas>
  </section>
</template>

<script setup>
import { onMounted } from 'vue';

onMounted(() => {
  const canvas = document.getElementById('heroCanvas');
  const ctx = canvas.getContext('2d');
  let particlesArray = [];
  const mouse = { x: null, y: null };

  const setCanvasSize = () => {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
  }

  setCanvasSize();
  window.addEventListener('resize', setCanvasSize);
  window.addEventListener('mousemove', (event) => {
    mouse.x = event.x;
    mouse.y = event.y;
  });

  class Particle {
    constructor(x, y, size, speedX, speedY) {
      this.x = x;
      this.y = y;
      this.size = size;
      this.speedX = speedX;
      this.speedY = speedY;
    }
    update() {
      this.x += this.speedX;
      this.y += this.speedY;
      if(this.x < 0 || this.x > canvas.width) this.speedX *= -1;
      if(this.y < 0 || this.y > canvas.height) this.speedY *= -1;
    }
    draw() {
      ctx.fillStyle = 'rgba(0, 255, 255, 0.6)';
      ctx.shadowColor = '#00fff7';
      ctx.shadowBlur = 8;
      ctx.beginPath();
      ctx.arc(this.x, this.y, this.size, 0, Math.PI*2);
      ctx.fill();
    }
  }

  function init() {
    particlesArray = [];
    const particleCount = window.innerWidth < 768 ? 50 : 100; // ringan di mobile
    for(let i=0; i<particleCount; i++){
      const size = Math.random()*3 + 1;
      const x = Math.random()*canvas.width;
      const y = Math.random()*canvas.height;
      const speedX = (Math.random()-0.5)*1.2;
      const speedY = (Math.random()-0.5)*1.2;
      particlesArray.push(new Particle(x,y,size,speedX,speedY));
    }
  }

  function connect() {
    for(let a=0; a<particlesArray.length; a++){
      for(let b=a; b<particlesArray.length; b++){
        let dx = particlesArray[a].x - particlesArray[b].x;
        let dy = particlesArray[a].y - particlesArray[b].y;
        let distance = Math.sqrt(dx*dx + dy*dy);
        if(distance < 120){
          ctx.strokeStyle = 'rgba(0,255,255,'+ (1-distance/120) +')';
          ctx.lineWidth = 1;
          ctx.beginPath();
          ctx.moveTo(particlesArray[a].x, particlesArray[a].y);
          ctx.lineTo(particlesArray[b].x, particlesArray[b].y);
          ctx.stroke();
        }
      }
    }
  }

  function animate() {
    ctx.clearRect(0,0,canvas.width,canvas.height);
    particlesArray.forEach(p => { p.update(); p.draw(); });
    connect();
    requestAnimationFrame(animate);
  }

  init();
  animate();
});
</script>

<style scoped>
.hero {
  position: relative;
  height: 100vh;
  color: white;
  overflow: hidden;
  clip-path: polygon(0 0, 100% 0, 100% 100%, 0% 85%);
  background: #021b2d;
}

.hero::before {
  content:'';
  position:absolute; top:0; left:0; right:0; bottom:0;
  background: linear-gradient(270deg,#021b2d,#0077ff,#00bfff,#021b2d);
  background-size: 800% 800%;
  animation: gradientMove 25s ease infinite;
  filter: blur(60px);
  z-index:0;
  opacity:0.6;
}

.container {
  max-width: 1200px;
  margin:0 auto;
  display:flex;
  align-items:center;
  gap:40px;
  flex-wrap:wrap;
  position:relative;
  z-index:2;
  height: 100%;
}

.hero-text {
  flex:1 1 500px;
}

.hero-text h1 {
  font-size:3rem;
  font-weight:800;
  line-height:1.2;
  margin-bottom:20px;
  text-transform:uppercase;
  text-shadow:0 0 8px #00fff7,0 0 16px #00fff7;
  animation: glowText 2s ease-in-out infinite alternate;
}

.hero-text p {
  font-size:1.2rem;
  margin-bottom:30px;
  opacity:0.9;
  text-shadow:0 0 5px #00fff7;
}

.btn-primary {
  display:inline-block;
  background-color:white;
  color:#0077ff;
  padding:15px 35px;
  font-size:1rem;
  font-weight:bold;
  border-radius:8px;
  text-decoration:none;
  transition:all 0.3s ease;
  box-shadow:0 0 15px #00fff7,0 0 30px #00fff7;
}

.btn-primary:hover {
  transform:translateY(-3px) scale(1.05);
  box-shadow:0 0 25px #00fff7,0 0 50px #00fff7;
}

.hero-visual {
  flex:1 1 400px;
  text-align:center;
}

.logo-wrapper {
  display:inline-block;
  padding:20px;
  background:#ffffff;
  border-radius:20px;
  box-shadow:0 0 25px #00bfff,0 0 50px #00fff7;
  animation: floatLogo 6s ease-in-out infinite;
}

.logo-wrapper img{
  width:100%;
  max-width:300px;
  height:auto;
  display:block;
}

#heroCanvas {
  position:absolute;
  top:0;
  left:0;
  width:100%;
  height:100%;
  z-index:1;
  pointer-events:none;
}

@keyframes glowText{
  0%{text-shadow:0 0 5px #00fff7,0 0 10px #00fff7;}
  50%{text-shadow:0 0 20px #00fff7,0 0 30px #00fff7;}
  100%{text-shadow:0 0 10px #00fff7,0 0 20px #00fff7;}
}

@keyframes floatLogo{
  0%{transform:translateY(0);}
  50%{transform:translateY(-15px);}
  100%{transform:translateY(0);}
}

@keyframes gradientMove{
  0%{background-position:0% 50%;}
  50%{background-position:100% 50%;}
  100%{background-position:0% 50%;}
}

/* MOBILE RESPONSIVE */
@media(max-width:768px){
  .container{
    flex-direction: column-reverse;
    text-align: center;
    padding: 20px;
    gap: 20px;
    height: auto;
  }

  .hero-text h1{
    font-size: 1.8rem;
    line-height: 1.3;
  }

  .hero-text p{
    font-size: 1rem;
    margin-bottom: 20px;
  }

  .btn-primary{
    width: 100%;
    padding: 12px;
    font-size: 0.95rem;
  }

  .hero-visual{
    flex:1 1 auto;
    text-align: center;
  }

  .logo-wrapper img{
    max-width: 180px;
  }

  #heroCanvas{
    height: 100vh;
  }
}
</style>
