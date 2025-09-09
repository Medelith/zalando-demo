<script setup>
// Import des composants
import Header from './components/Header.vue'
import Footer from './components/Footer.vue'
import productInfo from './assets/data.json'
</script>

<template>
  <div>
    <Header />

    <main>
      <!-- Wrapper -->
      <div class="container">
        <!-- Première colonne -->
        <div>
          <!-- L'image sera ajoutée dans le chapitre qui lui est dédié -->
        </div>

        <!-- Deuxième colonne -->
        <div>
          <h2>{{ productInfo.brand }}</h2>
          <h1>{{ productInfo.name }}</h1>
          <p>{{ productInfo.price }} € <span>TVA incluse</span></p>
          <div class="rate">
            <font-awesome-icon :icon="['fas', 'star']" size="lg" />
            <font-awesome-icon :icon="['fas', 'star']" size="lg" />
            <font-awesome-icon :icon="['fas', 'star']" size="lg" />
            <font-awesome-icon :icon="['fas', 'star']" size="lg" />
            <font-awesome-icon :icon="['fas', 'star-half-alt']" size="lg" />
            <span>{{ productInfo.rate }}</span>
          </div>
        </div>
      </div>
    </main>

    <Footer />
  </div>
</template>

<style scoped>
/* Ici, il s'agit de style local donc nous stylisons uniquement la balise ayant la classe 'container' qui se trouve dans ce composant. Les autres ne sont pas impactées */
.container {
  display: flex;
  height: calc(100vh - var(--header-top-height) - var(--header-bottom-height) - var(--footer-height));
}

.container>div {
  width: 50%;
  /* Bordure temporaire pour visualiser le bloc */
  border: 1px solid green;
}

.container>div:last-child {
  padding: 25px 0 25px 100px;
}

h1+p {
  font-size: 22px;
  margin-bottom: 25px;
}

h1+p span {
  color: #66676e;
  font-size: 14px;
  font-weight: lighter;
}

.rate {
  margin-bottom:  40px;
}

.rate svg {
  margin-right: 3px;
}
</style>