---
name: spring-api-rules
description: Project conventions for Spring Boot REST API code in this repository (layer dependencies, Command/Query services, DTO naming, port/adapter repositories, Redis keys, exceptions, @Transactional placement). Use when writing, changing or reviewing Java code under src/main/java.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---

# Spring API Development Rules

Standard rules for Spring Boot REST API development in this project.

- Root Package: `com.example.ajouevent_be_v2`
- Java 21 / Spring Boot 4.0.3 / MySQL + Redis

---

## Package Structure

```
com.example.ajouevent_be_v2
├── controller/
│   ├── {Domain}Controller.java
│   └── docs/                         # Swagger interface
├── orchestrator/
│   └── {Domain}Orchestrator.java
├── service/{domain}/
│   ├── {Domain}CommandService.java   # 쓰기 작업
│   └── {Domain}QueryService.java     # 읽기 작업
├── repository/
│   ├── port/{domain}/
│   │   ├── {Domain}RepositoryPort.java    # Service가 주입받는 클래스 (JPA/Bulk 어댑터에 위임)
│   │   └── {Domain}CachePort.java         # 캐시 포트 인터페이스
│   └── adapter/{domain}/
│       ├── {Domain}JpaRepositoryAdapter.java  # JpaRepository 인터페이스
│       ├── {Domain}BulkRepositoryAdapter.java # Bulk JDBC 구현체 (필요시)
│       └── {Domain}CacheAdapter.java          # StringRedisTemplate 구현체
├── scheduler/
│   └── {Purpose}Scheduler.java       # @Scheduled 진입점
├── common/
│   ├── auth/       # @AuthUser, @AuthAdmin, @AuthOptional, JWT 필터
│   ├── discord/    # 디스코드 알림
│   ├── dto/        # SliceResponse, PageResponse, SliceResult, PageResult
│   ├── exception/
│   ├── metrics/    # Micrometer 메트릭
│   ├── trace/      # requestId MDC 필터, TaskDecorator
│   └── util/
├── config/
│   ├── SecurityConfig.java
│   └── properties/                   # {Domain}Properties
├── domain/{domain}/                  # Entity
└── dto/{domain}/
```

---

## Layer Dependency (단방향 엄수)

```
Controller → Orchestrator → CommandService / QueryService → Repository
```

| 규칙 | 내용 |
|------|------|
| Controller | Orchestrator만 호출 — Service 직접 호출 금지 |
| Orchestrator | 같은 도메인 Command/QueryService 호출. 타 도메인은 Orchestrator 레벨에서만 주입 |
| Orchestrator → Orchestrator | 금지 (예외: WebhookOrchestrator → ClubEventOrchestrator / PushOrchestrator / FcmOrchestrator 동기 호출) |
| Service → 타 도메인 Service | 금지 — 반드시 팀 회의 후 결정 |
| Service → Repository | 같은 도메인만. cross-domain 접근 시 ⚠️ 주석 필수 |

---

## Command / Query Service Split

```java
// CommandService — 쓰기 (INSERT / UPDATE / DELETE)
@Service
@RequiredArgsConstructor
public class MemberCommandService {
    // register(), update(), delete() 등 상태 변경 메서드
    // @Transactional은 상태 변경이 있는 메서드에만 선언
}

// QueryService — 읽기 (SELECT)
@Service
@RequiredArgsConstructor
public class MemberQueryService {
    // findById(), getList() 등 조회 전용 메서드 (@Transactional 불필요)
}
```

메서드가 2개 이하이고 모두 같은 성격이면 단일 `{Domain}Service`로 유지 가능.

---

## Controller

```java
@RestController
@RequiredArgsConstructor
public class MemberController implements MemberControllerDocs {

    private final MemberOrchestrator memberOrchestrator;

    @PostMapping("/api/v2/members")
    public ResponseEntity<Void> register(@RequestBody RegisterRequest request, @AuthUser Member member) {
        memberOrchestrator.register(request, member);
        return ResponseEntity.ok().build();
    }

    @DeleteMapping("/api/v2/admin/members/{id}")
    public ResponseEntity<Void> deleteMember(@AuthAdmin Member admin, @PathVariable Long id) {
        memberOrchestrator.deleteMember(admin, id);
        return ResponseEntity.ok().build();
    }
}
```

