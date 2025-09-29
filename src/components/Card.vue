<script setup lang="ts">
import { ref } from "vue";

defineProps<{ msg: string }>();

const name = ref<string>("");
const email = ref<string>("");
const isLoggedIn = ref<boolean>(false);

const handleName = (event: Event) => {
  const target = event.target as HTMLInputElement;
  name.value = target.value;
};

const handleEmail = (event: Event) => {
  email.value = target.value;
};

const connect = () => {
  if (!email.value.includes("@")) {
    alert("Please enter a valid email address.");
    return;
  }
  isLoggedIn.value = true;
};

</script>
<template>
  <div v-if="!isLoggedIn">
    <div class="card">
      <input v-model="name" @change="hadleName" />
    </div>

    <div class="card">
      <input v-model="email" @change="handleEmail" />
    </div>

    <butoon class="button" @click="connect">Log In</butoon>
  </div>

  <div v-if="isLoggedIn">
    <h1>Welcome, {{ name }}</h1>
    <p>Your email: {{ email }}</p>
  </div>
</template>

<style scoped>

</style>
