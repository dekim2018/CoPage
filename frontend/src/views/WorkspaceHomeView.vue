<template>
  <section class="welcome">
    <div class="page-head">
      <span class="eyebrow">워크스페이스</span>
      <h2>어디서부터 시작할까요?</h2>
      <p class="hint">왼쪽에서 페이지를 고르거나 새 페이지를 만든다.</p>
    </div>
    <div class="features">
      <article class="feature coral">
        <h3>블록으로 쓰기</h3>
        <p>/ 를 눌러 제목, 할 일, 토글, 콜아웃, 코드 블록을 넣는다.</p>
      </article>
      <article class="feature teal">
        <h3>함께 편집하기</h3>
        <p>공유 단추로 사람을 초대하면 같은 페이지를 동시에 고친다.</p>
      </article>
      <article class="feature rose">
        <h3>기록 되돌리기</h3>
        <p>기록 단추로 지난 시점을 열어 보고 그때로 복원한다.</p>
      </article>
    </div>
  </section>
</template>

<style scoped>
.welcome {
  display: grid;
  gap: var(--space-xxl);
  padding: var(--space-xxl) 0;
}

.features {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: var(--space-md);
}

/* card-feature-coral, card-feature-teal, card-feature-rose (노란색은 워드마크에만 쓴다) */
.feature {
  display: grid;
  align-content: start;
  gap: var(--space-xs);
  min-height: 200px;
  padding: var(--space-xxl);
  border-radius: var(--radius-xxxl);
  color: var(--color-primary);
}

/* heading-4 */
.feature h3 {
  font-size: 22px;
  line-height: 1.3;
  color: var(--color-ink-deep);
}

.feature p {
  font-size: 14px;
  color: var(--color-charcoal);
}

.feature.coral {
  background: var(--color-coral-light);
}

.feature.teal {
  background: var(--color-teal-light);
}

.feature.rose {
  background: var(--color-rose-light);
}

@media (max-width: 1023px) {
  .features {
    grid-template-columns: minmax(0, 1fr);
  }
}
</style>
