<script setup lang="ts">
import { onMounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import { ApiError } from '../api/http'
import type { Workspace } from '../api/workspace'
import { useWorkspace } from '../stores/workspace'

/**
 * 첫 화면. 페이지를 만들 수 있는(OWNER, MEMBER) 워크스페이스가 있으면 그리로 간다. 없으면 게스트로 있는 워크스페이스 목록과
 * 워크스페이스 만들기를 보인다.
 */
const store = useWorkspace()
const router = useRouter()
const guestOnly = ref<Workspace[]>([])
const ready = ref(false)
const name = ref('')
const error = ref('')

onMounted(async () => {
  const workspaces = await store.loadWorkspaces()
  const own = workspaces.find((workspace) => workspace.role !== 'GUEST')
  if (own !== undefined && router.currentRoute.value.query.create === undefined) {
    await router.replace(`/w/${own.id}`)
    return
  }
  guestOnly.value = workspaces.filter((workspace) => workspace.role === 'GUEST')
  ready.value = true
})

async function create() {
  error.value = ''
  try {
    const workspace = await store.create(name.value)
    await router.push(`/w/${workspace.id}`)
  } catch (e) {
    error.value = e instanceof ApiError ? e.detail : String(e)
  }
}
</script>

<template>
  <section v-if="ready" class="home">
    <div class="page-head">
      <span class="eyebrow">시작하기</span>
      <h1>워크스페이스</h1>
      <p class="lead">팀이 함께 쓰는 페이지를 모아 두는 곳입니다. 이름을 정하면 바로 첫 페이지를 만들 수 있습니다.</p>
    </div>
    <form class="create card" @submit.prevent="create">
      <h3>새 워크스페이스</h3>
      <div class="create-row">
        <input v-model="name" name="workspace-name" placeholder="새 워크스페이스 이름" maxlength="100" required />
        <button type="submit">워크스페이스 만들기</button>
      </div>
      <p v-if="error" class="error">{{ error }}</p>
    </form>
    <section v-if="guestOnly.length > 0" class="guest">
      <h3>게스트로 참여한 워크스페이스</h3>
      <ul class="guest-list">
        <li v-for="workspace in guestOnly" :key="workspace.id">
          <RouterLink :to="`/w/${workspace.id}`" class="guest-card">
            <span class="guest-name">{{ workspace.name }}</span>
            <span class="badge-tag">게스트</span>
          </RouterLink>
        </li>
      </ul>
    </section>
  </section>
</template>

<style scoped>
.home {
  display: grid;
  gap: var(--space-xxl);
  max-width: 880px;
  padding: var(--space-section-sm) 0;
}

.create {
  gap: var(--space-md);
}

.create-row {
  display: flex;
  gap: var(--space-sm);
}

.create-row input {
  flex: 1;
  min-width: 0;
}

.guest {
  display: grid;
  gap: var(--space-md);
}

.guest-list {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
  gap: var(--space-md);
}

/* industry-tile */
.guest-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: var(--space-sm);
  padding: var(--space-xl);
  border: 1px solid var(--color-hairline-soft);
  border-radius: var(--radius-xl);
  background: var(--color-canvas);
  color: var(--color-ink);
  transition: box-shadow var(--ease);
}

.guest-card:hover {
  box-shadow: var(--shadow-subtle);
}

/* body-md-medium */
.guest-name {
  font-weight: 500;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

@media (max-width: 767px) {
  .create-row {
    flex-direction: column;
  }
}
</style>
