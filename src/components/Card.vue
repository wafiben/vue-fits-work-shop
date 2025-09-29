<script setup lang="ts">
import { ref } from "vue";

defineProps<{ name: string; email: string }>();
</script>
<template>
  <div>
    <h1>EMAIL : {{ email }}</h1>
    <h1>NAME : {{ name }}</h1>
  </div>
</template>

<style>
.card {
  background: red;
}
</style>
