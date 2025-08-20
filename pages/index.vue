<style></style>
<script>
import collections from "@/utils/articles.json";

export default {
  data() {
    return {
      groups: collections.articles,
    };
  },
};
</script>

<!-- <template>
  <div class="container">
    <div class="row">
      <h1>Blog Posts</h1>
      <NuxtLink to="/search">Search page</NuxtLink>
      <ul>
        <li v-for="article of articles" :key="article.slug">
          <NuxtLink :to="{ name: 'blog-slug', params: { slug: article.slug } }">
            <div>
              <h2>{{ article.title }}</h2>
              <p>{{ article.description }}</p>
            </div>
          </NuxtLink>
        </li>
      </ul>
    </div>
  </div>
</template> -->
<template>
  <div class="main">
    <h1>Articulos</h1>
    <ul>
      <li v-for="group in groups" :key="group">
        <NuxtLink :to="`/articles/${group}`" class="button button-primary">
          {{ group }}
        </NuxtLink>
      </li>
    </ul>
  </div>
</template>
