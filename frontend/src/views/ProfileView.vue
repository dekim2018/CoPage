<script setup lang="ts">
import { computed, ref } from 'vue'
import { ApiError } from '../api/http'
import { CURSOR_COLORS, workspaceApi } from '../api/workspace'
import { useAuth } from '../stores/auth'

/**
 * 내 프로필 (A-3). 이름과 남의 화면에 보일 커서 색을 바꾼다. 바꾼 것은 다음에 여는 편집 연결부터 남에게 보인다. 색을 고르지
 * 않았으면 서버가 사용자 ID 로 정한 색을 쓴다.
 */
const auth = useAuth()
const name = ref(auth.user?.name ?? '')
const color = ref<string | null>(auth.user?.color ?? null)
const message = ref('')
const error = ref('')
const changed = computed(
  () => name.value.trim() !== (auth.user?.name ?? '') || color.value !== (auth.user?.color ?? null),
)

async function save() {
  error.value = ''
  message.value = ''
  const change: { name?: string; color?: string } = {}
  if (name.value.trim() !== auth.user?.name) {
    change.name = name.value.trim()
  }
  if (color.value !== null && color.value !== auth.user?.color) {
    change.color = color.value
  }
  try {
    auth.user = await workspaceApi.updateProfile(change)
    message.value = '저장했다. 다음에 여는 페이지부터 보인다'
  } catch (e) {
    error.value = e instanceof ApiError ? e.detail : '저장하지 못했다'
  }
}
</script>

<template>
  <div class="page-head">
    <h2>내 프로필</h2>
    <p class="hint">바꾼 내용은 다음에 여는 페이지부터 다른 사람에게 보인다.</p>
  </div>
  <form class="profile card" data-testid="profile" @submit.prevent="save">
    <label>
      이름
      <input v-model="name" maxlength="50" required data-testid="profile-name" />
    </label>
    <fieldset class="colors">
      <legend>커서 색</legend>
      <button
        v-for="option in CURSOR_COLORS"
        :key="option"
        type="button"
        class="swatch"
        :class="{ selected: color === option }"
        :style="{ background: option }"
        :aria-label="option"
        :aria-pressed="color === option"
        data-testid="profile-color"
        @click="color = option"
      />
    </fieldset>
    <button type="submit" :disabled="!changed || name.trim() === ''" data-testid="profile-save">저장</button>
    <p v-if="message" class="saved" data-testid="profile-saved">{{ message }}</p>
    <p v-if="error" class="error">{{ error }}</p>
  </form>
</template>

<style scoped>
.profile {
  gap: var(--space-xl);
  max-width: 440px;
  justify-items: start;
}

.profile label {
  width: 100%;
}

.colors {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-xs);
  border: 0;
  padding: 0;
}

.colors legend {
  width: 100%;
}

/* 원형 단추. 바탕은 사용자가 고를 커서 색 */
.swatch {
  width: 36px;
  height: 36px;
  min-height: 36px;
  padding: 0;
  border-radius: var(--radius-full);
  border: 2px solid transparent;
}

.swatch.selected {
  border-color: var(--color-ink);
  outline: 2px solid var(--color-canvas);
  outline-offset: -4px;
}

.saved {
  font-size: 13px;
  font-weight: 600;
  line-height: 1.4;
  color: var(--color-moss-dark);
}
</style>
