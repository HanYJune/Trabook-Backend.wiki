유저 관리 서버와 상호작용을 하기 위해 RestTemplate을 사용했습니다. 

```java
public User getUserInfo(long userId) {

    URI uri = UriComponentsBuilder
            .fromUriString("http://34.118.151.117:4060")
            .path("/auth/fetch-user")
            .queryParam("userId",userId)
            .encode(Charset.defaultCharset())
            .build()
            .toUri();
    RestTemplate restTemplate = new RestTemplate();

    ResponseEntity<userInfoDTO> result = restTemplate.getForEntity(uri, userInfoDTO.class);
    System.out.println(result.toString());
    return result.getBody().getUser();
}
```

**[문제]** : 에러발셍 - HttpMessageConversionException

에러 발생 지점: 유저 관리 서버에서 json형식으로 데이터를 받아오는데 이를 User class로 역직렬화를 하는 과정에서 오류 발생하였습니다. 

**[해결방식]**

원인을 파악하기 위하여 RestTemplate의 getEntity() 메소드 구현 코드를 분석하여 다음을 파악하였습니다.

- RestTemplate의 getEntity() 메소드 구현 코드를 분석하여 Jackson을 활용함을 파악
- Jackson의 동작 방식을 분석하여 기본 생성자가 필요하고, 접근  제어자와 상관없이 값을 주입하는 reflection을 사용함을 파악

**[해결책]**

타 서버에서 받은 객체를 그대로 클라이언트에게 다른 객체와 dto에 담아서 보내는 과정이기 때문에 불변성을 위하여 private으로 기본 생성자를 선언하여 해결하였습니다.