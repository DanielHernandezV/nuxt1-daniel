<script>
export default {
  async asyncData({ $content, params }) {
    // Buscar en la carpeta del grupo y filtrar por slug
    const articles = await $content(`articles/${params.groups}`)
      .where({ slug: params.slug })
      .fetch();

    const article = articles[0] || null; // Tomamos el primer resultado
    const [prev, next] = await $content(`articles/${params.groups}`)
      .only(["title", "slug"])
      .sortBy("order", "asc")
      .surround(params.slug)
      .fetch();
    return {
      prev,
      next,
      article,
      group: params.groups,
      slug: params.slug,
    };
  },
};
</script>

<template>
  <div>
    <div v-if="article" class="container-notice">
      <span>{{ article.date }}</span>
      <h1>{{ article.title }}</h1>
      <h2>
        {{ article.author.name }}
        <h3 style="display: inline-block; font-size: 0.7em; margin-left: 10px">
          {{ article.author.bio }}
        </h3>
      </h2>
      <h4>{{ article.description }}</h4>
      <nuxt-content v-if="article" :document="article" />
      <img v-if="article.image" :src="article.image" :alt="article.title" />
    </div>

    <p v-else>Artículo no encontrado</p>

    <prev-next :prev="prev" :next="next" :category="group" />

    <NuxtLink :to="`/articles/${group}`" class="button button-secondary"
      >← Volver a la categoría</NuxtLink
    >
  </div>
</template>