- `@RequestMapping` 클래스 레벨 사용 금지 — 각 메서드에 **전체 경로** 작성 (예: `@PostMapping("/api/v2/members")`)
- `@RequestBody`, `@CookieValue`, `@PathVariable`, `@RequestParam` 등 **파라미터 레벨 애노테이션은 Docs 인터페이스에서 상속되지 않음** — 구현체 메서드에도 반드시 중복 선언할 것
- **모든 엔드포인트는 `/api/v2/`로 시작**
- 반환 타입은 반드시 `ResponseEntity<T>`
- Service 직접 호출 금지 — Orchestrator만 호출
- `Principal` 사용 금지 — 반드시 `@AuthUser` / `@AuthAdmin` 애노테이션으로 `Member` 객체를 직접 주입받을 것

## 인증 파라미터 애노테이션

컨트롤러에서 로그인 사용자를 `Principal`로 받지 않고, `@AuthUser` / `@AuthAdmin` / `@AuthOptional` 애노테이션으로 `Member` 엔티티를 바로 주입받는다.
내부적으로 `AuthArgumentResolver`가 `SecurityContextHolder`에서 이메일을 꺼내 DB 조회 후 반환한다.
`AuthArgumentResolver`는 `SecurityConfig.addArgumentResolvers()`에 등록되어 있다.

| 애노테이션 | 파일 | 비인증(Anonymous) | 비관리자 | 반환 |
|-----------|------|------------------|---------|------|
| `@AuthUser` | `common/auth/AuthUser.java` | `401` throw | — | `Member` |
| `@AuthAdmin` | `common/auth/AuthAdmin.java` | `401` throw | `403` throw | `Member` |
| `@AuthOptional` | `common/auth/AuthOptional.java` | `null` 반환 | — | `Member?` |

### 사용 기준

| 엔드포인트 성격 | 사용 애노테이션 |
|----------------|----------------|
| 로그인 필수 (일반 사용자) | `@AuthUser` |
| 로그인 필수 (관리자 전용) | `@AuthAdmin` |
| 비로그인도 접근 가능하나 로그인 여부에 따라 동작이 다름 | `@AuthOptional` |

```java
// ✅ 로그인 필수
@GetMapping("/api/v2/members")
public ResponseEntity<MemberInfoResponse> getMemberInfo(@AuthUser Member member) { ... }

// ✅ 관리자 전용
@DeleteMapping("/api/v2/admin/members/{id}")
public ResponseEntity<Void> deleteMember(@AuthAdmin Member admin, @PathVariable Long id) { ... }

// ✅ 비로그인 허용 — null 체크로 분기
@GetMapping("/api/v2/events/{eventId}")
public ResponseEntity<EventDetailResponse> getEventDetail(
    @PathVariable Long eventId,
    @AuthOptional Member member,   // 비인증 시 null
    HttpServletRequest request,
    HttpServletResponse response) { ... }

// ❌ 금지 — Principal 직접 사용
@GetMapping("/api/v2/members")
public ResponseEntity<MemberInfoResponse> getMemberInfo(Principal principal) { ... }
```

### @AuthOptional 사용 시 서비스 분기 패턴

```java
public EventDetailResponse getEventDetail(Long eventId, Member member, ...) {
    if (member == null) {
        // 비인증 사용자 처리 (쿠키/Redis 기반 조회수 등)
        handleAnonymousUser(request, response, event);
    } else {
        // 인증 사용자 처리
        handleAuthenticatedUser(member, event);
    }
}
```

---

## DTO

> **모든 DTO는 Java `record`로 작성. `@Data`/`@Getter` class 사용 금지.**

### 네이밍

