<script setup lang="ts">
import { ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { ApiError } from '../api/http'
import AuthIntro from '../components/AuthIntro.vue'
import OAuthButtons from '../components/OAuthButtons.vue'
import { useAuth } from '../stores/auth'

const auth = useAuth()
const route = useRoute()
const router = useRouter()
const email = ref('')
const password = ref('')
const error = ref('')

async function submit() {
  error.value = ''
  try {
    await auth.login(email.value, password.value)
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
        <h2>로그인</h2>
        <p class="hint">다시 만나서 반갑습니다.</p>
      </div>
      <form @submit.prevent="submit">
        <label>
          이메일
          <input v-model="email" name="email" type="email" placeholder="you@example.com" autocomplete="username" required />
        </label>
        <label>
          비밀번호
          <input v-model="password" name="password" type="password" placeholder="비밀번호" autocomplete="current-password" required />
        </label>
        <button type="submit">로그인</button>
        <p v-if="error" class="error">{{ error }}</p>
      </form>
      <OAuthButtons />
      <p class="auth-switch">
        계정이 없으면 <RouterLink :to="{ path: '/signup', query: route.query }">가입하기</RouterLink>
      </p>
    </div>
  </section>
</template>
