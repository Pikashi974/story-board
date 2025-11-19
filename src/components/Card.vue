<script setup lang="ts">
defineProps<{
  title: string;
}>();
</script>
<template>
  <div class="card border-info mb-3">
    <div class="card-header">{{ title }}</div>
    <div class="card-body"></div>
  </div>
</template>
