<template>
  <section class="welcome">
    <div class="page-head">
      <span class="eyebrow">워크스페이스</span>
      <h2>어디서부터 시작할까요?</h2>
      <p class="hint">왼쪽에서 페이지를 고르거나 새 페이지를 만든다.</p>
    </div>
    <div class="features">
      <article class="feature card-1">
        <h3>블록으로 쓰기</h3>
        <p>/ 를 눌러 제목, 할 일, 토글, 콜아웃, 코드 블록을 넣는다.</p>
      </article>
      <article class="feature card-2">
        <h3>함께 편집하기</h3>
        <p>공유 단추로 사람을 초대하면 같은 페이지를 동시에 고친다.</p>
      </article>
      <article class="feature card-3">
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

/* 기능 카드 3장. 제목과 설명은 각 카드의 text 색을 쓴다 */
.feature {
  display: grid;
  align-content: start;
  gap: var(--space-xs);
  min-height: 200px;
  padding: var(--space-xxl);
  border-radius: var(--radius-xxxl);
}

/* heading-4 */
.feature h3 {
  color: inherit;
  font-size: 22px;
  line-height: 1.3;
}

.feature p {
  font-size: 14px;
}

.feature.card-1 {
  background: var(--card-1-bg);
  color: var(--card-1-text);
}

.feature.card-2 {
  background: var(--card-2-bg);
  color: var(--card-2-text);
}

.feature.card-3 {
  background: var(--card-3-bg);
  color: var(--card-3-text);
}

@media (max-width: 1023px) {
  .features {
    grid-template-columns: minmax(0, 1fr);
  }
}
</style>
