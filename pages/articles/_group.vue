<script>
export default {
  async asyncData({ $content, params }) {
    const articles = await $content(`articles/${params.group}`)
      .only(["title", "slug"])
      .sortBy("createdAt", "asc")
      .fetch();

    return { articles, group: params.group };
  },
};
</script>
<template>
  <div>
    <h1>{{ group }}</h1>
    <ul>
      <li v-for="article in articles" :key="article.slug">
        <NuxtLink
          :to="`/articles/${group}/${article.slug}`"
          class="button button-primary"
        >
          {{ article.title }}
        </NuxtLink>
      </li>
    </ul>
    <NuxtLink to="/" class="button button-secondary">Back</NuxtLink>
  </div>
</template>