| 접미사 | 기준 | 예시 |
|--------|------|------|
| `*Request` | Controller 메서드 파라미터로 직접 사용 (HTTP 요청 입력) | `OauthRequest`, `MemberUpdateRequest` |
| `*Response` | Controller 메서드 반환 타입으로 직접 사용 (HTTP 응답 출력) | `LoginResponse`, `MemberInfoResponse` |
| `*Result` | Controller 메서드 시그니처에 등장하지 않는 내부 결과 전달 | `MemberLoginResult`, `AuthTokenResult`, `GoogleUserInfoResult` |
| `*Command` | Controller 메서드 시그니처에 등장하지 않는 내부 명령 전달 | `SendNotificationCommand` |

- **판단 기준: Controller 메서드의 파라미터/반환 타입에 직접 등장하면 `*Request` / `*Response`, 그 외 레이어 간 내부 전달이면 `*Result` / `*Command`**
- Controller 내부 지역 변수로만 사용하더라도 HTTP I/O 목적이 아니면 `*Result` / `*Command`
- `*Dto` 접미사 사용 금지

### Presentation DTO 조립 책임

> **Service는 `*Response` DTO를 생성하거나 반환하지 않는다. `*Response` 조립은 반드시 Orchestrator에서 수행한다.**

| 레이어 | 책임 |
|--------|------|
| Service | 비즈니스 로직 수행, 도메인 객체(Entity / `*Result`) 반환 |
| Orchestrator | Service 결과를 받아 `*Response` DTO로 조립 후 Controller에 전달 |

이유:
1. **계층 간 책임 분리** — Service는 비즈니스 로직, Orchestrator는 DTO 조립
2. **의존성 방향 유지** — 하위 계층(Service)이 상위 계층의 API 응답 포맷(`*Response`)을 알아서는 안 됨
3. **비즈니스 로직 재사용** — 동일한 Service를 여러 API(다른 응답 포맷)에서 재사용 가능

```java
// ✅ Service — 도메인 객체 반환
public class MemberService {
    public Member findByEmail(String email) { ... }
}

// ✅ Orchestrator — Response 조립
public class MemberOrchestrator {
    public MemberInfoResponse getMemberInfo(Member member) {
        return new MemberInfoResponse(member.getName(), member.getEmail(), member.getMajor());
    }
}

// ❌ 금지 — Service가 Response DTO 생성
public class MemberService {
    public MemberInfoResponse getMemberInfo(Member member) {
        return new MemberInfoResponse(member.getName(), member.getEmail(), member.getMajor());
    }
}
```

### Response — `from()` / `of()`

```java
// 단일 도메인
public record MemberResponse(Long id, String email) {
    public static MemberResponse from(Member member) {
        return new MemberResponse(member.getId(), member.getEmail());
    }
}

// 다중 도메인 조합
public record NotificationDetailResponse(Long id, String title, String email) {
    public static NotificationDetailResponse of(PushNotification n, ClubEvent e, Member m) {
        return new NotificationDetailResponse(n.getId(), e.getTitle(), m.getEmail());
    }
}
```

### Pagination 전달 객체

계층 간 페이지네이션 데이터 전달 시 역할에 따라 구분하여 사용한다.

| 객체 | 용도 | 방향 |
|------|------|------|
| `PageResult<T>` | 페이지 번호 내부 전달 | Service → Orchestrator |
| `SliceResult<T>` | 무한 스크롤 내부 전달 | Service → Orchestrator |
| `PageResponse<T>` | 페이지 번호 API 응답 | Orchestrator → Controller |
| `SliceResponse<T>` | 무한 스크롤 API 응답 | Orchestrator → Controller |

```java
// QueryService — PageResult 반환
public PageResult<Member> getMembers(Pageable pageable) {
    Page<Member> page = memberRepositoryPort.findAll(pageable);
    return new PageResult<>(page.getContent(), page.getNumber(),
        page.getTotalPages(), page.getTotalElements(), page.hasNext(), page.hasPrevious());
}

// Orchestrator — PageResult → PageResponse 변환
public PageResponse<MemberResponse> getMembers(Pageable pageable) {
    PageResult<Member> result = memberQueryService.getMembers(pageable);
    List<MemberResponse> responses = result.result().stream().map(MemberResponse::from).toList();
    return new PageResponse<>(responses, result.currentPage(), result.totalPages(),
        result.totalElements(), result.hasNext(), result.hasPrevious());
}
```

### Request → Entity 변환

