## 문제 상황

- gateway는 JWT 토큰의 유효성을 검사하고 토큰에서 사용자 정보를 추출해 헤더에 담아 각 마이크로 서비스로 전달함
- 서비스의 신뢰성과 보안 유지를 위해서, FeignClient를 사용하여 헤더로 들어온 사용자 정보를 Auth 서비스에서 검증하는 과정이 필요함
- 해당 검증 로직은 모든 API 수행 전에 필수적으로 수행해야 하므로, 중복 코드를 방지하고 통일된 방식으로 처리하기 위해 Interceptor 방식을 사용
- Interceptor 구현 후 아래와 같은 로그 확인

```java
The dependencies of some of the beans in the application context form a cycle:

┌─────┐
|  userCheckInterceptor defined in file [C:\Users\alswj\OneDrive\문서\git\takeit\order-service\build\classes\java\main\com\takeit\order\application\interceptor\UserCheckInterceptor.class]
↑     ↓
|  com.takeit.order.infrastructure.client.UserClient
↑     ↓
|  org.springframework.boot.autoconfigure.web.servlet.WebMvcAutoConfiguration$EnableWebMvcConfiguration
↑     ↓
|  webConfig defined in file [C:\Users\alswj\OneDrive\문서\git\takeit\order-service\build\classes\java\main\com\takeit\order\config\WebConfig.class]
└─────┘
```

## 원인

1. UserCheckInterceptor는 사용자 검증을 위해 UserClient를 사용함
2. UserClient는 FeignClient를 연결하는 interface로, Spring boot의 FeignClientConfiguration이 내부적으로 WebMvcAutoConfiguration 관련 설정을 사용함
3. WebMvcAutoConfiguration는 Spring boot에서 제공하는 자동 구성 클래스로, Spring MVC의 기본 설정(HandlerMapping, HandlerAdapter)을 초기화함
    
    → @Configuration 클래스를 자동으로 탐색+WebMvcConfigurer 인터페이스를 구현한 클래스 감지
    
4. WebConfig는 WebMvcConfigurer를 구현한 구현체로, 3번 과정에서 WebMvcAutoConfiguration가 Configuration 클래스를 탐색할 때 감지됨
5. WebConfig는 UserCheckInterceptor를 등록 및 초기화하며 위 과정 반복

## 가능한 해결 방법

1. 의존성이 생기는 부분에 @Lazy를 추가해 지연 로딩되도록 설정
2. WebConfig에 @Configuration 대신 @Bean을 사용해 초기화 시점을 조정

## 해결 과정

- UserCheckInterceptor에서 UserClient를 초기화할 때 @Lazy를 설정

```java
@Component
public class UserCheckInterceptor implements HandlerInterceptor {
	private final UserClient userClient;

	public UserCheckInterceptor(@Lazy UserClient userClient) {
		this.userClient = userClient;
	}

	@Override
	public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
		String username = request.getHeader("X-Username");
		String role = request.getHeader("X-Role");

		UserDto userDto = userClient.getUser(username);
		if (!role.equals(userDto.role())) {
			response.sendError(HttpServletResponse.SC_FORBIDDEN, "Forbidden");
			return false;
		}

		response.addHeader("X-UserId", userDto.id().toString());

		return true;
	}
}
```

- UserCheckInterceptor가 UserClient를 참조해서 초기화하려고 하지만, Spring은 UserClient를 즉시 초기화하지않고 프록시 객체를 생성함
    - 프록시 객체는 실제 UserClient가 필요한 시점에 초기화를 수행(지연 로딩)

**→ 실제로 UserClient가 호출되는 시점에는 이미 다른 Bean들이 모두 초기화된 상태가 되어 순환 의존성이 발생하지 않음**