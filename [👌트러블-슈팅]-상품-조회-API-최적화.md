**문제 상황**

- 한정판 상품 오픈 시, 상품 조회와 주문 요청에 대량의 트래픽 발생
    
    → 데이터베이스 부하 증가와 응답 속도 저하 발생 가능성 고려
    

**해결 방안**

Redis를 사용한 캐싱 도입

- **장점**
    - 고속의 In-Memory 데이터 저장으로 조회 속도 향상.
    - 읽기 부하를 분산하여 DB 성능 개선.
    - TTL(Time-To-Live)을 설정해 캐시된 데이터의 유효기간 관리 가능.
- **단점**
    - 데이터 갱신 및 일관성 관리 필요

**구현**

```java
// ProductService.class
// 상품 조회 로직
public ProductDetailResponse getProduct(UUID productId) {
      Product product = productRedisService.getProduct(productId);
      if(product == null) {
          product = productRepository.findByUuidAndIsDeletedFalse(productId).orElseThrow(
                  () -> new CustomException(ErrorCode.PRODUCT_NOT_FOUND)
          );

          productRedisService.saveProduct(product);
      }

      return ProductDetailResponse.from(product);
  }
    
// ProductRedisService.class
// redis에 상품 정보 저장하는 로직
public void saveProduct(Product product) {

    ~~~
   
    if (product.getCloseTime() != null) {
        long expireSeconds = Duration.between(LocalDateTime.now(), product.getCloseTime()).getSeconds();

        if (expireSeconds > 0) {
            redisTemplate.expire(key, Duration.ofSeconds(expireSeconds));
        } else {
            redisTemplate.expire(key, Duration.ofDays(30));
        }
    }
}
```

- 상품 조회 시 Redis로부터 상품 정보를 가져오고 Redis에 존재하지 않을 경우에 DB에서 조회 후 Redis에 저장
- 사용되지 않는 데이터가 Redis에 남아있는 것을 방지하기 위해 expire 설정

**결과 요약** 

**✅ 응답 속도 (Average)**

| 동시 요청수 | 캐싱 전 | 캐싱 후 | ⬆️ 개선율 |
| --- | --- | --- | --- |
| 100 | 218 | 73 | 66.51% |
| 1000 | 1097 | 603 | 45.05% |

**✅ 처리량 (Throughput)**

| 동시 요청수 | 캐싱 전 | 캐싱 후 | ⬆️ 개선율 |
| --- | --- | --- | --- |
| 100 | 333.8/sec | 599.9/sec | 79.88% |
| 1000 | 808.4/sec | 1336.0/sec | 65.35% |



<aside>

> 🔥
**평균 응답 속도 약 55% 개선 / 처리량 약 72% 개선**

</aside>