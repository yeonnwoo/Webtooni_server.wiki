### 웹툰 객체와 장르는 다:다 연관관계로 jointable을 두어 1:다, 다:1로 DB 구성
<img src="https://user-images.githubusercontent.com/85449777/131459295-93782f33-a68f-4b14-9a97-d49545c0409e.png" width="400px" height=auto>


하나의 웹툰이 2개의 장르를 가지고 있어 Webtoon 조회시마다 WebtoonGenre 테이블과 Genre 테이블 join하여 데이터 가져옴
- (기존) - 웹툰을 찾아온 뒤 WebtoonGenre 테이블에서 웹툰으로 장르 조회하여 query 2회 발생 및 genre들을 list로 다시 묶어야해서 코드가 복잡함
- (변경) - Querydsl Result Aggregation을 사용하여 webtoon과 함께 해당 웹툰에 대한 장르를 list로 함께 가지고 옴
- (효과) - Query개수 감소 및 코드 단순화



### 기존 코드

<img src="https://user-images.githubusercontent.com/85449777/131461528-c2452eea-641f-4b79-85ad-db431843a225.png" width="450px" height=auto>

<img src="https://user-images.githubusercontent.com/85449777/131461588-c3214f1e-729d-442f-b143-53c0cd7abdd0.png" width="450px" height=auto>


### 개선 후
Query 1회 발생, dto로 mapping하는 과정만 있음

<img src="https://user-images.githubusercontent.com/85449777/131461715-366ec2d1-9370-45f2-b4be-e71077be88db.png" width="450px" height=auto>
<img src="https://user-images.githubusercontent.com/85449777/131461762-a084890b-b101-4f5b-9823-f65e87669414.png" width="450px" height=auto>


### 비교
응답 속도상으로는 큰 차이가 없으나 웹툰 데이터가 늘어난다면 속도에서 이점을 가질 것으로 생각됨
<img src="ttps://user-images.githubusercontent.com/85449777/131462332-ce36d739-e223-4432-8f0c-b01da5503104.png" width="600px" height=auto>

