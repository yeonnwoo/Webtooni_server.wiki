## 베스트 리뷰어 query 최적화
#### queryDsl 사용 / Jmeter로 부하 테스트 진행
##### query - review 작성한 개수가 많은 user와 user가 작성한 review 개수, review의 like 수를 조회
- (기존) - 작성한 review가 가장 많은 user를 내림차순으로 가져와 user로 리뷰를 찾아와 루프돌며 like수 합산
- (변경) - user/reivew개수/like개수 한 번에 조회하는 query로 변경
- (효과) - 부하 테스트에서 기존 응답속도 1250msec에서 395로 개선

- 나쁜 냄새가 나는 코드를 지속적으로 리팩토링합니다.
#### <기존>
<img src="https://user-images.githubusercontent.com/85449777/129854927-b9350fc7-2cb2-4e52-b2e5-e6602150dcb5.png" width="60%">

<img src="https://user-images.githubusercontent.com/85449777/129858446-d058eb70-703f-4582-b0ca-7aafc824ad11.png" width="35%">

![image](https://user-images.githubusercontent.com/85449777/129857386-9fa7fb54-6c95-4faf-83c2-c7f1ae4ea463.png)
![image](https://user-images.githubusercontent.com/85449777/129857311-4b2cee63-ef13-4e95-ab7a-5fdf9452b1cb.png)

#### <변경 후>
<img src="https://user-images.githubusercontent.com/85449777/129854357-9a5b78c0-9dc8-44b1-9341-47ad1a8e2eb3.png" width="60%">

![image](https://user-images.githubusercontent.com/85449777/129857386-9fa7fb54-6c95-4faf-83c2-c7f1ae4ea463.png)
![image](https://user-images.githubusercontent.com/85449777/129856643-98e37348-96ed-4428-9d04-3cf5913d833c.png)
