# Git Commit 전략

**모든 추가에 관련된 것은 feat**

> feat. (ex.회원가입) 기능 추가
> 
> 
> edit . 작성된 코드를 수정할 때
> fix. 버그 수정
> docs. 문서 수정
> refactor. 프로덕션 코드 리팩토링
> test. 테스트 코드, 테스트 코드 리팩토링
> 
> save. 현재 작업 중이지만 진행사항을 저장하고자 할 때
> extra. 기타 애매한 행위
> 

### commit 예시)

feat. 로그인 기능 추가 // 요약정보

login.requesdto 추가 // 로그인 기능 추가 하면서 만든 거 상세정보
login.responsedto 추가
login.controller 추가

# 협업 규칙

- 모든 작업은 본인의 브랜치에서만 진행합시다.
- 복잡한 서비스 로직에는 주석을 달아주세요.
- 다른 팀원의 영역을 수정해야 하는 경우 반드시 먼저 양해를 구합시다.
- 자신의 브랜치에서 develop으로 merge할 때 자신의 로컬에서 실행이 잘 되는 걸 확인 후 merge하기
- develop으로 merge할 때 Pull Request방법으로 하기 - 서로가 동의하면은 그때 최종 merge

Pull Request 방법 : [https://github.com/techbook-study/notification/blob/main/PullRequest.md](https://github.com/techbook-study/notification/blob/main/PullRequest.md)

Code Review 방법 : [https://github.com/techbook-study/notification/blob/main/CodeReview.md](https://github.com/techbook-study/notification/blob/main/CodeReview.md)