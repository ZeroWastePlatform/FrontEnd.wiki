# branch 관리(git-flow)

## 브랜치 종류
- main : 실제 서비스하는 배포버전이 들어가는 브랜치로, 이후 배포가 진행되면 커밋에 태그도 포함할 예정
- develop : 개발할때 사용되는 주 브랜치로 기능 개발은 모두 이 브랜치에 병합된다 
- feature : 기능 개발시 사용되는 브랜치로 이슈단위로 작업을할때 사용한다
- fix : 배포이후 급하게 발견된 오류사항등을 처리하기 위해 사용한다.

## 브랜치 네이밍
- feature/[지라 이슈티켓]-[제목]식으로 작성하면 됩니다.
- 예시는 다음과 같습니다 (feature/ZERO-3-mainpage)

## ci/cd
- github action 을 이용하여 **npm test**, **npm run build** 명령어가 정상실행되어야 merge 할수 있도록 하였습니다.
- 만약 실패할경우, pr이 자동으로 닫히게 설정해두어서 혹시 실패한다면 로컬에서 해당 명령어를 체크해보시면 됩니다.
- netlify 이용하여 main 브랜치 병합시 자동 배포되도록 설정해두었습니다.

## 기타 
- 병합에 사용한 feature 혹은 fix 브랜치는 반드시 삭제해주세요.
- fix 브랜치는 1.0버전 배포이후 생성할 예정입니다.

## 참고 레퍼런스
[헤이딜러 개발팀 모두가 행복한 개발/PR관리 방법 7가지](https://medium.com/prnd/%ED%97%A4%EC%9D%B4%EB%94%9C%EB%9F%AC-%EA%B0%9C%EB%B0%9C%ED%8C%80-%EB%AA%A8%EB%91%90%EA%B0%80-%ED%96%89%EB%B3%B5%ED%95%9C-%EA%B0%9C%EB%B0%9C-pr%EA%B4%80%EB%A6%AC-%EB%B0%A9%EB%B2%95-7%EA%B0%80%EC%A7%80-1d4cd5d091f0)

[우린 Git-flow를 사용하고 있어요](https://techblog.woowahan.com/2553/)