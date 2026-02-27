# 단어 시험 범위 선택 기능 요구사항 분석

**날짜:** 2026-02-27
**기능:** 시험하기 탭 - 범위별 단어 분할 시험

---

## 목표
1000개 이상의 단어를 몇백 개씩 나눠서 시험볼 수 있도록 구간 선택 기능 추가

---

## 최종 UX 설계: 옵션 C (구간 크기 + 구간 선택)

기존 quizSetup 내부에 범위 선택 UI를 추가:
- "전체 단어" / "범위 지정" 토글 버튼
- 범위 지정 시: 구간 크기 선택(50/100/200/500) → 자동 구간 버튼 생성
- 고급 모드: 시작~끝 번호 직접 입력

---

## 상태 추가

```js
state.quizRangeMode = 'simple';      // 'simple' | 'advanced'
state.quizRangeSize = 100;           // 구간 크기
state.quizRangeSelected = null;      // { start, end } 또는 null (전체)
```

---

## 신규 함수

- `getWordsInRange(category, range)`: 범위 내 단어 반환
- `generateRangeSegments(totalCount, size)`: 구간 버튼 배열 생성
- `renderRangeUI()`: 범위 선택 UI 전체 렌더링 (카테고리 변경 시도 호출)
- `renderSimpleRangeMode()`: 구간 버튼 생성 및 이벤트
- `renderAdvancedRangeMode()`: 번호 입력 모드 렌더링
- `updateRangeInfo()`: 선택 범위 정보 텍스트 업데이트

---

## 기존 함수 수정

- `updateQuizCountHint()`: 범위 적용된 pool 사용
- `resetQuizSetup()`: 범위 UI 초기화 추가
- `renderQuizCategoryChips()` 콜백: 카테고리 변경 시 범위 초기화 + 재렌더링
- `btnStartQuiz` 클릭 핸들러: `getWordsInRange()` 적용

---

## 단어 순서

addedDate 순 유지 (업로드 순서 = 시험 번호 순서)

---

## 수정 파일

- `word-quiz/index.html`
  - CSS: 범위 선택 스타일 (~150줄)
  - HTML: quizSetup 내 범위 선택 UI 추가
  - JS: 신규 함수 6개 + 기존 4곳 수정
