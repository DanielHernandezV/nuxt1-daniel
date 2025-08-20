<template>
  <div class="container-main">
    <header>
      <NuxtLink to="/" class="button button-secondary">Home</NuxtLink>
    </header>

    <!-- Aquí se renderiza la página actual -->
    <main class="content">
      <div class="background"></div>
      <Nuxt />
    </main>

    <footer>
      <a href="https://daniel-hernandez-portfolio.netlify.app/"
        >Auth: Daniel Hernandez Vargas</a
      >
    </footer>
  </div>
</template>
