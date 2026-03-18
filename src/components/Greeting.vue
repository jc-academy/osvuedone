<script setup>
defineProps({
  name: String
})
</script>

<template>
  <div v-if="name" class="greeting">
    <h2>Përshëndetje {{ name }}</h2>
  </div>
</template>