> **Request DTO에 `toEntity()` 작성 금지.** 변환 책임은 **CommandService**가 진다.

```java
// ✅ CommandService에서 Builder로 직접 생성
@Transactional
public void register(RegisterRequest request) {
    Member member = Member.builder()
        .email(request.email())
        .password(passwordEncoder.encode(request.password()))
        .name(request.name())
        .build();
    memberRepositoryPort.save(member);
}

// ❌ 금지
public record RegisterRequest(String email, String password, String name) {
    public Member toEntity() { ... }  // DTO가 Entity를 알아서는 안 됨
}
```

---

## API Response Format

| 상황 | 반환 타입 |
|------|-----------|
| 명령 API, 응답 데이터 없음 | `ResponseEntity<Void>` |
| 명령 API, 응답 데이터 있음 | `ResponseEntity<XxxResponse>` |
| 단건 조회 | `ResponseEntity<XxxResponse>` |
| 불리언 확인 | `ResponseEntity<Boolean>` |
| 단순 문자열 반환 | `ResponseEntity<String>` |
| 무한 스크롤 페이지네이션 | `ResponseEntity<SliceResponse<XxxResponse>>` |
| 페이지 번호 페이지네이션 | `ResponseEntity<PageResponse<XxxResponse>>` |
| 소량 전체 목록 | `ResponseEntity<List<XxxResponse>>` |

---

## Entity

```java
@Entity
@Table(name = "member")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@AllArgsConstructor
@Builder
public class Member extends BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    public void updateName(String name) { this.name = name; }  // Setter 금지
}
```

- `@NoArgsConstructor(access = PROTECTED)` 필수
- ID 전략: `GenerationType.IDENTITY`
- **Setter 전면 금지** — 상태 변경은 명시적 메서드

---

## Repository Pattern (Port / Adapter)

```java
// Adapter — JpaRepository 인터페이스 (adapter/{domain}/)
public interface MemberJpaRepositoryAdapter extends JpaRepository<Member, Long> { }

// Port — Service가 주입받는 클래스, 어댑터에 위임 (port/{domain}/)
@Repository
@RequiredArgsConstructor
public class MemberRepositoryPort {
    private final MemberJpaRepositoryAdapter memberJpaRepositoryAdapter;

    public Member save(Member member) { return memberJpaRepositoryAdapter.save(member); }

    public Optional<Member> findById(Long id) { return memberJpaRepositoryAdapter.findById(id); }
}
```

- DB용 `{Domain}RepositoryPort`는 인터페이스가 아니라 **구체 클래스**이다. 인터페이스로 정의하는 포트는 `{Domain}CachePort`뿐이다.
- Service는 `{Domain}RepositoryPort`만 주입받는다. `*JpaRepositoryAdapter`, `*BulkRepositoryAdapter`를 직접 주입받지 않는다.

---

## Feign Client

- 현재 위치: `config/{Domain}FeignClient.java`
- Feign client가 여러 개로 늘어날 경우 `config/feign/` 하위로 분리 예정
- `@EnableFeignClients`는 메인 애플리케이션 클래스에 선언

---

## Redis Cache Port

> **범용 `RedisService` 사용 금지.** 도메인별 포트를 `port/`에 정의하고 `adapter/`에서 `StringRedisTemplate`으로 구현.

```java
// Port (port/{domain}/)
public interface ClubEventCachePort {
    Long getCommittedDelta(Long eventId);
    void evictPopularEvents();
}

// Adapter (adapter/{domain}/)
@Component
@RequiredArgsConstructor
public class ClubEventCacheAdapter implements ClubEventCachePort {
    private static final String COMMITTED_PREFIX = "ClubEvent:committed:";
    private static final String POPULAR_EVENTS_KEY = "ClubEvent:popular-events";

    private final StringRedisTemplate stringRedisTemplate;

    @Override
    public Long getCommittedDelta(Long eventId) {
        String value = stringRedisTemplate.opsForValue().get(COMMITTED_PREFIX + eventId);
        return value != null ? Long.parseLong(value) : null;
    }

    @Override
    public void evictPopularEvents() {
        stringRedisTemplate.delete(POPULAR_EVENTS_KEY);
    }
}

// Service에서 포트 인터페이스만 주입
@Service
@RequiredArgsConstructor
public class ClubEventViewCountService {
    private final ClubEventCachePort clubEventCachePort;
}
```

