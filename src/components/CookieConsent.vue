<template>
  <transition name="fade">
    <div v-if="!accepted" class="cookie-consent" role="dialog" aria-labelledby="cookie-title" aria-describedby="cookie-description">
      <div class="cookie-content">
        <h4 id="cookie-title">Cookie Preferences</h4>
        <p id="cookie-description">
          We use cookies to enhance your browsing experience, serve personalized content, and analyze traffic.
          By clicking "Accept All", you consent to our use of cookies.
        </p>
        <div class="cookie-buttons">
          <button @click="acceptAll" class="btn-primary">Accept All</button>
          <button @click="acceptEssential" class="btn-secondary">Essential Only</button>
          <button @click="customize" class="btn-link">Customize</button>
        </div>
      </div>
    </div>
  </transition>
</template>

<script setup>
import { ref } from 'vue'

const accepted = ref(localStorage.getItem('cookie-consent') === 'accepted')

const acceptAll = () => {
  localStorage.setItem('cookie-consent', 'accepted')
  accepted.value = true
  initializeTracking()
}

const acceptEssential = () => {
  localStorage.setItem('cookie-consent', 'essential')
  accepted.value = true
}

const customize = () => {
  alert('Cookie customization coming soon!')
}

const initializeTracking = () => {
  if (typeof gtag !== 'undefined') {
    gtag('consent', 'update', { 'analytics_storage': 'granted' })
  }
}
</script>

<style scoped>
/* Fade transition */
.fade-enter-active, .fade-leave-active { transition: opacity 0.5s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }

/* Container */
.cookie-consent {
  position: fixed;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
  max-width: 600px;
  background: white;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.15);
  padding: 25px 30px;
  z-index: 10000;
  font-family: 'Inter', sans-serif;
  color: #333;
}

/* Content */
.cookie-content h4 {
  margin: 0 0 10px 0;
  font-size: 1.3rem;
  font-weight: 600;
}
.cookie-content p {
  margin: 0 0 20px 0;
  font-size: 0.95rem;
  line-height: 1.5;
  color: #555;
}

/* Buttons */
.cookie-buttons {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}
.btn-primary {
  background: #2563eb;
  color: white;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: 500;
  border: none;
  cursor: pointer;
  transition: background 0.3s;
}
.btn-primary:hover { background: #1d4ed8; }

.btn-secondary {
  background: #6b7280;
  color: white;
  padding: 10px 20px;
  border-radius: 8px;
  border: none;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.3s;
}
.btn-secondary:hover { background: #4b5563; }

.btn-link {
  background: transparent;
  color: #2563eb;
  border: none;
  font-weight: 500;
  cursor: pointer;
  text-decoration: underline;
}
.btn-link:hover { color: #1d4ed8; }

/* Mobile */
@media (max-width: 768px) {
  .cookie-consent { width: 90%; padding: 20px; }
  .cookie-buttons { flex-direction: column; }
}
</style>
