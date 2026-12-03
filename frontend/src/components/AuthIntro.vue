<script setup lang="ts">
/** 로그인, 가입 화면 왼쪽의 소개. 동시 편집을 보여 주는 작은 문서 그림(whiteboard-mockup)과 붙임쪽지 색 기능 카드. */
</script>

<template>
  <div class="auth-intro">
    <span class="badge-tag">실시간 동시 편집</span>
    <h1>여럿이 동시에 고쳐도,<br />모두 같은 문서를 봅니다</h1>
    <p class="lead">블록으로 쓰고, 같은 페이지를 함께 편집하고, 지난 시점으로 되돌리는 협업 문서 서비스.</p>
    <div class="mockup" aria-hidden="true">
      <div class="mockup-bar">
        <span class="dot" />
        <span class="dot" />
        <span class="dot" />
      </div>
      <div class="mockup-body">
        <p class="mockup-title">주간 회의</p>
        <p class="mockup-line">
          이번 주 배포 일정을 정리한다<span class="caret card-1"><span>지민</span></span>
        </p>
        <p class="mockup-line short">
          검토할 문서 두 건<span class="caret card-2"><span>서연</span></span>
        </p>
        <div class="notes">
          <div class="note card-1">결정한 것</div>
          <div class="note card-2">할 일 3개</div>
          <div class="note card-3">질문</div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.auth-intro {
  display: grid;
  gap: var(--space-xl);
  align-content: start;
}

/* whiteboard-mockup: 그림자는 이 그림에만 쓴다 */
.mockup {
  background: var(--color-canvas);
  border: 1px solid var(--color-hairline-soft);
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow-mockup);
  overflow: hidden;
}

.mockup-bar {
  display: flex;
  gap: var(--space-xs);
  padding: var(--space-sm) var(--space-md);
  border-bottom: 1px solid var(--color-hairline-soft);
  background: var(--color-surface-soft);
}

.dot {
  width: 8px;
  height: 8px;
  border-radius: var(--radius-full);
  background: var(--color-hairline-strong);
}

.mockup-body {
  display: grid;
  gap: var(--space-sm);
  padding: var(--space-xl);
}

/* heading-4 */
.mockup-title {
  font-size: 22px;
  font-weight: 500;
  line-height: 1.3;
  color: var(--color-ink);
}

.mockup-line {
  font-size: 14px;
  color: var(--color-charcoal);
}

.caret {
  position: relative;
  display: inline-block;
  height: 1.2em;
  vertical-align: text-bottom;
  border-left: 2px solid;
}

.caret span {
  position: absolute;
  bottom: 100%;
  left: -2px;
  font-size: 11px;
  font-weight: 600;
  line-height: 1.4;
  padding: 0 var(--space-xxs);
  border-radius: var(--radius-xs);
  color: var(--color-on-primary);
  white-space: nowrap;
}

.caret.card-1 {
  border-color: var(--card-1-text);
}

.caret.card-1 span {
  background: var(--card-1-text);
}

.caret.card-2 {
  border-color: var(--card-2-text);
}

.caret.card-2 span {
  background: var(--card-2-text);
}

.notes {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-sm);
  margin-top: var(--space-xs);
}

.note {
  min-height: 88px;
  padding: var(--space-sm);
  border-radius: var(--radius-md);
  font-size: 13px;
  font-weight: 600;
  line-height: 1.4;
}

.note.card-1 {
  background: var(--card-1-bg);
  color: var(--card-1-text);
}

.note.card-2 {
  background: var(--card-2-bg);
  color: var(--card-2-text);
}

.note.card-3 {
  background: var(--card-3-bg);
  color: var(--card-3-text);
}

@media (max-width: 767px) {
  .mockup {
    display: none;
  }
}
</style>