---

## Redis Key Naming Convention

### 키 구조

```
{도메인} : {목적} : {entityId} : {식별자...}
```

예시:

```
ClubEvent:views:{eventId}
ClubEvent:dedup:{eventId}:u:{email}
ClubEvent:dedup:{eventId}:a:{hash}      # hash = SHA-256(ip|userAgent) 앞 16자
ClubEvent:committed:{eventId}
```

### 규칙

**1. prefix 상수는 어댑터 클래스 상단에 모두 선언한다**

```java
private static final String VIEW_KEY_PREFIX = "ClubEvent:views:";
private static final String DEDUP_PREFIX = "ClubEvent:dedup:";
private static final long DEDUP_TTL_SECONDS = 86400L;
private static final long VIEW_KEY_TTL_SECONDS = 604800L;
```

**2. 키에서 entityId를 파싱하는 로직은 어댑터 안에 둔다**

Service가 `split(":")[n]` 인덱스로 직접 파싱하면 키 형식이 바뀔 때 런타임에 버그가 발생한다.
파싱 책임은 키를 정의한 어댑터가 갖고, Port 메서드는 키 문자열이 아니라 파싱된 ID를 반환한다.

```java
// ❌ 금지 — Service가 키 구조를 직접 알면 안 됨
Long eventId = Long.parseLong(key.split(":")[2]);

// ✅ Port 메서드가 파싱된 ID를 반환
Set<Long> eventIds = clubEventCachePort.scanViewCountIds();

// Adapter 내부 — prefix 상수로 파싱해 키 형식 변경에 자동 대응
ids.add(Long.parseLong(key.substring(VIEW_KEY_PREFIX.length())));
```

**3. SCAN은 스케줄러 flush 대상 조회와 패턴 단위 캐시 무효화에만 허용한다**

현재 허용된 사용처는 `ClubEventCacheAdapter`의 `scanViewCountIds()`(flush 대상 조회)와 `evictTypeEvents()`(페이지·정렬·키워드 조합별 캐시 일괄 삭제)이다.

단순 존재 여부 확인은 `hasKey`(O(1))를 사용한다. SCAN은 O(N)이므로 남용하면 Redis 성능에 영향을 준다.

**4. 모든 Redis 키에는 반드시 TTL을 설정한다**

TTL 없는 키는 Redis 메모리를 영구 점유한다. `setIfAbsent`, `set` 호출 시 항상 TTL 파라미터를 포함한다.

예외: `ClubEvent:dirty`는 의도적으로 TTL을 두지 않는다. 만료되면 DB 반영 대상 목록이 사라지므로, 차감이 끝난 ID를 `SREM`으로 제거해 관리한다.

---

## Exception Handling

모든 예외 클래스는 **`common/exception/{subdomain}/`** 에 위치한다.

```
common/exception/
├── AjouBaseException.java      # 추상 베이스
├── ErrorCode.java              # 인터페이스
├── ErrorResponse.java
├── GlobalExceptionHandler.java
├── auth/                       # 인증 예외
│   ├── AuthErrorCode.java
│   └── AuthException.java
├── common/                     # 도메인 없는 인프라/공통 예외
│   ├── CommonErrorCode.java
│   └── CommonException.java
└── {subdomain}/                # 도메인별 예외 추가 시 여기에
    ├── {Domain}ErrorCode.java
    └── {Domain}Exception.java
```

```java
// ErrorCode 인터페이스
public interface ErrorCode {
    int getStatus();
    String getCode();     // 형식: AE-{DOMAIN}-{ERROR-NAME}
    String getMessage();
}

// 도메인 ErrorCode
@Getter
@AllArgsConstructor
public enum MemberErrorCode implements ErrorCode {
    USER_NOT_FOUND(404, "AE-MEMBER-USER-NOT-FOUND", "사용자를 찾을 수 없습니다.");

    private final int status;
    private final String code;
    private final String message;
}

// 도메인 Exception
public class MemberException extends AjouBaseException {
    public MemberException(MemberErrorCode errorCode) { super(errorCode); }
}
```

