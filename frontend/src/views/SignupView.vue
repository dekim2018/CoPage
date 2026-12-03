<script setup lang="ts">
import { ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ApiError } from '../api/http'
import AuthIntro from '../components/AuthIntro.vue'
import { useAuth } from '../stores/auth'

const auth = useAuth()
const route = useRoute()
const router = useRouter()
const email = ref('')
const password = ref('')
const name = ref('')
const error = ref('')

async function submit() {
  error.value = ''
  try {
    await auth.signup(email.value, password.value, name.value)
    await router.push(typeof route.query.next === 'string' ? route.query.next : '/')
  } catch (e) {
    error.value = e instanceof ApiError ? e.detail : String(e)
  }
}
</script>

<template>
  <section class="auth">
    <AuthIntro />
    <div class="auth-card">
      <div class="page-head">
        <h2>가입</h2>
        <p class="hint">이메일 하나로 바로 시작합니다.</p>
      </div>
      <form @submit.prevent="submit">
        <label>
          이메일
          <input v-model="email" name="email" type="email" placeholder="you@example.com" autocomplete="username" required />
        </label>
        <label>
          비밀번호
          <input v-model="password" name="password" type="password" placeholder="8자 이상" autocomplete="new-password" minlength="8" required />
        </label>
        <label>
          이름
          <input v-model="name" name="name" placeholder="다른 사람에게 보일 이름" required />
        </label>
        <button type="submit">가입</button>
        <p v-if="error" class="error">{{ error }}</p>
      </form>
      <p class="auth-switch">
        이미 계정이 있으면 <RouterLink :to="{ path: '/login', query: route.query }">로그인</RouterLink>
      </p>
    </div>
  </section>
</template>
