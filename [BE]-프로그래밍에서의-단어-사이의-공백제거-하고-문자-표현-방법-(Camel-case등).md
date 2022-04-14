# Spring snake case to camel case 

##  Jackson을 이용해 스네이크 케이스 json을 카멜 케이스로 역직렬화하기 

> 문제점
- Request Body로 들어온 스네이크 케이스 형태의 변수는 자바의 카멜 케이스로 된 객체와 맵핑이 되지 않는다.
- 예시) request body 와 매칭 되어야 하는 Card 객체
  - JSON을 역직렬화 하려면 ObjectMapper를 사용하는데 `UnrecognizedPropertyException` 이 발생한다.
```json
{
    "user_id": "spring",
    "family_name": "java"
}
```

```java
public class Member {
    String userId;
    String familyName;
}
```

> 직렬화, 역직렬화
- 직렬화(Serialization)
  - 객체를 직렬화하여 전송 가능한 형태로 만드는 것. 
  - 객체 데이터를 연속적인 데이터로 변형하여 Stream을 통해 데이터를 읽도록 해준다.
- 역직렬화(Deserialization)
  - 직렬화된 파일이나 문자열을 다시 객체의 형태로 만드는 것. 
  - 전송된 stream 데이터를 읽어 객체의 형태로 만든다.


## 역직렬화 문제 해결 방법

> Jackson 의존성 추가하기 

```java
implementation 'com.fasterxml.jackson.core:jackson-core:2.13.2'
```

> @JsonProperty 사용하여 필드 맵핑하기
 - @JsonProperty을 사용하여 객체 필드와 JSON의 필드를 맵핑할 수 있다.

```java
public class CardRequest {

	@JsonProperty("sub_title")
    private String subTitle;
	@JsonProperty("user_id")
	private String userId;
}
```

> @JsonName 사용하여 모든 스네이크 필드 맵핑하기
 - @JsonName 사용하여 객체 필드와 JSON의 필드를 한꺼번에 맵핑할 수 있다.

```java
@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)
public class CardRequest {

    private String subTitle;
	private String userId;
}
```
- @JsonName 를 사용하여 스네이크 케이스로 들어온 request body도 문제없이 처리
<img src="https://user-images.githubusercontent.com/55780251/163431342-c8af2d32-0ec1-495e-bf2d-7a047b983017.jpg" width=30%>


> ObjectMapper 구성
- setPropertyNamingStrategy() 사용하여 모든 필드 직렬화 구성 
```java
ObjectMapper objectMapper = new ObjectMapper()
  .setPropertyNamingStrategy(PropertyNamingStrategy.SNAKE_CASE);
User user = objectMapper.readValue(JSON, User.class);
assertEquals("Jackie", user.getFirstName());
assertEquals("Chan", user.getLastName());
```




> 그밖에 여러 case
- Kebab case : 모두 소문자로 하고, 단어 사이는 대시(-)를 이용
- Pascal case : 모든 첫문자를 대문자로 표현. 

- 예시) user ID
  - Kebab case  : user-id 
  - Pascal case : UserId
  - Camel case  : userId
  - Snake case  : user_id

- @JsonName 를 사용하여 케밥 케이스로 들어온 request body도 문제없이 처리
<img src="https://user-images.githubusercontent.com/55780251/163431338-bd643d7d-3829-484e-9093-21aa140f85c9.jpg" width=30%>
