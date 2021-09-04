### 공통
1. createDate  : 생성 날짜 <br>
 
  ※ 기본적으로 댓글,글,리뷰 등 글을 쓰는 곳에는 생성 날짜가 공통으로 들어갑니다.

### User (=사용자)
1. userName : 유저 닉네임
2. userEmail : 유저 이메일
3. userImg : 유저 프로필
4. userGrade : 유저 등급

### Webtoon
1. toonTitle : 웹툰 제목
2. toonAuthor : 웹툰 작가
3. toonContent : 웹툰 설명
4. toonImg : 웹툰 썸네일
5. toonWeekday : 연재 요일 -> 완결작은 null값입니다
6. realUrl  : 실제 웹툰 사이트 링크
7. toonAge : 웹툰 시청 가능 연령층
8. toonFlatform : 웹툰 실제 플랫폼 (네이버 or 카카오)
9. finished : 완결 여부 
10. toonAvgPoint : 웹툰의 평균 별점
11. totalPointCount : 총 별점 개수
12. reviewCount : 총 리뷰 개수

### review
1. reviewContent : 리뷰 내용
2. userPointNumber: 유저가 준 별점
3. likeCount : 해당 리뷰의 좋아요 총 수
4. createDate : 생성 날짜


### Talk board
1. talkPostTitle :게시글 제목
2. talkPostContent: 게시글 내용
3. createDate : 생성 날짜
4. talkComment : 댓글 내용

