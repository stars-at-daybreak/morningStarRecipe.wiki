
공통 컨벤션 
feat: 새로운 기능 추가
fix: 버그 수정
docs: 문서 수정
refactor: 코드 리팩토링
chore: 빌드 업무 수정

- git-convention
브랜치 전략:
+ main: 메인 
  dev: 개발  

커밋 메시지:
ex) docs/readme 파일 수정

- pr-convention
[타입] 간단한 작업 설명

## 📝 작업 내용
<!-- 이번 PR에서 작업한 내용을 간략하게 설명해주세요 -->

## 🔧 변경사항
<!-- 구체적인 변경사항들을 나열해주세요 -->
- [ ] 새로운 기능 추가
- [ ] 버그 수정
- [ ] 리팩토링
- [ ] 문서 업데이트

## 📸 스크린샷 (UI 변경 시)
<!-- UI 관련 변경사항이 있다면 Before/After 스크린샷을 첨부해주세요 -->

## ✅ 체크리스트
- [ ] 로컬에서 정상 동작 확인.
- [ ] 코드가 컨벤션을 따르고 있습니다.
- [ ] 불필요한 console.log를 제거했습니다.
- [ ] 반응형 디자인을 확인했습니다.

## 👀 리뷰 포인트
<!-- 특별히 리뷰받고 싶은 부분이 있다면 명시해주세요 -->

- nameing convention
파일/폴더명:
// React 컴포넌트 - PascalCase
// 유틸리티, 훅, 서비스 - camelCase
// 상수 파일 - camelCase
// 폴더명 - PascalCase

변수/함수명:
// camelCase 기본
// Boolean 변수 - is/has/can/should 접두사
// 상수 - UPPER_SNAKE_CASE
함수명
// 동사 + 명사 패턴
// 이벤트 핸들러 - handle + 동작
// Boolean 반환 함수 - is/has/can 접두사

CSS 네이밍 (BEM 방식)

CSS 모듈 파일명
UserProfile.module.css
Header.module.scss
button.module.css

- Code Style & Formatting
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 120,
  "tabWidth": 4,
  "useTabs": false,
  "bracketSpacing": true,
  "bracketSameLine": false,
  "arrowParens": "avoid",
  "endOfLine": "lf",
  "jsxSingleQuote": true
}
🏆 최고의 조합: ESLint + Prettier

