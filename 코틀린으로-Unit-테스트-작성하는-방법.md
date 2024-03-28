
자바에서 코틀린으로 변경하는 과정에서 테스트 코드를 다시 작성할 때, 코틀린 테스트 라이브러리를 잘 활용하기 정리했다.

우선 코틀린 진영에는 자바에서의 JUnit과 코틀린의 Kotest등을 활용해서 테스트 코드를 작성한다.

JUnit과 Kotest를 고민하던 중, Kotest의 경우 테스트 작성 시 좀 더 직관적인 코드 작성이 가능하다는 점에서 선택하게 됐다.

## Kotest

Kotest는 코틀린으로 작성된 테스트 프레임워크이다.

Kotest는 여러개의 하위 프로젝트로 나뉘어 관리되고 있다.
* Test Framework
* Assertions library
* Property Testing

Kotest는 junit 기반으로 작성되어 있다.

### gradle

Kotest를 사용하기 위해 gradle 의존성을 추가해줘야 한다.

```
testImplementation("io.kotest:kotest-runner-junit5:$version")  // Test Framework
testImplementation("io.kotest:kotest-assertions-core:$version") // Assertions Library
testImplementation("io.kotest:kotest-property:$version") // 
```

### 작성 방법

일반적인 JUnit을 활용해 given, when,then 스타일로 작성한 테스트 코드는 다음과 같다

```java
public class UserAuthorityGetServiceTest{

    @MockBean
    private UserReader userReader;

    private UserAuthorityGetService useAuthorityGetService = new UserAuthrotiyGetService(userReader, ...);

    @Test
    @DisplayName("사용자 권한을 조회한다.")
    void getUserAuthority(){
        // given
        Long userId = 1L;
        User user = new User(userId, ...);
        BDDMockito.given(userReader.readByUserId(userId)).willReturn(user);
        // when
        UserAuthorityInfoResponse authority = userAuthorityGetService.getUserAuthority();
        // then
        Assertions.assertThat(authority.getAuthority()).isEqualTo(user.getAuthority());
}
```

Kotest의 [Behavior Spec](https://kotest.io/docs/framework/testing-styles.html#behavior-spec)을 이용하면 given, when, then을 이용해 좀 더 직관적인 테스트 코드 작성이 가능하다

```kotlin
class UserAuthorityGetServiceTest: BehaviorSpec({
    val userReader = mockk<UserReader>()
    val userUtils = mockk<UserUtils>()

    val userAuthorityGetService = UserAuthorityGetService(userReader, userUtils)

    given("사용자의 권한을 조회를 "){
        val userId : Long = FixtureMonkeyUtils.getJavaTypeBasedFixtureMonkey().giveMeOne()
        val user: User = FixtureMonkeyUtils.getKotlinBasedFixtureMonkey().giveMeOne()
        every { userUtils.getIdFromAccessUser() } returns userId
        every { userReader.readByUserId(userId) } returns user
        `when`("정상적으로 요청하면"){
            val response = userAuthorityGetService.getUserAuthority()
            then("요청한 사용자의 권한을 반환한다."){
                response.authority shouldBe userAuthority.authority
            }
        }
    }
})
```

## Mockk


## FixtureMonkey

