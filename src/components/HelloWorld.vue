<script setup lang="ts">
import { ref, onMounted } from "vue";
import axios from "axios";
import Card from "./Card.vue";

interface User {
  id: number;
  name: string;
  email: string;
}

const users = ref<User[]>([]);

const fetchUsers = async () => {
  try {
    const response = await axios.get<User[]>(
      "https://jsonplaceholder.typicode.com/users"
    );
    users.value = response.data;
  } catch (error) {
    throw new Error("Failed to fetch users");
  }
};

onMounted(() => {
  fetchUsers();
});
</script>

<template>
  <div>
    <h1>Users List</h1>
    <Card
      v-for="user in users"
      :key="user.id"
      :name="user.name"
      :email="user.email"
    />
  </div>
</template>
