<template>
  <section id="news" class="news-section">
    <h2 class="section-title">NOVIDADES</h2>
    <div class="news-container">
      <div 
        v-for="(news, index) in newsItems" 
        :key="index"
        class="news-card"
      >
        <div class="news-date">
          <span class="date-day">{{ news.date.day }}</span>
          <span class="date-month">{{ news.date.month }}</span>
        </div>
        <div class="news-content">
          <h3 class="news-title">{{ news.title }}</h3>
          <p class="news-description">{{ news.description }}</p>
          <button class="news-button">LER MAIS</button>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'NewsSection',
  data() {
    return {
      newsItems: [
        {
          title: 'NOVO LANÇAMENTO',
          description: 'Confira o mais recente single da nossa gravadora, direto das ruas para o topo das paradas.',
          date: { day: '15', month: 'JAN' }
        },
        {
          title: 'ARTISTA EM DESTAQUE',
          description: 'Conheça o novo talento que está movimentando a cena do hip-hop nacional.',
          date: { day: '08', month: 'JAN' }
        },
        {
          title: 'SHOW EXCLUSIVO',
          description: 'Evento especial com todos os artistas BREU em uma noite única e histórica.',
          date: { day: '22', month: 'DEZ' }
        },
        {
          title: 'COLABORAÇÃO ESPECIAL',
          description: 'Parceria inédita entre artistas da gravadora em um projeto que promete.',
          date: { day: '10', month: 'DEZ' }
        }
      ]
    }
  }
}
</script>

<style scoped>
.news-section {
  background-color: var(--color-gray-dark);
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

.news-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--spacing-lg);
  max-width: 1400px;
  margin: 0 auto;
}

.news-card {
  background-color: var(--color-black);
  border: var(--border-thick) solid var(--color-white);
  display: flex;
  flex-direction: column;
  box-shadow: 8px 8px 0 var(--color-gray-medium);
  transition: all 0.3s ease;
  overflow: hidden;
}

.news-card:hover {
  transform: translate(-4px, -4px);
  box-shadow: 12px 12px 0 var(--color-gray-medium);
}

.news-date {
  background-color: var(--color-white);
  color: var(--color-black);
  padding: var(--spacing-md);
  display: flex;
  flex-direction: column;
  align-items: center;
  font-weight: 900;
  text-transform: uppercase;
}

.date-day {
  font-size: 3rem;
  line-height: 1;
}

.date-month {
  font-size: var(--font-size-sm);
  letter-spacing: 0.1em;
  margin-top: 0.5rem;
}

.news-content {
  padding: var(--spacing-lg);
  flex: 1;
  display: flex;
  flex-direction: column;
}

.news-title {
  color: var(--color-white);
  margin-bottom: var(--spacing-sm);
  font-size: var(--font-size-md);
  text-transform: uppercase;
}

.news-description {
  color: var(--color-gray-light);
  margin-bottom: var(--spacing-md);
  flex: 1;
  line-height: 1.8;
}

.news-button {
  align-self: flex-start;
  margin-top: auto;
  background-color: var(--color-white);
  color: var(--color-black);
  border: var(--border-thick) solid var(--color-black);
  padding: var(--spacing-sm) var(--spacing-md);
  font-size: 0.9rem;
  font-weight: 900;
  text-transform: uppercase;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 4px 4px 0 var(--color-gray-medium);
}

.news-button:hover {
  transform: translate(-2px, -2px);
  box-shadow: 6px 6px 0 var(--color-gray-medium);
}

@media (max-width: 768px) {
  .news-container {
    grid-template-columns: 1fr;
  }
  
  .section-title {
    font-size: 2rem;
  }
  
  .date-day {
    font-size: 2rem;
  }
}
</style>

