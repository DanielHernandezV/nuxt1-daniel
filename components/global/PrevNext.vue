<script>
export default {
  props: {
    prev: {
      type: Object,
      default: () => null,
    },
    next: {
      type: Object,
      default: () => null,
    },
    category: {
      type: String,
      required: true,
    },
  },
};
</script>

<template>
  <div class="flex justify-between">
    <NuxtLink
      v-if="prev"
      :to="`/articles/${category}/${prev.slug}`"
      class="button"
    >
      Prev
    </NuxtLink>
    <NuxtLink
      v-else="prev"
      style="visibility: hidden; pointer-events: none; cursor: default"
      :to="`/`"
      class="button"
    >
      Prev
    </NuxtLink>
    <NuxtLink
      v-if="next"
      :to="`/articles/${category}/${next.slug}`"
      class="button"
    >
      Next
    </NuxtLink>
    <span v-else>&nbsp;</span>
  </div>
</template>
