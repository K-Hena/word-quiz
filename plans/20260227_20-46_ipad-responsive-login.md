# 아이패드 지원 + 로그인 기능 요구사항 분석

**날짜:** 2026-02-27

---

## 구현할 항목 (코드)

### 1. 아이패드 반응형 CSS
- `@media (min-width: 481px) and (max-width: 1024px)` 태블릿 미디어쿼리 추가
- Safe Area inset 처리 (env(safe-area-inset-*))
- 터치 기기 호버 제거 (`@media (hover: none)`)
- 버튼 최소 터치 타겟 44px
- iOS `-webkit-appearance: none`

### 2. Firebase 로그인 + 사용자별 Firestore 저장
- Firebase Auth (이메일/비밀번호)
- Firestore에 사용자별 데이터 저장: `users/{uid}/data`
- 로그인 화면 → 앱 화면 전환
- 기존 localStorage 로직을 Firestore로 교체
- Firebase Config: 사용자가 직접 입력해야 하는 자리표시자 제공

---

## 사용자가 직접 해야 할 항목

### GitHub Pages 배포 (코드 수정 완료 후)
1. github.com에서 저장소 생성
2. `git remote add origin https://github.com/[이름]/word-quiz.git`
3. `git push -u origin master`
4. GitHub Settings → Pages → Branch: master 선택
5. `https://[이름].github.io/word-quiz/` 접속

### Firebase 설정
1. firebase.google.com → 프로젝트 생성
2. Authentication → 이메일/비밀번호 활성화
3. Firestore Database → 테스트 모드로 생성
4. 프로젝트 설정 → 웹 앱 → 구성 복사
5. `index.html`의 `FIREBASE_CONFIG` 부분에 붙여넣기

---

## 개발 워크플로우 (배포 후)

```
1. 로컬에서 코드 수정 (index.html)
2. git add word-quiz/index.html
3. git commit -m "기능 설명"
4. git push
5. GitHub Pages 자동 배포 (약 1분)
6. 아이패드에서 새로고침 → 최신 버전 반영
```

---

## Firestore 데이터 구조

```
users/
  {uid}/
    data: {
      words: [...],
      wrongWords: [...],
      emptyCategories: [...]
    }
```
