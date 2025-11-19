<script setup lang="ts">
defineProps<{
  title: string;
}>();
</script>
<template>
  <div class="card border-info mb-3">
    <img
      ssrc="https://pikashi974.github.io/Tierlist/src/img/{{ title }}.jpg"
      alt="{{ title }}"
    />
  </div>
</template>
