
# 🌿 GitHub Flow Convention

> GitHub Flow는 **단순하고 효과적인 브랜치 기반의 개발 전략**입니다. 배포 중심의 애자일 개발에 적합하며, GitHub에서 널리 사용됩니다.

---

## 📌 기본 원칙

1. `main` 브랜치는 항상 **배포 가능한 상태**로 유지합니다.
2. 모든 작업은 **기능 단위로 새로운 브랜치**를 생성해서 진행합니다.
3. 작업이 완료되면 Pull Request(PR)를 생성하여 **리뷰와 테스트**를 거칩니다.
4. 리뷰가 완료되면 **main 브랜치로 merge**합니다.
5. Merge 후에는 자동 또는 수동으로 **배포**합니다.

---

## 🌿 브랜치 전략

### 1. 브랜치 네이밍 컨벤션

| 타입       | 접두어 예시             | 설명 |
|------------|--------------------------|------|
| 기능       | `feature/`login-form     | 새로운 기능 개발 |
| 버그 수정  | `fix/`login-error        | 버그 수정 작업 |
| 리팩토링   | `refactor/`auth-handler  | 코드 리팩토링 |
| 문서       | `docs/`readme-update     | 문서 수정 |
| 테스트     | `test/`login-unit-test   | 테스트 코드 추가 |
| 설정       | `chore/`eslint-config    | 빌드, 설정 관련 작업 |

> 브랜치명은 `타입/간단한-설명` 형식을 따릅니다. 하이픈(-)을 사용해 읽기 쉽게 작성합니다.

---

## 🔀 Pull Request 규칙

- **PR 제목 컨벤션**
  ```
  [타입] 간단한 설명
  예: [Feature] 로그인 폼 UI 구현
  ```

- **PR 설명 템플릿 예시**
  ```md
  ## 작업 내용
  - 로그인 UI 폼 마크업 구현
  - 입력 필드 유효성 검사 추가

  ## 참고 사항
  - 추후 API 연동 필요

  ## 관련 이슈
  - closes #15
  ```

- **리뷰어 지정 및 승인 필수**
  - 최소 1명 이상 리뷰어 지정
  - Approve 받아야 머지 가능

---

## 📦 Merge 정책

- 머지 방식: **Squash and Merge** (커밋 히스토리 깔끔하게 유지)
- PR 리뷰 승인 후 직접 머지 (또는 Maintainer 권한자 머지)
- 머지 후 main 브랜치에 배포 자동화 연동 가능

---

## 🧪 배포 및 롤백

- `main`에 머지되면 배포 자동화(CI/CD)
- 문제가 발생하면 이전 릴리즈 태그 기준으로 **hotfix 브랜치 생성 후 배포**

---

## 🛠 예시 워크플로우

```bash
# 1. 메인 브랜치에서 최신 상태로 동기화
git checkout main
git pull origin main

# 2. 작업 브랜치 생성
git checkout -b feature/login-form

# 3. 작업 수행 및 커밋
git add .
git commit -m "feat: 로그인 폼 UI 구현"

# 4. 원격 저장소에 푸시
git push origin feature/login-form

# 5. GitHub에서 PR 생성 후 리뷰 & 머지
```

---

## 📚 참고 자료

- [GitHub Flow 공식 문서](https://docs.github.com/en/get-started/quickstart/github-flow)
- [Understanding the GitHub flow – GitHub Guides](https://guides.github.com/introduction/flow/)
