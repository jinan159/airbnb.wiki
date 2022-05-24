## 브랜치 전략
![image](https://user-images.githubusercontent.com/45728407/169964836-d6b2bb27-3828-4bcd-b7df-2313a3b55383.png)

> ① feature 브랜치 생성시에는 항상 `최신 소스` 를 기준으로 생성한다.<br>
> 만약 기존에 작업중인 feature 가 `과거 소스` 기준이라면, `최신 소스` 기준으로 rebase 후 Merge 한다.
> - 작업흐름
>   - 1. feature 개발
>   - 2. 개발 완료 후 테스트
>   - 3. 자신이 feature 브랜치를 생성한 이후, `fe` 또는 `be` 브랜치에 반영된 내용이 있는지 확인
>     - 있음) feature 브랜치를 `fe` 또는 `be` 브랜치 기준으로 **rebase** 후 merge(내부 PR)
>     - 없음) `fe` 또는 `be` 브랜치로 merge(내부 PR)
> 
> ② 배포 진행 시, `FE` 또는 `BE` 브랜치에서, `deploy-fe` 또는 `deploy-be` 로 Squash Merge<br>
> (fe 팀 배포가 필요할 경우 `deploy-fe` 로 PR 해주시면, be 에서 Squash Merge 하여 운영 서버에 반영할 예정)

<!--
![branch flow](https://user-images.githubusercontent.com/77577858/169772571-14e19d7f-e4d2-4825-88c3-0662ef6c5d45.jpg)
-->
## 커밋 컨벤션
|태그 이름|설명|
|:-:|:-:|
|feat|새로운 기능을 추가할 경우|
|fix|버그를 고친 경우|
|design|커다란 API 변경의 경우|
|!BREAKING CHANGE|새로운 기능을 추가할 경우|
|!HOTFIX|급하게 치명적인 버그를 고쳐야하는 경우|
|style|코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
|refactor|프로덕션 코드 리팩토링|
|comment|필요한 주석 추가 및 변경|
|docs|문서를 수정한 경우|
|test|테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X)|
|chore|빌드 테스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X)|
|rename|파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우|
|remove|파일을 삭제하는 작업만 수행한 경우|
## 좋은 커밋 메시지의 7가지 규칙
* 제목과 본문을 빈 줄으로 분리한다.
* 제목은 50자 이내로 쓴다.
* 제목을 영어로 쓸 경우 첫 글자는 대문자로 쓴다.
* 제목에는 마침표를 넣지 않는다.
* 제목을 영어로 쓸 경우 동사원형(현재형)으로 시작한다.
* 본문을 72자 단위로 줄바꿈한다.
* 어떻게 보다 무엇과 왜를 설명한다.