## 🛠 브랜치는 이렇게 구성해요!
- `main`: 서비스 배포 용도의 브랜치
- `dev`: 배포 전, 모든 feature 브랜치 병합 및 테스트용도의 브랜치
- `기능/#issuenumber_issuetitle`: github issue 넘버로 기능 구현
  - `feat/` : 기능 개발 작업
  - `refactor/` : 코드 리팩토리 작업
  - `docs/` : 문서 수정 작업
  - `config/` : Lint, Babel 등 환경 설정 작업
  - `chore/` : 레포지토리 내 기타 작업
  - `fix/` : 버그 해결 작업
  - `package/` : npm 패키지 설치 작업
  - `style/` : 레포지토리 구조 개선 작업
  - `ui/` : ui 마크업 작업

## ⚙️ 브랜치는 이렇게 관리해요!
1. `dev` 브랜치 `pull`
2. `dev`에서 issue명으로 브랜치 생성 및 `checkout`
3. 기능 구현 및 개발
4. 해당 `issue` 브랜치 `push`
5. `dev` 브랜치로 `checkout`
6. `dev` 브랜치로 해당 `issue` 브랜치 `merge`
7. `dev` 브랜치에서 기능 테스트 및 정상 동작 확인
8. `dev` 브랜치 `push`
9. `main` 브랜치로 `checkout`
10. `main` 브랜치로 `dev` 브랜치 `merge`
11. `main` 브랜치에서 기능 테스트 및 정상 동작 확인
12. `main` 브랜치 `push`