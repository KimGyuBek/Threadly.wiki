# Controller에서 Swagger 설정을 분리하여 인터페이스로 관리

## 개요

- `REST API`의 문서화를 위해서 Swagger를 사용하고 있다. 일반적인 방법으로 `Controller`에 직접 Swagger 어노테이션을 추가하는 방식을 사용하지만,
  안그래도 복잡한 `Controller`의 코드가 Swagger 어노테이션의 추가로 더욱 복잡하고 지저분해지는 단점이 있다.
- 이를 개선하기 위해 Swagger 어노테이션을 별도의 인터페이스로 분리 후 `COntroller`에서는 해당 인터페이스를 구현하는 방식을 사용하면 Swagger 설정과 `Controller`
  가 분리되어 코드가 전체적으로 깔끔해진다.

---

## 기존 방식

- `Controller`에서 Swagger 설정을 위한 어노테이션을 포함하여 코드가 매우 복잡하고 가독성이 떨어지게 된다

<details>
<summary>예시</summary>

```java
//FollowController.java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/follows")
@Tag(name = "팔로우 API", description = "팔로우/언팔로우 및 관계 관리 API")
public class FollowController {

  private final FollowCommandUseCase followCommandUseCase;
  private final FollowQueryUseCase followQueryUseCase;

  @Operation(
      summary = "사용자 팔로우",
      description = """
          다른 사용자를 팔로우합니다.
          
          - 공개 계정: 즉시 팔로우 관계가 성립됩니다.
          - 비공개 계정: 팔로우 요청이 전송되며, 상대방의 승인이 필요합니다.
          
          ### 팔로우 상태
          - `APPROVED`: 팔로우 성공 (공개 계정)
          - `PENDING`: 팔로우 요청 대기 중 (비공개 계정)
          """
  )
  @ApiResponses(value = {
      @ApiResponse(
          responseCode = "200",
          description = "팔로우 성공 또는 팔로우 요청 전송",
          content = @Content(
              mediaType = "application/json",
              schema = @Schema(implementation = FollowUserApiResponse.class),
              examples = @ExampleObject(
                  name = "팔로우 성공 응답 예시",
                  value = """
                      {
                        "followId": "follow-12345",
                        "followerId": "user-123",
                        "followingId": "user-456",
                        "status": "APPROVED",
                        "createdAt": "2024-11-09T10:30:00"
                      }
                      """
              )
          )
      ),
      @ApiResponse(responseCode = "400", description = "잘못된 요청 (자기 자신을 팔로우하려는 경우 등)", content = @Content),
      @ApiResponse(responseCode = "401", description = "인증 실패", content = @Content),
      @ApiResponse(responseCode = "404", description = "팔로우하려는 사용자를 찾을 수 없음", content = @Content),
      @ApiResponse(responseCode = "409", description = "이미 팔로우 중이거나 요청이 대기 중", content = @Content)
  })
  @PostMapping()
  public ResponseEntity<FollowUserApiResponse> followUser(
      @io.swagger.v3.oas.annotations.parameters.RequestBody(
          description = "팔로우 요청 정보",
          required = true,
          content = @Content(
              schema = @Schema(implementation = FollowRequest.class),
              examples = @ExampleObject(
                  name = "팔로우 요청 예시",
                  value = """
                      {
                        "targetUserId": "user-456"
                      }
                      """
              )
          )
      )
      @RequestBody FollowRequest request,
      @Parameter(hidden = true) @AuthenticationPrincipal JwtAuthenticationUser user
  ) {
    return ResponseEntity.ok()
        .body(followCommandUseCase.followUser(request.toCommand(user.getUserId())));
  }
//  ...
}
```

</details>


---

## 개선 방식

- `Controller`에 포함되어 있던 Swagger 관련 설정 코드를 별도의 `API` 인터페이스를 생성하여 구현한다.
- `Controller`에서는 해당 `API` 인터페이스를 그대로 구현하기만 하면 되며, 기존과 동일하게 Swagger 설정이 동작하게된다.

### 디렉토리 구조

```
follow (예시)
├── controller
    ├── FollowController.java (구현체)
    └── api
        └── FollowApi.java (인터페이스)
```

### 예시 코드

```java
//FollowApi.java
@Tag(name = "팔로우 API", description = "팔로우/언팔로우 및 관계 관리 API")
public interface FollowApi {

  @Operation(summary = "사용자 팔로우", description = "다른 사용자를 팔로우합니다. 비공개 계정의 경우 팔로우 요청이 전송됩니다.")
  @ApiResponses(value = {
          @ApiResponse(responseCode = "200", description = "팔로우 성공 또는 팔로우 요청 전송",
                  content = @Content(schema = @Schema(implementation = FollowUserApiResponse.class)))
  })
  @PostMapping()
  ResponseEntity<FollowUserApiResponse> followUser(
          @RequestBody FollowRequest request,
          @Parameter(hidden = true) @AuthenticationPrincipal JwtAuthenticationUser user);
//  ...

```

```java
//FollowController.java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/follows")
public class FollowController implements FollowApi {

  private final FollowCommandUseCase followCommandUseCase;
  private final FollowQueryUseCase followQueryUseCase;

  /**
   * 사용자 팔로우 요청
   *
   * @param request
   * @param user
   * @return
   */
  @PostMapping()
  public ResponseEntity<FollowUserApiResponse> followUser(
          @RequestBody FollowRequest request,
          @AuthenticationPrincipal JwtAuthenticationUser user
  ) {
    return ResponseEntity.ok()
            .body(followCommandUseCase.followUser(request.toCommand(user.getUserId())));
  }
```

---

## 고려사항

### 클래스 파일 수가 증가한다.
- 기존에는 `Controller`에 Swagger 어노테이션을 모두 구현했지만, 인터페이스(`API`)로 분리하면서 파일 수가 기존의 방식보다 2배 늘어나게 된다.
- `Controller`가 많은 도메인의 경우, 그만큼 `API` 인터페이스도 많이 존재해야한다.
- 예시
```
post
 ├── controller (구현체)
    ├── PostCommentController.java
    ├── PostCommentLikeController.java
    ├── PostController.java
    ├── PostImageUploadController.java
    ├── PostLikeController.java
    ├── PostSearchController.java
    └── api (인터페이스)
        ├── PostApi.java
        ├── PostCommentApi.java
        ├── PostCommentLikeApi.java
        ├── PostImageUploadApi.java
        ├── PostLikeApi.java
        └── PostSearchApi.java
```

그럼에도 불구하고, Swagger 설정을 인터페이스로 분리하는 방식이 다음과 같은 이유로 충분한 가치가 있다.
- `Controller`가 간결해지고 가독성이 높아진다.
- Swagger 문서 관리가 일관되고 유지 보수가 쉬워진다.
- 테스트 및 변경에 유연하고, API 명세 변경 시 `Controller` 수정이 불필요하다.
 
> 결국 **파일 수의 증가로 인한 단점보다 얻는 이익이 훨씬 크다.**