<script setup lang="ts">
import { computed } from 'vue'
import { useRouter } from 'vue-router'
import { useAuth } from './stores/auth'

const auth = useAuth()
const router = useRouter()
const initial = computed(() => auth.user?.name.trim().charAt(0).toUpperCase() ?? '')

async function logout() {
  await auth.logout()
  await router.push('/login')
}
</script>

<template>
  <header class="top">
    <RouterLink to="/" class="brand"><span class="brand-mark" aria-hidden="true">C</span>CoPage</RouterLink>
    <span v-if="auth.user" class="who">
      <span class="avatar" aria-hidden="true">{{ initial }}</span>
      {{ auth.user.name }}
      <button type="button" @click="logout">로그아웃</button>
    </span>
  </header>
  <main>
    <RouterView />
  </main>
</template>
