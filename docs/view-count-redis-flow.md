# 조회수 Redis 처리 흐름

## 개요

조회수는 Redis에 누적한 뒤 스케줄러가 3분마다 DB에 일괄 반영하는 구조다.
핵심 패턴은 세 가지다.

- **Dedup Key**: 회원/비회원 중복 조회를 TTL 기반으로 차단
- **Dirty Set 패턴**: 조회수가 증가한 공지사항 ID만 추적해 불필요한 DB 접근 제거
- **Read-Write-Subtract**: DB 반영 후 Redis 카운터에서 반영분만 차감해 배치 중 유입된 조회수 보존

flush는 **한 인스턴스에서만 실행된다는 전제**로 동작한다. 자세한 내용은 [멱등성 보장 범위와 한계](#멱등성-보장-범위와-한계)를 참고한다.

---

## Redis 키 구조

| 키 패턴 | 자료구조 | TTL | 용도 |
|---|---|---|---|
| `ClubEvent:dedup:{eventId}:u:{email}` | String | 24시간 | 회원 중복 조회 방지 |
| `ClubEvent:dedup:{eventId}:a:{hash}` | String | 24시간 | 비회원 중복 조회 방지 (IP+UA SHA-256 앞 16자) |
| `ClubEvent:views:{eventId}` | String | 7일 (안전장치) | 조회수 누적 카운터 |
| `ClubEvent:dirty` | Set | 없음 (SREM으로 관리) | 조회수가 증가한 eventId 목록 |
| `ClubEvent:committed:{eventId}` | String | 10분 | DB 커밋 완료 대기 delta (멱등성용) |

---

## Phase 1 — 조회 요청 시 (increment_view.lua)

### Redis 장애 시 동작

조회 요청 경로의 조회수 증가는 Redis 장애가 나도 예외를 던지지 않는다. 경고 로그만 남기고 증가를 건너뛰므로 공지 조회 자체는 정상 응답하지만, 그동안의 조회수는 집계되지 않는다.
반대로 스케줄러 전용 메서드는 실패를 그대로 전파한다. 실패를 빈 값으로 처리하면 `committed` 표식이 누락되어 이중 반영될 수 있기 때문이다.

### 전제 상황

> 회원 A(`a@ajou.ac.kr`)와 비회원 B(`IP: 1.2.3.4, UA: Mozilla/5.0`)가 공지사항 ID `42`번을 조회한다.

### 회원 A 최초 조회

Java(`executeIncrementView`)가 Lua Script를 호출한다.

```
KEYS[1] = "ClubEvent:dedup:42:u:a@ajou.ac.kr"
KEYS[2] = "ClubEvent:views:42"
KEYS[3] = "ClubEvent:dirty"
ARGV    = ["86400", "42", "604800"]
```

Lua(`increment_view.lua`) 내부 실행:

```
SET ClubEvent:dedup:42:u:a@ajou.ac.kr 1 NX EX 86400  → OK (isNew = true)
INCR ClubEvent:views:42                               → 1
SADD ClubEvent:dirty 42                               → 1
EXPIRE ClubEvent:views:42 604800
return 1
```

### 회원 A 재조회 (24시간 이내)

```
SET ClubEvent:dedup:42:u:a@ajou.ac.kr 1 NX EX 86400  → nil (이미 존재, NX 실패)
→ 이후 명령 실행 안 함
return 0
```

### 비회원 B 조회

`IP + UA`를 SHA-256 해시한 뒤 앞 16자를 사용한다 (`ab12cd34ef56ab12`).

```
SET ClubEvent:dedup:42:a:ab12cd34ef56ab12 1 NX EX 86400  → OK
INCR ClubEvent:views:42                                   → 2
SADD ClubEvent:dirty 42                                   → 0 (이미 존재, 무해)
EXPIRE ClubEvent:views:42 604800
return 1
```

### 이 시점 Redis 상태

```
ClubEvent:dedup:42:u:a@ajou.ac.kr     = "1"   TTL ~86400s
ClubEvent:dedup:42:a:ab12cd34ef56ab12 = "1"   TTL ~86400s
ClubEvent:views:42                    = "2"   TTL 7일
ClubEvent:dirty                       = { "42" }
```

---

## Phase 2 — 스케줄러 실행 (3분마다)

### [Read] 반영 대상 수집 + 카운터 읽기

먼저 반영 대상 eventId를 세 곳에서 모아 합집합을 만든다.

```
SSCAN ClubEvent:dirty 0 COUNT 100               → { "42" }   (커서가 0이 될 때까지 반복)
SCAN 0 MATCH ClubEvent:views:* COUNT 100        → { "42" }   (dirty set에서 누락된 키 탐지, 커서 반복)
unsettledDeltas (인스턴스 메모리)                → {}         (DB 반영 후 차감이 끝나지 않은 ID)
```

합집합을 100개씩 청크로 나눈 뒤, ID마다 `committed` 를 먼저 확인하고 없을 때만 `views` 를 읽는다.

```
GET ClubEvent:committed:42  → nil  (메모리 보관분도 없음 → 이전 실패 없음)
GET ClubEvent:views:42      → "2"  (freshMap으로 분류)
```

`freshMap = { 42 → 2 }`

### [Write] DB 배치 업데이트

```sql
UPDATE club_events SET view_count = view_count + 2 WHERE event_id = 42;
```

트랜잭션 커밋 성공 직후 반영한 delta를 메모리, Redis 순서로 기록:

```
unsettledDeltas.put(42, 2)            ← 인스턴스 메모리
SET ClubEvent:committed:42 2 EX 600   ← Redis 멱등성 키
```

Redis 키 저장이 실패하면 차감하지 않고 종료하며, 다음 실행에서 메모리 보관분으로 차감만 재시도한다.

### [Subtract] subtract_view_chunk.lua 실행

```
KEYS = ["ClubEvent:views:42", "ClubEvent:dirty"]
ARGV = ["2", "42"]   ← delta=2, eventId=42
```

Lua(`subtract_view_chunk.lua`) 내부 실행:

```
DECRBY ClubEvent:views:42 2  → 0  (remaining = 0)
DEL    ClubEvent:views:42        ← remaining <= 0 이므로 삭제
SREM   ClubEvent:dirty 42
return 1
```

성공 후 메모리 보관분과 멱등성 키 정리:

```
unsettledDeltas.remove(42)
DEL ClubEvent:committed:42
```

### 최종 Redis 상태

```
ClubEvent:dirty            = {}   (비어있음)
ClubEvent:views:42         → 삭제됨
ClubEvent:committed:42     → 삭제됨
```

---

## Phase 3 — 장애 시나리오 (Subtract 실패 후 재시도)

DB 반영은 성공했으나 Redis Subtract 도중 연결이 끊긴 경우다.

```
[Write]    DB 반영 성공                          ✅
           SET ClubEvent:committed:42 2 EX 600  ✅
[Subtract] Lua Script 실행 중 Redis 연결 끊김    ❌
```

다음 스케줄러 실행 시:

```
SSCAN ClubEvent:dirty 0 COUNT 100  → { "42" }   ← 아직 남아있음
GET ClubEvent:committed:42         → "2"        ← 존재하면 pendingMap으로 분류
```

`committed` 키가 없으면 메모리의 `unsettledDeltas` 값을 대신 사용한다.

`pendingMap = { 42 → 2 }` → **DB Write 없이 Subtract만 재시도**:

```
DECRBY ClubEvent:views:42 2
SREM   ClubEvent:dirty 42
DEL    ClubEvent:committed:42
```

`committed` 키와 메모리 보관분이 DB 커밋 사실의 증거로 남아 이중 반영을 막는다.

---

## 전체 흐름 요약

```
조회 요청
└─ Lua(increment_view.lua)
   ├─ SET dedupKey NX EX 86400   → 중복이면 여기서 종료 (return 0)
   ├─ INCR views:{id}
   ├─ SADD dirty {id}
   └─ EXPIRE views:{id} 604800

스케줄러 (3분마다, 청크 단위 100개)
├─ SSCAN dirty ∪ SCAN views:* ∪ unsettledDeltas(메모리)  → 반영 대상 ID
├─ GET committed:{id}  → 있으면(없으면 메모리 보관분 확인) pendingMap (Subtract만 재시도)
├─ GET views:{id}      → 위에서 둘 다 없을 때만 조회, 존재하면 freshMap (Write + Subtract)
│
├─ [pendingMap] Lua(subtract_view_chunk.lua) → DECRBY + 조건부 DEL/SREM
│              메모리 보관분 제거, DEL committed:{id}
│
└─ [freshMap]  SQL: UPDATE club_events SET view_count = view_count + delta
               메모리에 delta 보관, SET committed:{id} delta EX 600
               Lua(subtract_view_chunk.lua) → DECRBY + 조건부 DEL/SREM
               메모리 보관분 제거, DEL committed:{id}
```

---

## Lua Script가 필요한 이유

두 곳 모두 **원자성**이 핵심이다.

| 위치 | 스크립트 | 원자성이 필요한 이유 |
|---|---|---|
| 조회 요청 | `increment_view.lua` | dedup 확인과 INCR/SADD 사이에 다른 요청이 끼어들면 중복 집계 발생 |
| Subtract | `subtract_view_chunk.lua` | DECRBY와 SREM 사이에 새 조회가 유입되면 dirty set에서 잘못 제거될 수 있음 |

---

## 멱등성 보장 범위와 한계

반영이 끝난 delta는 Redis의 `committed` 키와 인스턴스 메모리(`unsettledDeltas`) 두 곳에 보관한다.
따라서 `committed` 키가 유실되거나 저장에 실패해도, **인스턴스가 살아 있는 동안에는 메모리 보관분으로 이중 반영을 막는다.**

이중 반영이 발생할 수 있는 경우는 다음과 같다.

- **`committed` 키와 메모리 보관분이 모두 없는 경우:** 메모리 보관분은 앱이 재시작되면 사라진다. DB 커밋 직후 키를 저장하기 전에 앱이 종료되거나, 키 저장 실패·유실·만료(10분)와 앱 재시작이 겹치면 막지 못한다.
- **flush가 여러 인스턴스에서 동시에 실행되는 경우:** 멀티 인스턴스나 블루그린 배포에서는 이 보장이 깨지므로 스케줄러 락이 필요하다.

차감은 성공했는데 `committed` 키 삭제만 실패한 경우에는 해당 ID를 메모리(`staleCommittedIds`)에 보관하고, 다음 실행을 시작할 때 키부터 삭제한다.
삭제에 다시 실패하면 그 회차의 flush를 건너뛴다. 키가 남은 채로 진행하면 새로 쌓인 조회수가 DB 반영 없이 차감되기 때문이다.
이 보관분도 앱이 재시작되면 사라지므로, 그 경우에는 키가 만료될 때까지(최대 10분) 조회수가 적게 집계될 수 있다.

Redis는 AOF(`everysec`) 정책을 사용하므로 재시작 시 최대 1초치 쓰기가 유실될 수 있다.
조회수 특성상 소량 오차는 허용 가능한 수준으로 판단하고 있다.
