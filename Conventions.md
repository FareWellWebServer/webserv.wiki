# Co-Work Flow

1. 프로젝트에서 이슈 생성
2. 이슈 `develop`에서 분기하여 브런치 생성
3. 코드 작업
4. `develop`로 PR
5. code review
6. Merge

위 작업 반복.

## Code Convention
[google c++ style guide](https://google.github.io/styleguide/cppguide.html)를 따른다.

## Commit Conventions
### commit의 기준

- commit은 아래 커밋 타입에 맞게 commit들을 분리한다.

### commit의 타입

- FEAT: 기능을 추가 또는 수정
- ENV: 개발 환경을 추가 또는 수정 (eslint 변경, dockerfile 변경 등)
- FIX: 버그를 해결
- DOCS: 문서를 수정 ([README.md](http://readme.md/) 변경, swagger)
- STYLE: 코드 스타일 변경 (prettier, npm run lint 등)
- REFACT: 코드를 리팩토링, 기능은 같고 코드가 변경
- TEST: 테스트 코드를 추가 또는 수정
- MERGE: 풀 리퀘스트 머지할 경우
- CHORE: 단순오타
- WIP: working in process 아직 작업중인 내용

### commit 예시

```
ex)
FIX: 모델 validation 오류 수정
- Book title 제목 default 값 추가
- User intra 최소 길이 0으로 변경

ex)
FEAT: 로그인 기능 추가
- auth/ api 추가

ex)
TEST: bookController 테스트 코드 추가 
- 책 제목에 대한 유효성 테스트 추가
```

## Branch Convention
- master(main): 배포된 가장 최신 브랜치입니다.
- develop: master에 issue브랜치가 머지되기 전에 거쳐가는 브랜치로, issue 브랜치에서 작업한 결과물이 develop 브랜치로 머지됩니다.
- {issue 번호}-{issue title} : 작업이 이뤄지는 이슈의 브런치 (깃허브에서 자동생성해주는 이름 사용)
![image](https://user-images.githubusercontent.com/62806979/210227486-b35ad528-c5ad-46fa-b7eb-9005713cc804.png)