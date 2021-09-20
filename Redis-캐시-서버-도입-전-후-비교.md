## 0. 캐싱 대상
### 자주 조회되지만, 업데이트가 빈번하게 일어나지 않는 베스트 리뷰어 웹툰, webtooniverse/네이버/카카오 웹툰 랭킹 기능
<br>

## 1. 스케쥴러를 사용하여 매일 자정 Cache를 초기화<br>

```java
@EnableScheduling
@Configuration
@RequiredArgsConstructor
public class Scheduler {

    private final RedisTemplate redisTemplate;
    private final WebtoonService webtoonService;

    @Scheduled(cron = "0 0 0 * * *")
    public void redisConnectionTest() {
        //redis cache 삭제
        redisTemplate.delete("bestReviewerWebtoon");
        redisTemplate.delete("WeeklyTotalRankV2");
        redisTemplate.delete("naverRank");
        redisTemplate.delete("kakaoRank");

        //caching
        BestReviewerWebtoonResponseDto bestReviewerWebtoon = webtoonService
            .getBestReviewerWebtoon();
        Set<RankTotalResponseDto> monthTotalRank = webtoonService.getWeeklyTotalRank();
        List<PlatformRankResponseDto> monthNaverRank = webtoonService.getNaverRank();
        List<PlatformRankResponseDto> monthKakaoRank = webtoonService.getKakaoRank();
    }
}
```

<br>

## 2. 서버간 캐시 데이터를 통합하여 사용하기 위해 Global Cache 전략 사용
<br>

## 3. 캐싱 전후 비교
![image](https://user-images.githubusercontent.com/50096655/132450616-dc34d629-70d7-4d1e-a15d-1f34f9c3858c.png)

### 결과: TPS 가 약 1.5배 상승, 총 응답 시간은 약 1.6배 정도 감소
<br>

## 4. RDS CPU 사용량 절반 이상 감소

![image](https://user-images.githubusercontent.com/50096655/132450787-56e9ee6d-ef91-4638-b0ab-14d1fd7e0792.png)