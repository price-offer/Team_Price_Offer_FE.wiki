## 🔏 Commit Message를 작성하는 법
유형들이 복합적으로 포함되어 있을 경우, 되도록 커밋을 분리한다. 분리가 어려운 경우 위 순서상 상위 항목의 유형으로 작성한다. (eg. 기능과 테스트가 모두 포함된 경우 기능으로 작성)

- **🎉 init**: 프로젝트 초기 설정
- **✨ feat**: 기능 추가, 삭제, 변경 작업 - 제품 코드 수정 발생
- **💄 ui**: CSS 등 사용자 UI 디자인 변경 작업 - 제품 코드 수정 발생
- **🐛 fix**: 버그 수정 작업 - 제품 코드 수정 발생
- **📝 docs**: 문서 추가, 삭제, 변경 작업 - 코드 수정 없음
- **🎨 style**: 레포지토리 구조 개선 작업, eg; 세미콜론 추가 - 제품 코드 수정 발생, 하지만 동작에 영향을 주는 변경은 없음
- **♻️ refactor**: 코드 리팩토리 작업, eg. renaming a variable - 제품코드 수정 발생
- **🔧 config**: Lint, Babel 등 환경 설정 작업
- **📦 package** : npm 패키지 설치 작업
- **🌱 chore**: 레포지토리 내 기타 작업

## ✍️ Commit Message Example
 
| |코드|텍스트 표시 내용|
|------|---|---|
|컨벤션|:sparkles: feat: #issuenumber 기능 구현 내용|✨ feat: #issuenumber 기능 구현 내용|
|예시|:sparkles: feat: #1 CommonInput 컴포넌트 구현|✨ feat: #1 CommonInput 컴포넌트 구현|