<template>
  <section id="contact" class="contact-section">
    <h2 class="section-title">CONTATO</h2>
    <div class="contact-container">
      <div class="contact-info">
        <div class="info-box">
          <h3>EMAIL</h3>
          <p>contato@breu.com.br</p>
        </div>
        <div class="info-box">
          <h3>REDES SOCIAIS</h3>
          <div class="social-links">
            <a href="#" class="social-link">INSTAGRAM</a>
            <a href="#" class="social-link">YOUTUBE</a>
            <a href="#" class="social-link">SPOTIFY</a>
          </div>
        </div>
        <div class="info-box">
          <h3>DEMO</h3>
          <p>Envie seu material para análise</p>
        </div>
      </div>
      <form class="contact-form" @submit.prevent="handleSubmit">
        <div class="form-group">
          <label for="name">NOME</label>
          <input type="text" id="name" v-model="form.name" required>
        </div>
        <div class="form-group">
          <label for="email">EMAIL</label>
          <input type="email" id="email" v-model="form.email" required>
        </div>
        <div class="form-group">
          <label for="subject">ASSUNTO</label>
          <input type="text" id="subject" v-model="form.subject" required>
        </div>
        <div class="form-group">
          <label for="message">MENSAGEM</label>
          <textarea id="message" v-model="form.message" rows="6" required></textarea>
        </div>
        <button type="submit" class="submit-button">ENVIAR</button>
      </form>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ContactSection',
  data() {
    return {
      form: {
        name: '',
        email: '',
        subject: '',
        message: ''
      }
    }
  },
  methods: {
    handleSubmit() {
      // Aqui você pode adicionar a lógica de envio do formulário
      console.log('Formulário enviado:', this.form)
      alert('Mensagem enviada! Entraremos em contato em breve.')
      this.form = {
        name: '',
        email: '',
        subject: '',
        message: ''
      }
    }
  }
}
</script>

<style scoped>
.contact-section {
  background-color: var(--color-black);
  position: relative;
}

.section-title {
  text-align: center;
  margin-bottom: var(--spacing-xl);
  color: var(--color-white);
  font-size: 3rem;
  border-bottom: var(--border-thick) solid var(--color-white);
  padding-bottom: var(--spacing-md);
}

.contact-container {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: var(--spacing-xl);
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-lg);
}

.info-box {
  background-color: var(--color-gray-dark);
  border: var(--border-thick) solid var(--color-white);
  padding: var(--spacing-lg);
  box-shadow: 6px 6px 0 var(--color-gray-medium);
}

.info-box h3 {
  color: var(--color-white);
  margin-bottom: var(--spacing-sm);
  font-size: var(--font-size-md);
  text-transform: uppercase;
}

.info-box p {
  color: var(--color-gray-light);
  font-size: var(--font-size-sm);
}

.social-links {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.social-link {
  color: var(--color-white);
  font-weight: 700;
  text-transform: uppercase;
  padding: var(--spacing-sm) 0;
  border-bottom: var(--border-medium) solid var(--color-white);
  transition: all 0.3s ease;
  display: inline-block;
}

.social-link:hover {
  transform: translateX(10px);
  color: var(--color-gray-lighter);
}

.contact-form {
  background-color: var(--color-gray-dark);
  border: var(--border-thick) solid var(--color-white);
  padding: var(--spacing-lg);
  box-shadow: 8px 8px 0 var(--color-gray-medium);
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.form-group label {
  color: var(--color-white);
  font-weight: 900;
  text-transform: uppercase;
  font-size: var(--font-size-sm);
  letter-spacing: 0.1em;
}

.form-group input,
.form-group textarea {
  background-color: var(--color-black);
  color: var(--color-white);
  border: var(--border-medium) solid var(--color-white);
  padding: var(--spacing-sm);
  font-size: var(--font-size-sm);
  font-family: inherit;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-width: var(--border-thick);
  box-shadow: 0 0 0 4px var(--color-gray-medium);
}

.submit-button {
  align-self: flex-start;
  background-color: var(--color-white);
  color: var(--color-black);
  border: var(--border-thick) solid var(--color-black);
  padding: var(--spacing-sm) var(--spacing-lg);
  font-size: var(--font-size-sm);
  font-weight: 900;
  text-transform: uppercase;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 6px 6px 0 var(--color-gray-medium);
  margin-top: var(--spacing-sm);
}

.submit-button:hover {
  transform: translate(-3px, -3px);
  box-shadow: 9px 9px 0 var(--color-gray-medium);
}

.submit-button:active {
  transform: translate(2px, 2px);
  box-shadow: 3px 3px 0 var(--color-gray-medium);
}

@media (max-width: 968px) {
  .contact-container {
    grid-template-columns: 1fr;
  }
  
  .section-title {
    font-size: 2rem;
  }
}
</style>

