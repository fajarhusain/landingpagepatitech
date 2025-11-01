<template>
  <section id="contact" class="contact">
    <div class="container">
      <h2>Hubungi Kami</h2>

      <div class="contact-wrapper">
        <!-- FORM -->
        <div class="form-card">
          <h3>Kirimi Kami Pesan</h3>
          <form @submit.prevent="handleSubmit" class="contact-form">
            <div class="form-group">
              <input v-model="form.name" type="text" placeholder="Nama Anda *" :class="{ 'error': errors.name }" required>
              <span v-if="errors.name" class="error-text">{{ errors.name }}</span>
            </div>
            <div class="form-group">
              <input v-model="form.email" type="email" placeholder="Email Anda *" :class="{ 'error': errors.email }" required>
              <span v-if="errors.email" class="error-text">{{ errors.email }}</span>
            </div>
            <div class="form-group">
              <input v-model="form.subject" type="text" placeholder="Subjek *" :class="{ 'error': errors.subject }" required>
              <span v-if="errors.subject" class="error-text">{{ errors.subject }}</span>
            </div>
            <div class="form-group">
              <textarea v-model="form.message" placeholder="Pesan Anda *" rows="5" :class="{ 'error': errors.message }" required></textarea>
              <span v-if="errors.message" class="error-text">{{ errors.message }}</span>
            </div>
            <button type="submit" :disabled="isSubmitting">
              {{ isSubmitting ? 'Mengirim...' : 'Kirim Pesan' }}
            </button>
            <div v-if="successMessage" class="success-message">{{ successMessage }}</div>
          </form>
        </div>

        <!-- INFO + MAP -->
        <div class="info-map-card">
          <div class="info-section">
            <h3>Informasi Kontak</h3>
            <p><strong>Alamat:</strong> Mangunrekso, Tambakromo, Pati</p>
            <p>
              <strong>Telepon:</strong>
              <a :href="whatsappLink" target="_blank">0852-5555-9216</a>
            </p>
            <p>
              <strong>Email:</strong>
              <a href="mailto:fajarhusain@patitech.id">fajarhusain@patitech.id</a>
            </p>
            <button class="btn-whatsapp" @click="openWhatsapp">
              <i class="fab fa-whatsapp"></i> Chat via WhatsApp
            </button>
          </div>
          <div class="map-container">
            <iframe
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3961.0867772822485!2d111.02181320000001!3d-6.8802071!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2e70cb0061ea28dd%3A0xca591455925e5fef!2sPATITECH%20ACADEMY!5e0!3m2!1sid!2sid!4v1761986084048!5m2!1sid!2sid"
              allowfullscreen=""
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({ name:'', email:'', subject:'', message:'' })
const errors = ref({})
const isSubmitting = ref(false)
const successMessage = ref('')

const whatsappNumber = '+6285255559216'
const whatsappLink = `https://wa.me/${whatsappNumber.replace(/\D/g,'')}?text=Halo%20PATITECH`

const validateForm = () => {
  errors.value = {}
  if (!form.value.name.trim()) errors.value.name = 'Nama wajib diisi'
  if (!form.value.email.trim()) errors.value.email = 'Email wajib diisi'
  else if (!/\S+@\S+\.\S+/.test(form.value.email)) errors.value.email = 'Masukkan email valid'
  if (!form.value.subject.trim()) errors.value.subject = 'Subjek wajib diisi'
  if (!form.value.message.trim()) errors.value.message = 'Pesan wajib diisi'
  return Object.keys(errors.value).length === 0
}

const handleSubmit = async () => {
  if (!validateForm()) return
  isSubmitting.value = true
  successMessage.value = ''
  try {
    await new Promise(r=>setTimeout(r,2000))
    successMessage.value = 'Terima kasih! Kami akan menghubungi Anda segera.'
    form.value = { name:'', email:'', subject:'', message:'' }
  } catch(e) { errors.value.general='Terjadi kesalahan' }
  finally { isSubmitting.value = false }
}

const openWhatsapp = () => {
  window.open(whatsappLink, '_blank')
}
</script>

<style scoped>
.contact {
  padding: 100px 0;
  background: linear-gradient(135deg, #0d0d2b, #1a1a40);
  color: #fff;
}
.contact h2 {
  text-align: center;
  font-size: 3rem;
  margin-bottom: 60px;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: #00e0ff;
  text-shadow: 0 0 10px #00e0ff, 0 0 20px #0ff;
}
.contact-wrapper {
  display: flex;
  gap: 50px;
  flex-wrap: wrap;
}

/* FORM */
.form-card {
  flex: 1;
  min-width: 300px;
  background: rgba(255,255,255,0.05);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(0, 255, 255,0.2);
  padding: 40px;
  border-radius: 20px;
  box-shadow: 0 0 20px rgba(0,255,255,0.2);
}
.form-card h3 { margin-bottom: 25px; color: #00fff7; }
.contact-form .form-group { margin-bottom: 20px; }
.contact-form input, .contact-form textarea {
  width: 100%; padding: 12px; border-radius: 8px; border: 1px solid rgba(0,255,255,0.3);
  background: rgba(255,255,255,0.05);
  color: #fff; font-size: 16px;
  transition: all 0.3s;
}
.contact-form input:focus, .contact-form textarea:focus {
  border-color: #00fff7;
  box-shadow: 0 0 8px #00fff7;
  outline: none;
}
.contact-form input.error, .contact-form textarea.error { border-color: #ff3860; }
.error-text { color: #ff3860; font-size: 0.85rem; margin-top: 5px; display: block; }
.contact-form button {
  width: 100%; padding: 12px; background: #00fff7; color: #001f3f; font-weight: bold;
  font-size: 16px; border:none; border-radius:12px; cursor:pointer; transition: all 0.3s;
}
.contact-form button:hover:not(:disabled) { background: #00c4d9; box-shadow: 0 0 10px #00fff7,0 0 20px #00c4d9; }
.contact-form button:disabled { background: #666; cursor: not-allowed; }
.success-message { color: #16a34a; font-size: 0.9rem; margin-top: 10px; text-align: center; }

/* INFO + MAP */
.info-map-card { flex: 1; min-width: 300px; display: flex; flex-direction: column; gap: 20px; }
.info-section {
  background: rgba(255,255,255,0.05);
  backdrop-filter: blur(10px);
  padding: 30px;
  border-radius: 20px;
  border: 1px solid rgba(0,255,255,0.2);
  box-shadow: 0 0 20px rgba(0,255,255,0.2);
}
.info-section h3 { margin-bottom: 15px; color: #00fff7; }
.info-section p, .info-section a { color: #fff; }
.info-section a:hover { text-decoration: underline; }
.btn-whatsapp {
  margin-top: 15px;
  padding: 10px 20px;
  border:none;
  border-radius:12px;
  background:#25D366;
  color:white;
  font-weight:bold;
  cursor:pointer;
  display:flex;
  align-items:center;
  gap:10px;
  transition: all 0.3s;
}
.btn-whatsapp:hover {
  background:#1ebe57;
  box-shadow: 0 0 10px #25D366, 0 0 20px #1ebe57;
}
.map-container { flex: 1; border-radius: 20px; overflow: hidden; box-shadow: 0 0 20px rgba(0,255,255,0.2); }
.map-container iframe { width: 100%; height: 350px; border:0; border-radius:20px; }

/* RESPONSIVE */
@media (max-width: 768px) {
  .contact-wrapper { flex-direction: column; }
  .map-container iframe { height: 300px; }
  .contact h2 { font-size: 2rem; }
}
</style>
