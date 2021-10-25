## 팀원
- J042_김용진(ISTP)(리더)
- J128_위지원(ENFG)
- J189_정유환(ISFP)
- J207_최유진(INTP)

## 태도
** 눈치주지 않기 ** 

## 시간
- 시간준수는 필수!!
- 일정이 있을 경우 미리 조율

## 협업전략
- 일주일에 최소 2번씩 다른 팀원의 코드를 리뷰
- 팀원의 코드를 매일 읽고 동작과정 파악
- 1주일에 한번씩 돌아가면서 PM역할 수행
- 모든 과정과 결과는 문서화 : github wiki, notion

## CI / CD
- 코드관리 : github 
- 프로젝트 배포 : ncloud 
- 배포 자동화 : jenkins(예정)

## branch전략
- git-flow사용
- branch합칠 때 rebase 이용
- master, dev, 개인브랜치 형태로 구성
- dev브랜치 : 개발시 사용하는 브랜치
- master : release할 때 사용하는 브랜치
- 하루 1PR 필수
- commit할 때 로그 및 불필요한 주석 제거

## 컨벤션
- eslint, prettier, ts, husky(예정)
- 함수형 프로그래밍 지향
- 변수명 : camelCase
- 클래스명 : snake_case
- react 파일이름 :
    * UI : PascalCase + .tsx
    * 로직 : camelCase + .ts
- backend 파일이름 : camelCase
- db : snake_case

## 데모
- 1주일마다 데모 시나리오 작성
- 데모 시나리오대로 개발 진행 예정