---

## @Transactional Rules

### 전제 조건

`open-in-view: false` 설정으로 인해 트랜잭션이 종료되는 순간 영속성 컨텍스트가 닫힌다.
트랜잭션 밖에서 Lazy 연관 필드에 접근하면 `LazyInitializationException`이 발생한다.

**목표: `@Transactional`은 CommandService의 상태 변경 메서드와, 복수 Service 쓰기를 원자적으로 묶는 Orchestrator 메서드에만 선언한다. Orchestrator 조회 메서드는 트랜잭션 없이 동작해야 한다.**

Orchestrator 조회에서 Lazy 로딩이 필요한 경우, Orchestrator에 `@Transactional`을 추가하는 것이 아니라
**QueryService 내에서 JOIN FETCH 또는 IN 절 배치 조회로 선제 해결**한다.

### 레이어별 규칙

| 레이어 | @Transactional | @Transactional(readOnly=true) | 근거 |
|--------|---------------|-------------------------------|------|
| Orchestrator — 복수 Service 원자적 쓰기 | ✅ | ❌ | 같은 DB에 두 번 쓰는 작업을 하나의 트랜잭션으로 묶기 위함 |
| Orchestrator — 단일 Service 위임 쓰기 | ❌ | ❌ | CommandService의 @Transactional로 충분 |
| Orchestrator — 조회 | ❌ | ❌ | Lazy 로딩을 QueryService 내에서 선제 해결 |
| CommandService — 상태 변경 메서드 | ✅ | ❌ | 쓰기 단위 원자성 |
| CommandService — 조회 메서드 | ❌ | ❌ | 조회는 QueryService로 분리 |
| QueryService — 모든 메서드 | ❌ | ❌ | Repository가 자체 트랜잭션으로 실행 |
| 클래스 레벨 (어느 레이어든) | ❌ | ❌ | 의도치 않은 트랜잭션 전파 방지 |

### 이유

- **Orchestrator 복수 쓰기**: 두 개 이상의 CommandService가 같은 DB에 쓰는 작업을 원자적으로 묶어야 할 때 Orchestrator가 Unit of Work 역할을 한다.
- **Orchestrator 단순 위임**: CommandService 하나만 호출하면 해당 CommandService의 `@Transactional`이 이미 원자성을 보장한다.
- **Orchestrator 조회**: Lazy 연관 필드가 필요하면 QueryService 내에서 JOIN FETCH 또는 IN 절 배치 조회로 미리 로드한다. Orchestrator에 `@Transactional`을 추가하면 DB 커넥션을 HTTP 요청 전체에 걸쳐 불필요하게 점유하게 된다.
- **QueryService**: Repository 메서드 자체가 단건 트랜잭션으로 실행되므로 별도 선언 불필요.
- **CommandService**: 상태 변경 메서드에만 선언. 조회 전용 메서드가 섞여 있으면 Command/Query 분리를 재검토.

### 예시

