## Major Bug
- 이미지 크기변경 트리거 몇개가 적용이 안됨 (making)
- 태그를 클릭한 이후 검색기능이 안됨 (main)
- 회원탈퇴 안됨 (resign)
- ~~게임에서 하나의 사진을 계속 클릭하면 넘어가 지지 않는 문제 (이벤트핸들러 중복 문제) (game)~~

## minor Bug
- 드롭박스 요소 글자를 클릭해야 버튼이 클릭됨 (common header)
- ~~통계 svg 잘리는 문제(통계방법 수정) (ranking)~~
- ~~통계에서 한글자씩 검색할때마다 페이지 새로 보여줌 (ranking)~~
- ~~통계에서 검색하면 모달이 그대로 보여짐 (ranking)~~
- 404에서 새로고침됨 (not found)
- ~~통계페이지에서 내설정창 안가짐 (ranking + common header)~~
- 홈화면에서 검색이나 태그 누르고 로고 클릭했을 때 기본 화면으로 돌아가지지 않음 (main)
- ~~공백 입력 시 댓글 작성 안되게 처리 (ranking)~~

## 수정사항
- 태그 상위 10개만 보여지도록 수정 (main)
- ~~통계에 50대 추가 (ranking)~~
- 게임 추가에서 태그 여러개 넣을 수 있도록 수정(making)
- 로그인할때 페이지 유지 
- 데이터베이스 url저장관련 변경
- 메인 페이지 inputWord searchWord - 하나만 쓰면서 검색결과를 보여주고 나서 searchword를 초기화 (main)
- ranking 리스트 pagination 기능 추가 (ranking)

## css 수정사항
- 1440px 단위로 맞춰서 수정
- ~~게임 이미지 비율맞춰서 수정 (game)~~
- 공유하기 호버로 변경 or 속도 최적화 (main)
- 통계 파이차트 애니메이션 추가 (ranking)
- 통계 text 넣기 (ranking)

## 추가업무
- 각자 리팩터링 할 수 있으면 하자
