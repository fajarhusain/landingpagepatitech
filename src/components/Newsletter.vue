<template>
  <section class="newsletter">
    <div class="container">
      <div class="newsletter-content">
        <div class="newsletter-text">
          <h2>Berlangganan Informasi</h2>
          <p>Dapatkan update terbaru seputar kegiatan, teknologi, dan layanan kami langsung ke email Anda.</p>
          <div class="newsletter-features">
            <div class="feature">
              <span class="check-icon">✓</span>
              <span>Insight mingguan dan tips teknologi</span>
            </div>
            <div class="feature">
              <span class="check-icon">✓</span>
              <span>Promo & penawaran eksklusif</span>
            </div>
            <div class="feature">
              <span class="check-icon">✓</span>
              <span>Akses awal ke layanan terbaru</span>
            </div>
          </div>
        </div>
        <div class="newsletter-form">
          <form @submit.prevent="handleSubmit" class="subscribe-form">
            <div class="form-group">
              <input
                v-model="email"
                type="email"
                placeholder="Masukkan alamat email Anda"
                required
                class="email-input"
                :class="{ 'error': emailError }"
              />
              <button type="submit" class="subscribe-btn" :disabled="isSubmitting">
                {{ isSubmitting ? 'Memproses...' : 'Berlangganan' }}
              </button>
            </div>
            <div v-if="emailError" class="error-message">{{ emailError }}</div>
            <div v-if="successMessage" class="success-message">{{ successMessage }}</div>
            <p class="privacy-text">
              Kami menghormati privasi Anda. Anda dapat berhenti berlangganan kapan saja.
            </p>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const email = ref('')
const emailError = ref('')
const successMessage = ref('')
const isSubmitting = ref(false)

const validateEmail = (email) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)

const handleSubmit = async () => {
  emailError.value = ''
  successMessage.value = ''

  if (!validateEmail(email.value)) {
    emailError.value = 'Masukkan alamat email yang valid'
    return
  }

  isSubmitting.value = true
  try {
    await new Promise(resolve => setTimeout(resolve, 1500))
    successMessage.value = 'Terima kasih! Silakan periksa email Anda untuk konfirmasi.'
    email.value = ''
  } catch (error) {
    emailError.value = 'Terjadi kesalahan. Silakan coba lagi.'
  } finally {
    isSubmitting.value = false
  }
}
</script>

<style scoped>
.newsletter {
  background: linear-gradient(135deg, #065f46 0%, #15803d 100%);
  color: white;
  padding: 90px 0;
  position: relative;
  overflow: hidden;
}

.newsletter::before {
  content: "";
  position: absolute;
  top: -60px;
  right: -60px;
  width: 200px;
  height: 200px;
  background: radial-gradient(circle, rgba(250, 204, 21, 0.25) 0%, transparent 70%);
  filter: blur(40px);
}

.newsletter-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.newsletter-text h2 {
  margin: 0 0 20px 0;
  font-size: 2.5rem;
  color: #facc15; /* emas */
}

.newsletter-text p {
  font-size: 1.1rem;
  margin-bottom: 30px;
  opacity: 0.9;
  line-height: 1.6;
}

.newsletter-features {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.feature {
  display: flex;
  align-items: center;
  gap: 10px;
  font-weight: 500;
}

.check-icon {
  color: #facc15;
  font-weight: bold;
  font-size: 1.2rem;
}

.subscribe-form {
  background: white;
  padding: 40px;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
}

.form-group {
  display: flex;
  margin-bottom: 15px;
}

.email-input {
  flex: 1;
  padding: 15px 20px;
  border: 2px solid #e1e5e9;
  border-radius: 8px 0 0 8px;
  font-size: 1rem;
  transition: border-color 0.3s;
}

.email-input:focus {
  outline: none;
  border-color: #15803d;
}

.email-input.error {
  border-color: #dc2626;
}

.subscribe-btn {
  padding: 15px 30px;
  background: #15803d;
  color: white;
  border: none;
  border-radius: 0 8px 8px 0;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s;
}

.subscribe-btn:hover:not(:disabled) {
  background: #166534;
}

.subscribe-btn:disabled {
  background: #6b7280;
  cursor: not-allowed;
}

.error-message {
  color: #dc2626;
  font-size: 0.9rem;
  margin-bottom: 10px;
}

.success-message {
  color: #15803d;
  font-weight: 600;
  font-size: 0.95rem;
  margin-bottom: 10px;
}

.privacy-text {
  font-size: 0.8rem;
  color: #6b7280;
  margin: 0;
  text-align: center;
}

@media (max-width: 768px) {
  .newsletter-content {
    grid-template-columns: 1fr;
    gap: 40px;
    text-align: center;
  }

  .newsletter-text h2 {
    font-size: 2rem;
  }

  .subscribe-form {
    padding: 30px 20px;
  }

  .form-group {
    flex-direction: column;
  }

  .email-input {
    border-radius: 8px;
    margin-bottom: 10px;
  }

  .subscribe-btn {
    border-radius: 8px;
  }
}
</style>
