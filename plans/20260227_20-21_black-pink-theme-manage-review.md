# 단어 시험 앱 요구사항 분석 보고서

**날짜:** 2026-02-27
**기능:** 블랙-핑크 테마 + 단어 관리 카테고리 선택 + 복습하기 강화

---

## 📋 프로젝트 개요

### 목표
단어 시험 앱의 3가지 기능 개선: (1) 테마 변경 (블랙-핑크), (2) 단어 관리 탭의 카테고리 선택 기능 강화, (3) 복습하기 탭의 스마트 단어 관리

### 배경
현재 앱은 바닐라 JS 기반의 단일 HTML 파일(~2505줄)로 구성되며, 다크 테마를 기본으로 사용 중입니다. 사용자는 UX 개선과 관리 기능 확대를 원하고 있습니다.

---

## ✅ 기능 요구사항

### FR-001: 블랙-핑크 테마 변경

**현재 상태:**
- `:root`와 `[data-theme="dark"]`에 중복된 CSS 변수 존재
- accent color: `#ff1493` (이미 핑크)

**변경 계획:**
- `:root` 변수만 블랙-핑크로 통일 (dark 별도 세트 제거)
- 배경: `--bg-primary: #0a0a0a` (순수 검정)
- 카드: `--bg-card: #1e1e1e`
- accent: `#ff1493` (유지)
- accent-light: `#2d0a1a` (더 진한 핑크 배경)

```css
:root {
  --bg-primary: #0a0a0a;
  --bg-secondary: #141414;
  --bg-card: #1e1e1e;
  --text-primary: #ffffff;
  --text-secondary: #e0e0e0;
  --text-muted: #777777;
  --border-color: #2a2a2a;
  --accent: #ff1493;
  --accent-hover: #ff4db8;
  --accent-light: #2d0a1a;
  /* 나머지 변수 동일 유지 */
}
/* [data-theme="dark"] 제거 → :root만 사용 */
```

---

### FR-002: 단어 관리 탭 - 카테고리 선택 기능

**현재 문제:**
- 단어 목록 뷰에서 다른 카테고리로 직접 전환 불가능 (뒤로 가기 후 재클릭 필요)

**변경 계획:**
- 단어 목록 뷰 상단에 카테고리 칩 네비게이션 추가
- 칩 클릭 시 동일 뷰 내에서 카테고리 전환
- 현재 카테고리: 핑크 배경 강조, 다른 카테고리: 회색
- 각 칩에 단어 개수 표시 유지

**HTML 변경 위치:** `manageWordListView` (~line 1172)
```html
<!-- 추가 -->
<div class="category-chips" id="manageCategoryChips"></div>
```

**JS 변경:**
- `switchToWordListView(category)`: 카테고리 칩 렌더링 추가
- 칩 클릭 이벤트: `state.selectedManageCategoryForWords` 변경 후 `renderManageWordList()` 호출

---

### FR-003: 복습하기 탭 강화

**현재 구현 (이미 완료된 것):**
- `state.wrongWords` 배열로 틀린 단어 추적 ✓
- 카테고리 칩 필터링 UI ✓
- 복습 결과에서 맞춘 단어 제거 ✓

**추가 개선 사항:**
1. 카테고리 칩 시각적 강조 개선 (선택 상태 더 명확하게)
2. 빈 상태 메시지 개선 ("선택된 카테고리에 복습할 단어가 없습니다")
3. 복습 결과 화면: "계속 복습하기" 버튼 추가 (틀린 단어 남아있을 때)
4. 복습 시험 선택지 생성: 해당 카테고리 단어 우선 사용
5. `startReviewQuiz()`에서 선택된 카테고리 필터링 명확화

---

## 🗺️ 구현 로드맵

```
Phase 1: CSS 변수 변경 (블랙-핑크)
  └─ :root 변수 재정의
  └─ [data-theme="dark"] 제거/통일

Phase 2: 단어 관리 탭 카테고리 칩 추가
  └─ HTML: manageCategoryChips 컨테이너 추가
  └─ JS: renderManageWordList() 상단에 칩 렌더링

Phase 3: 복습하기 결과 화면 개선
  └─ renderReviewResult() 버튼 추가
  └─ 빈 상태 메시지 개선
```

---

## 📁 수정 파일

- `word-quiz/index.html` (단일 파일)
  - CSS 변수 섹션 (lines 9-56)
  - manageWordListView HTML (~line 1172)
  - `switchToWordListView()` 함수 (~line 1685)
  - `renderManageWordList()` 함수 (~line 1704)
  - `renderReviewList()` 함수 (~line 2173)
  - `renderReviewResult()` 함수 (~line 2316)
  - `startReviewQuiz()` 함수 (~line 2238)