```java
// ✅ Orchestrator — 복수 Service 원자적 쓰기
@Transactional
public void subscribeToTopic(TopicSubscribeRequest request, Member member) {
    Topic topic = topicCommandService.subscribeToTopic(request.topic(), member); // topic_members INSERT
    tokenService.subscribeToTopic(topic, member);  // topic_tokens INSERT — 원자성 필요
}

// ✅ Orchestrator — 단일 Service 위임 쓰기 (@Transactional 없음)
public void cancelLikeEvent(Long eventId, Member member) {
    ClubEvent event = clubEventQueryService.getEventById(eventId);
    ClubEventLike like = clubEventLikeQueryService.getEventLike(event, member);
    clubEventLikeCommandService.cancelLike(event, like); // CommandService @Transactional이 보장
}

// ✅ Orchestrator — 조회 (@Transactional 없음, Lazy는 QueryService에서 해결)
public SliceResponse<ClubEventResponse> getSubscribedEvents(Pageable pageable, Member member) {
    List<Type> types = topicQueryService.getSubscribedTopics(member).stream()
        .map(tm -> tm.getTopic().getType())  // JOIN FETCH로 이미 로드됨
        .toList();
    SliceResult<ClubEvent> result = clubEventQueryService.getEventsByTypes(types, pageable);
    Map<Long, List<String>> images = clubEventQueryService.getImageUrlsByEventIds(
        result.result().stream().map(ClubEvent::getEventId).toList()
    );  // IN 절 배치 조회 — Lazy 접근 없음
    return SliceResponse.from(result, e -> ClubEventResponse.from(e, images.get(e.getEventId())));
}

// ✅ CommandService — 쓰기 메서드에만
@Transactional
public void register(RegisterRequest request) { ... }

// ✅ QueryService — @Transactional 없음
public List<TopicMember> getSubscribedTopics(Member member) { ... }

// ❌ 금지 — Lazy 로딩 회피 목적으로 조회 Orchestrator에 @Transactional 추가
@Transactional(readOnly = true)
public SliceResponse<ClubEventResponse> getTopPopularEvents(Member member) { ... }

// ❌ 금지 — 클래스 레벨
@Transactional
@Service
public class MemberCommandService { ... }

// ❌ 금지 — QueryService에 @Transactional
@Transactional(readOnly = true)
public List<TopicMember> getSubscribedTopics(Member member) { ... }
```

### Lazy 로딩 선제 해결 패턴

Orchestrator 조회에서 Lazy 연관 필드가 필요할 때는 QueryService에서 해결한다.

```java
// ✅ QueryService — JOIN FETCH로 연관 엔티티 선제 로드
@Query("SELECT p FROM PushNotification p JOIN FETCH p.topic WHERE p.member = :member")
Slice<PushNotification> findByMemberWithTopic(@Param("member") Member member, Pageable pageable);

// ✅ QueryService — IN 절 배치 조회로 컬렉션 선제 로드
public Map<Long, List<String>> getImageUrlsByEventIds(List<Long> eventIds) {
    // SELECT ci FROM ClubEventImage ci WHERE ci.clubEvent.eventId IN :eventIds
    // → 단일 쿼리로 N개 이벤트의 이미지 일괄 조회
}
```

### 외부 I/O

**외부 I/O(FCM, 이메일, 외부 API) 절대 트랜잭션 블록 내 포함 금지** — Orchestrator에서 트랜잭션 메서드 호출 이후에 별도로 호출

---

## @Async Rules

- `@Async` 사용 금지 — 이 프로젝트에는 `@EnableAsync` 설정이 없어 선언해도 비동기로 실행되지 않는다.
- 비동기 처리는 용도별 전용 `ThreadPoolTaskExecutor` 빈을 `@Qualifier`로 주입받아 명시적으로 제출한다 (예: `FcmOrchestrator.dispatchClusters()` → `fcmDispatchExecutor`, 빈 정의는 `config/FcmConfig.java`).

---

## Lombok Rules

| 클래스 타입 | 어노테이션 |
|-------------|------------|
| Entity | `@Getter` `@NoArgsConstructor(access = PROTECTED)` `@Builder` `@AllArgsConstructor` |
| Service / Orchestrator / Controller | `@RequiredArgsConstructor` |
| Config / Component | `@RequiredArgsConstructor` |
| DTO | Java `record` — Lombok 불필요 |

> `@Autowired` 필드 주입 금지 — `@RequiredArgsConstructor`로 생성자 주입 필수

---

## Properties

> **하드코딩 금지.** URL, 토큰 키, 사이즈 등은 반드시 `@ConfigurationProperties` 사용.
> 위치: `config/properties/{Domain}Properties.java`

```java
// ✅
@Getter
@Setter
@Component
@ConfigurationProperties(prefix = "ajou.fcm")
public class FcmProperties {
    private String certification;
    private String defaultImageUrl;
    private String redirectionUrlPrefix;
    private String defaultClickActionUrl;
}

// ❌
private static final String DEFAULT_IMAGE_URL = "https://...";
```

---

## Logging (@Slf4j)

> **커스텀 Logger 클래스 작성 금지.** `@Slf4j` (Logback) 사용.
