<!-- eslint-disable vue/multi-word-component-names -->
<!-- Aucun JavaScript n'est nécessaire donc la balise '<script>' peut être retirée -->

<template>
  <footer>
    <p>Made by <a href="https://www.lereacteur.io/" target="_blank">Le Reacteur</a></p>
  </footer>
</template>

<style scoped>
footer {
  display: flex;
  justify-content: center;
  align-items: center;
  height: var(--footer-height);
  /* Bordure temporaire pour visualiser le footer */
  /* border: 1px solid purple; */
}
a {
  color: var(--main-orange);
  font-weight: bold;
  text-decoration: none;
}
</style>