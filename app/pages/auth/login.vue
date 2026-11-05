<template>
  <h1>Login Form</h1>
  <form @submit.prevent="login">
    <div>Username: <input v-model="loginFormData.username" /></div>
    <div>Password: <input v-model="loginFormData.password" /></div>
    <button type="submit">LOGIN</button>
    <button type="reset" @click="reset">RESET</button>
  </form>
  <div v-if="token">
    <div>
      <h3>Token</h3>
      {{ token }}
    </div>
  </div>
  <div v-if="user">
    <div>
      <h3>User</h3>
      <pre>{{ user }}</pre>
    </div>
  </div>
  <div v-if="messages.length > 0">
    <h3>Messages</h3>
    <div v-for="(message, index) in messages" :key="index">
      <pre>{{ message }}</pre>
    </div>
  </div>
</template>

<script setup>
import { useAuthStore } from "~/stores/auth-store.js";

const authStore = useAuthStore();

const config = useRuntimeConfig();
const api = config.public.apiBase;
const loginFormData = reactive({
  username: null,
  password: null,
});
const token = ref(null);
const user = ref(null);
const messages = ref([]);
function reset() {
  token.value = null;
  user.value = null;
  loginFormData.username = null;
  loginFormData.password = null;
  messages.value = [];
}
async function login() {
  try {
    await $fetch(`${api}/auth/login`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Accept: "text/plain",
      },
      body: loginFormData,
      onResponse({ request, response, options }) {
        messages.value.unshift({
          endpoint: `${options.method} ${request}`,
          status: `${response.status} ${response.statusText}`,
          body: response._data,
        });
        if (response.status === 200) {
          token.value = response._data;
          authStore.token = response._data;
          getUserInfo();
        }
      },
    });
  } catch (e) {
    console.error("Login request failed: ", e);
  }
}
async function getUserInfo() {
  try {
    await $fetch(`${api}/auth/user`, {
      method: "GET",
      headers: {
        "Content-Type": "application/json",
        Accept: "application/json",
        Authorization: `Bearer ${token.value}`,
      },
      onResponse({ request, response, options }) {
        messages.value.unshift({
          endpoint: `${options.method} ${request}`,
          status: `${response.status} ${response.statusText}`,
          body: response._data,
        });
        if (response.status === 200) {
          user.value = response._data;
        }
      },
    });
  } catch (e) {
    console.error("User info request failed: ", e);
  }
}
</script>
