<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { ApiError } from '../api/http'
import { workspaceApi } from '../api/workspace'
import type { Member, PendingInvite, WorkspaceRole } from '../api/workspace'
import { useWorkspace } from '../stores/workspace'

/**
 * 워크스페이스 멤버 (docs/09-API.md 11.2). OWNER 는 가입한 사용자를 이메일로 넣고, 역할을 바꾸고, 내보낸다. 초대 메일(W-1 의
 * invites)은 아직 없다 (D-22).
 */
const props = defineProps<{ workspaceId: string }>()
const store = useWorkspace()
const members = ref<Member[]>([])
const email = ref('')
const role = ref<WorkspaceRole>('MEMBER')
const error = ref('')
const isOwner = computed(() => store.current?.role === 'OWNER')
const roles: WorkspaceRole[] = ['OWNER', 'MEMBER', 'GUEST']

const invites = ref<PendingInvite[]>([])
const inviteEmail = ref('')
const inviteRole = ref<WorkspaceRole>('MEMBER')
/** 방금 만든 초대 링크. 토큰은 이때만 알 수 있어 화면을 떠나면 다시 볼 수 없다. */
const inviteLink = ref('')
/** 방금 만든 초대를 메일로도 보냈는지. */
const inviteMailed = ref(false)

async function load() {
  members.value = await workspaceApi.members(props.workspaceId)
  if (isOwner.value) {
    invites.value = await workspaceApi.invites(props.workspaceId)
  }
}

/** 초대 링크를 만든다. 메일 서버가 설정되어 있으면 서버가 그 이메일로 링크를 보낸다(D-50). 아니면 OWNER 가 건넨다(D-40). */
function invite() {
  void run(async () => {
    const created = await workspaceApi.invite(props.workspaceId, inviteEmail.value, inviteRole.value)
    inviteLink.value = `${location.origin}/invite/${created.token}`
    inviteMailed.value = created.mailed
    inviteEmail.value = ''
  })
}

function copyLink() {
  void navigator.clipboard?.writeText(inviteLink.value)
}

async function run(action: () => Promise<unknown>) {
  error.value = ''
  try {
    await action()
    await load()
  } catch (e) {
    error.value = e instanceof ApiError ? e.detail : String(e)
  }
}

function add() {
  void run(async () => {
    await workspaceApi.addMember(props.workspaceId, email.value, role.value)
    email.value = ''
  })
}

onMounted(() => run(async () => undefined))
</script>

<template>
  <div class="page-head">
    <h2>멤버</h2>
    <p class="hint">워크스페이스에 속한 사람과 역할. 게스트는 공유받은 페이지만 본다.</p>
  </div>
  <table class="members" data-testid="members">
    <tbody>
      <tr v-for="member in members" :key="member.userId" :data-email="member.email">
        <td class="member-name">{{ member.name }}</td>
        <td class="member-email">{{ member.email }}</td>
        <td>
          <select
            v-if="isOwner"
            :value="member.role"
            aria-label="역할"
            @change="run(() => workspaceApi.changeRole(workspaceId, member.userId, ($event.target as HTMLSelectElement).value as WorkspaceRole))"
          >
            <option v-for="option in roles" :key="option" :value="option">{{ option }}</option>
          </select>
          <span v-else class="badge-tag">{{ member.role }}</span>
        </td>
        <td class="member-action">
          <button v-if="isOwner" type="button" @click="run(() => workspaceApi.removeMember(workspaceId, member.userId))">
            내보내기
          </button>
        </td>
      </tr>
    </tbody>
  </table>
  <section v-if="isOwner" class="block card">
    <h3>멤버 넣기</h3>
    <form class="inline" @submit.prevent="add">
      <input v-model="email" name="member-email" type="email" placeholder="가입한 사용자의 이메일" required />
      <select v-model="role" aria-label="새 멤버 역할">
        <option value="MEMBER">MEMBER</option>
        <option value="GUEST">GUEST</option>
      </select>
      <button type="submit">넣기</button>
    </form>
  </section>
  <section v-if="isOwner" class="block card invites">
    <h3>초대</h3>
    <form class="inline" @submit.prevent="invite">
      <input v-model="inviteEmail" name="invite-email" type="email" placeholder="초대할 이메일" required />
      <select v-model="inviteRole" aria-label="초대 역할">
        <option value="MEMBER">MEMBER</option>
        <option value="GUEST">GUEST</option>
      </select>
      <button type="submit">초대 링크 만들기</button>
    </form>
    <div v-if="inviteLink" class="invite-link">
      <p>
        <strong v-if="inviteMailed" data-testid="invite-mailed">초대 메일을 보냈다. 메일이 오지 않으면 링크를 직접 건넨다.</strong>
        <template v-else>이 링크를 초대한 사람에게 건넨다.</template> 그 이메일로 가입한 사람만 받을 수 있고 7일 뒤 만료된다. 지금만 볼 수 있다.
      </p>
      <div class="inline">
        <input :value="inviteLink" readonly data-testid="invite-link" aria-label="초대 링크" />
        <button type="button" @click="copyLink">복사</button>
      </div>
    </div>
    <ul class="pending" data-testid="pending-invites">
      <li v-for="pending in invites" :key="pending.id" :data-email="pending.email">
        <span>{{ pending.email }}</span>
        <span class="badge-tag yellow">{{ pending.role }}</span>
        <button type="button" @click="run(() => workspaceApi.revokeInvite(workspaceId, pending.id))">취소</button>
      </li>
    </ul>
  </section>
  <p v-if="error" class="error" role="alert">{{ error }}</p>
</template>

<style scoped>
.member-name {
  font-weight: 500;
}

.member-email {
  color: var(--color-slate);
}

.member-action {
  text-align: right;
}

.block {
  display: grid;
  gap: var(--space-md);
  margin-top: var(--space-xl);
}

.inline {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-xs);
  align-items: center;
}

.inline input {
  flex: 1;
  min-width: 200px;
}

.inline select {
  min-height: 44px;
}

/* badge-tag-yellow 의 바탕 */
.invite-link {
  display: grid;
  gap: var(--space-sm);
  padding: var(--space-md);
  border-radius: var(--radius-lg);
  background: var(--color-surface-yellow);
  font-size: 14px;
  color: var(--color-charcoal);
}

.pending {
  list-style: none;
  display: grid;
  gap: var(--space-xs);
}

.pending li {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  font-size: 14px;
}

.pending li span:first-child {
  flex: 1;
}
</style>
