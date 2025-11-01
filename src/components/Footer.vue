<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-content">
        <!-- Brand -->
        <div class="footer-section brand">
          <img src="/assets/patitech-logo.png" alt="PATITECH Logo" class="footer-logo" />
          <h3>PATITECH SOLUTION</h3>
          <p>Innovating technology solutions for your business and community needs.</p>
        </div>

        <!-- Quick Links -->
        <div class="footer-section links">
          <h3>Quick Links</h3>
          <ul>
            <li><a href="#hero">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#services">Services</a></li>
            <li><a href="#blog">Blog</a></li>
            <li><a href="#contact">Contact</a></li>
          </ul>
        </div>

        <!-- Social -->
        <div class="footer-section social">
          <h3>Follow Us</h3>
          <div class="social-links">
            <a href="#" class="social-link"><i class="fab fa-facebook-f"></i></a>
            <a href="#" class="social-link"><i class="fab fa-twitter"></i></a>
            <a href="#" class="social-link"><i class="fab fa-linkedin-in"></i></a>
            <a href="#" class="social-link"><i class="fab fa-instagram"></i></a>
          </div>
        </div>
      </div>

      <!-- Bottom -->
      <div class="footer-bottom">
        <p>&copy; 2025 PATITECH SOLUTION. All rights reserved.</p>
        <p>Mangunrekso, Tambakromo, Pati | Email: fajarhusain@patitech.id | Phone: 0852-5555-9216</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: linear-gradient(135deg, #111827, #1f2937); /* dark gradient */
  color: #e5e7eb;
  padding: 60px 0 30px;
  font-family: 'Inter', sans-serif;
  position: relative;
  overflow: hidden;
}

.footer::before {
  content: "";
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle at center, rgba(34,197,94,0.15), transparent 70%);
  animation: rotateGradient 20s linear infinite;
  z-index: 0;
}

@keyframes rotateGradient {
  0% { transform: rotate(0deg);}
  100% { transform: rotate(360deg);}
}

.footer-content {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 40px;
  position: relative;
  z-index: 1;
}

.footer-section {
  flex: 1;
  opacity: 0;
  transform: translateY(20px);
  animation: fadeInUp 1s forwards;
}

.footer-section.brand {
  animation-delay: 0.2s;
}
.footer-section.links {
  animation-delay: 0.4s;
}
.footer-section.social {
  animation-delay: 0.6s;
}

@keyframes fadeInUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.footer-logo {
  height: 60px;
  margin-bottom: 15px;
  transition: transform 0.3s;
}
.footer-logo:hover {
  transform: scale(1.05);
}

.footer h3 {
  font-size: 18px;
  margin-bottom: 15px;
  color: #f9fafb;
}

.footer p {
  color: #d1d5db;
  line-height: 1.6;
  font-size: 0.95rem;
}

.footer-section ul {
  list-style: none;
  padding: 0;
}

.footer-section li {
  margin-bottom: 10px;
}

.footer-section a {
  color: #d1d5db;
  text-decoration: none;
  transition: all 0.3s;
}

.footer-section a:hover {
  color: #22c55e;
  transform: translateX(5px);
}

.social-links {
  display: flex;
  gap: 15px;
}

.social-link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  background: #374151;
  border-radius: 50%;
  color: #d1d5db;
  transition: all 0.3s;
  font-size: 0.9rem;
}

.social-link:hover {
  background: #22c55e;
  color: white;
  transform: translateY(-4px) scale(1.1);
}

.footer-bottom {
  border-top: 1px solid #4b5563;
  padding-top: 20px;
  text-align: center;
  color: #9ca3af;
  font-size: 0.85rem;
  line-height: 1.5;
  position: relative;
  z-index: 1;
}

@media (max-width: 768px) {
  .footer-content {
    flex-direction: column;
    align-items: center;
    text-align: center;
  }
  .footer-section {
    margin-bottom: 25px;
  }
}
</style>
