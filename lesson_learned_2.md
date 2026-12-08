# Io + WASM + Node.js: Lessons Learned 2

이 문서는 lesson_learned.md에 이어, 추가 분석으로 확인한 사실들을 기록한다.

---

## 1. 결과 추출 채널: stdout이지 Io 반환값이 아님

브리지(test-future.mjs)는 Io 메서드의 반환값을 직렬화해서 받지 않는다.
`io_eval_input`은 REPL 모드처럼 동작해서 마지막 표현식 결과를 `==> value` 형태로
stdout(출력 버퍼)에 자동 출력한다.

```javascript
// test-future.mjs
const actual = result.output.trim().replace(/^==> /, "");
```

- `println`이 없어도 마지막 표현식이 `==> value`로 캡처됨 (test 6 참조)
- 결과 추출 = stdout 캡처, Io 직렬화 반환값 아님

---

## 2. `f println`의 세 가지 역할

```io
f := obj @double(21)
f println
```

`f println`은 세 가지 일을 동시에 한다:

1. **FutureProxy 강제 await** (가장 핵심): `f`에 어떤 메시지든 보내는 순간 자동 await 발동
2. **stdout에 값 기록**: 해결된 값에 `println` 호출 → `==> 42` 출력
3. **마지막 표현식 = Io 반환값**: Io 언어 규칙상 반환값이기도 하지만, 브리지는 이를 직접 쓰지 않음

`f println`은 JS의 `returnedPromise.then(console.log)`가 아니라
`console.log(await promise)`에 가깝다 — 콜백 등록이 아니라 코루틴을 멈추고 재개한다.

---

## 3. FutureProxy: 언어 빌트인, WASM 무관

`@` 연산자와 FutureProxy는 Io 언어 자체의 빌트인이다. WASM 특유의 개념이 아님.

```io
f := obj @double(21)   // FutureProxy 즉시 반환, actor 코루틴 백그라운드 실행
f println              // 메시지 도착 = "값 내놔" 트리거 → 코루틴 pause
```

- `@method()`: actor 코루틴 생성 + FutureProxy 즉시 반환
- `@@method()`: fire-and-forget, nil 반환
- FutureProxy에 **어떤 메시지든** 보내는 순간이 strict evaluation 트리거

---

## 4. `_become`: FutureProxy는 결과처럼 행동하는 게 아니라 결과 자체가 됨

actor가 계산 완료 시:

```io
// Future.setResult (simplified):
setResult := method(r,
    proxy _become(r)                   // proxy가 r로 정체 교체
    waitingCoros foreach(resumeLater)  // 기다리던 코루틴 깨움
)
```

`_become`은 객체 정체를 교체하는 저수준 연산이다.
`f println` 이후 `f`를 다시 참조하면 그냥 `42`다 — 프록시 래퍼가 아님.

---

## 5. Actor lifecycle: 런타임이 완전 관리

프로그래머가 actor lifecycle을 직접 관리할 필요 없다.

| 구성요소 | 생존 조건 | 관리 주체 |
|----------|-----------|-----------|
| 객체 (actor 정체) | 참조가 있는 한 생존 | GC (일반 객체와 동일) |
| 코루틴 (실행 기계) | 메시지 큐에 항목이 있는 동안만 | Scheduler + GC 자동 관리 |

- 큐가 비면 코루틴 자연 소멸
- `@`를 다시 보내면 코루틴 자동 재생성 ("if it doesn't already have one, starts a coroutine")
- 같은 객체에 `@`를 여러 번 보내면 큐에 순서대로 쌓여 처리됨

---

## 6. Io 실행 모델: single-threaded + cooperative scheduling

하나의 IoState 안에서는 OS 스레드 1개, 코루틴들이 cooperative scheduling으로 동작한다.

- 선점(preemption) 없음 — `yield`를 명시적으로 호출해야 전환
- "Concurrency without parallelism" — 병렬 실행이 아닌 협력적 동시성
- VM 소스: "no threading, no assembly, no platform-specific syscalls"

---

## 7. IoState 모델: OCaml5 Domain이 아니라 Erlang Process에 가까움

| | parallelism 단위 | 메모리 공유 |
|--|--|--|
| OCaml5 Domain | OS 스레드 매핑 | 공유 가능 (Atomic/Mutex) |
| **Io IoState** | **OS 스레드 매핑** | **완전 격리 (shared-nothing)** |
| Erlang Process | — | 완전 격리 (메시지 복사) |

- Concurrency → Actor (코루틴, cooperative, IoState 내부)
- Parallelism → IoState 복수 (shared-nothing)
- IoState 간 통신 방법은 언어 수준에서 정의되지 않음

---

## 8. WASM 환경에서 IoState는 캡슐화되어 핸들이 없음

WASM exports에는 IoState를 추가 생성하거나 전환하는 인터페이스가 없다:

```
io_init()           ← 단 하나의 IoState 초기화
io_eval_input()     ← 그 하나에 대한 연산
// io_create_state(), io_switch_state() 같은 것은 존재하지 않음
```

**WASM 인스턴스 1개 = IoState 1개 = 고정 등식**

IoState는 C 임베딩 API용으로 설계된 개념이며, WASM 빌드에서는 내부에 캡슐화되어 JS에서 핸들로 접근 불가.

---

## 9. WASM 환경에서 parallelism 구현 방법

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · Node 패키지가 Worker 풀을 제공한다. VM 안의 동시성은 Io 코루틴이 담당하고 CPU 병렬 처리는 별도 Worker가 맡는다. [레슨 9](lesson_learned_9.md)

| 원하는 것 | 방법 | 현재 브리지 지원 |
|--|--|--|
| Concurrency | Actor `@` | 완전 지원 |
| Isolation | `Sandbox` (child IoState, 같은 스레드) | Io 코드 레벨 지원 |
| Parallelism | Node.js worker_threads × WASM 인스턴스 | 미지원, 직접 구현 필요 |

- Node.js `worker_threads`: 각 worker가 독립적인 모듈 캐시 → `wasm` 싱글턴 충돌 없음
- worker 간 통신: `postMessage` (직렬화된 데이터 복사) — Actor가 아님

---

## 10. io-bridge.mjs는 싱글턴 설계

```javascript
let wasm = null   // 모듈 레벨 싱글턴
```

`loadIo()`는 한 번만 호출하는 구조이며, 다중 IoState/WASM 인스턴스 관리 인터페이스 없음.
다중 인스턴스가 필요하다면 factory 패턴으로 리팩토링이 필요하다.

---

## 11. 상주 Actor 패턴

끝나지 않는 루프를 가진 actor를 상주시킬 수 있다.
`@`가 아닌 `@@`를 써야 한다 — `@`는 FutureProxy 반환을 전제하므로 끝나지 않는 루프에 부적합.

```io
Server @@runServer   // fire-and-forget, 루프 내부에서 매 iteration마다 yield
```

루프 내부에서 반드시 `yield`를 호출해야 다른 코루틴에 실행 기회를 준다.

---

## 12. 상주 Actor 종료: 협력적 취소만 가능

`controller.abort()` 같은 외부 강제 종료 메커니즘이 없다.
**cooperative cancellation (협력적 취소)** 만 가능하다.

`actorCoroutine` 핸들로 `pause`를 외부에서 호출하는 것은 기술적으로 가능하나,
리소스 정리 로직이 실행되지 않아 위험하다.

현실적인 패턴 — 공유 슬롯 flag:

```io
Server := Object clone do(
    _running := true

    runServer := method(
        loop(
            _running ifFalse(break)
            // 작업
            yield
        )
    )
)

Server @@runServer

// 외부에서 종료:
Server _running = false   // 다음 yield 사이클에서 인식 후 break
```

---

## 13. Object Chain 기반 abort 전파

flag 하나를 공유하는 대신, abort 상태를 가진 scope object를 proto chain으로 연결하면
계층적 취소가 가능하다.

```io
AbortScope := Object clone do(
    _aborted := false
    abort := method(_aborted = true)
)

scope1 := AbortScope clone   // 상위
scope2 := AbortScope clone
scope2 setProto(scope1)      // scope2 → scope1 chain

// scope1 abort 호출 시
// → scope2에서 _aborted 조회 → proto chain 타고 scope1._aborted = true 발견
```

actor 루프:

```io
loop(
    scope isAborted ifTrue(break)
    yield
)
```

`scope1.abort()` 한 번으로 chain 아래 모든 actor가 다음 yield 사이클에서 인식한다.

주의: `_aborted = true`로 직접 쓰면 해당 object에 shadow slot이 생겨 chain이 끊긴다.
반드시 `abort()` 메서드를 통해서만 상태를 변경해야 한다.

---

## 14. Call Stack 기반이 아닌 Object Chain 기반 lifecycle

Go의 `context.WithCancel`과 구조적으로 유사해 보이지만 근본적으로 다르다.

**Go**: 누가 나를 호출했나 (call stack 기반)
```
main() → handler() → service() → db()
  cancel() → → → 전파
```
실행 순서가 lifecycle 권한을 결정한다.

**Io**: 나는 어느 object에 속하나 (object graph 기반)
```
RequestScope → ServiceScope → DBScope
     abort()  →    →    인식
```
실행 순서와 무관하다. object graph 상의 소속 관계가 lifecycle 권한을 결정한다.

이 차이는 Io의 설계 원칙에서 비롯된다:
- heap-based frame (C stack 미사용)
- callcc first-class 지원
- prototype chain이 관계의 기본 단위

Io에서 맞는 멘탈 모델:
> "내 부모 함수가 취소했다" (X)
> "내가 속한 scope object가 aborted 상태다" (O)

Erlang supervisor tree와 같은 결 — call stack이 아니라 object 소속 관계가 lifecycle을 지배한다.

---

## 15. `f println`은 메시지 전송이지 인자 전달이 아님

Io에서 인자 없는 메시지는 괄호를 생략한다:

```io
f println      // f에게 "println" 메시지 전송
f println()    // 동일
```

JS로 번역하면 `f.println()`이다. "println을 f에게 넘기는 것"이 아니라
"f에게 println이라는 메시지를 보내는 것"이다.

FutureProxy 입장에서:
```
f println
→ f에게 "println" 메시지 도착 (내용 무관, 도착 자체가 트리거)
→ FutureProxy: await 발동
→ _become(42): f가 42로 교체
→ 42에게 "println" 메시지 포워딩
```

---

## 16. `_become`은 포워딩이 아니라 정체 교체

JS Promise와 결정적으로 다른 점:

```javascript
// JS: p는 영원히 Promise 컨테이너
const p = Promise.resolve(42)
p === 42  // false, 절대 불가. unwrapping 필요
```

```io
// Io: _become(42) 이후 f 자체가 42
f := obj @double(21)
// ... 완료 후
f == 42  // true, f가 42임
```

- **JS Promise**: 컨테이너. 값을 담고 있지만 영원히 컨테이너. `.then()`/`await`로 unwrap 필요.
- **Io FutureProxy**: 임시 대리인. 값이 오는 순간 자신이 사라지고 값이 그 자리를 차지.

계보: Smalltalk `become:` (양방향 swap) → Act-1 → Io `_become` (단방향 교체)
유사 개념: Oz dataflow variable (미바인딩 변수가 바인딩 시 투명하게 값으로 교체), MultiLisp future

---

## 17. JS Promise는 퇴보가 아니라 다른 철학 (Monad)

JS Promise는 함수형 프로그래밍의 Monad다:
- `Promise.resolve(x)` = `pure`/`return`
- `.then(f)` = `map` + `flatMap`/`bind`

"컨테이너가 사라지지 않는 것"이 버그가 아니라 **Monad의 본질**:
비동기라는 효과를 타입 수준에서 명시적으로 추적하겠다는 설계 철학.

두 철학의 차이:
| | JS Promise (Monad) | Io FutureProxy (Transparent Future) |
|--|--|--|
| 컨테이너 | 영구 존재 | 값 도착 시 소멸 |
| unwrapping | `.then()`/`await` 필요 | 불필요 |
| 철학 | 효과를 타입에서 추적 | 비동기는 구현 방식일 뿐 |

---

## 18. strict eval의 필연성

FutureProxy에 메시지가 오면 strict eval이 강제되는 것은 우연이 아니라 필연이다:

```
메시지를 보내려면 → 받을 실 객체가 있어야 함
FutureProxy는 아직 실 객체가 아님 → 먼저 실 객체 가져와야 함 → strict eval
```

Promise Monad는 반대: `.then(f)`는 실 객체 없이도 합성 가능.
"값이 오면 f를 적용하라"는 계산을 컨테이너 안에 쌓을 수 있어 lazy 유지 가능.
"메시지를 받을 실 객체가 있어야 한다"는 Io의 근본 원칙이 strict eval을 강제한다.

---

## 19. `f println`은 non-local control flow

```
f println 실행
→ pause: 현재 코루틴을 yieldingCoros에서 제거
→ 제어권이 Scheduler로 점프 (non-local)
→ 다른 코루틴들 실행...
→ actor 완료 → _become(42) → resumeLater: 현재 코루틴 큐에 재삽입
→ 제어권 돌아옴 → 42 println 실행
```

`42 println`과 `f println`은 동일한 문법이지만:
- `42 println` → local control flow (그냥 실행)
- `f println` (FutureProxy) → non-local control flow (코루틴 suspend/resume)

---

## 20. heap 기반 frame = function coloring 없음 (뼛속부터)

stack 기반 언어의 비동기:
```
여기서 기다려야 해 → 스택 저장해야 해 → 부모와 엮여있어
→ 부모도 async여야 해 → 그 부모의 부모도... → function coloring 전파
```

Io heap 기반:
```
여기서 기다려야 해 → 프레임 포인터 저장 → 끝
부모? 나 heap에 독립적으로 있는데 부모가 뭔 상관이야
```

heap 기반 frame 설계 하나에서 파생되는 것들:
- 코루틴 중단 비용 = 포인터 저장 1개
- function coloring 소멸
- `async`/`await` 키워드 불필요
- `42 println`과 `f println`이 동일 문법으로 local/non-local 모두 표현

Go는 런타임이 stack copying, M:N 스케줄링으로 에뮬레이션한다.
Io는 에뮬레이션이 아니라 설계 자체에서 나온 결과다.

---

## 21. heap frame의 비용: stack locality 포기

공짜가 아니다. first-class continuation을 위해 지불하는 비용:

| | Stack 기반 | Io heap frame |
|--|--|--|
| 메모리 지역성 | L1/L2 캐시 상주 | 포인터 체인, 캐시 미스 |
| 할당/해제 | 포인터 이동 1개 | GC 관리 대상 |
| GC 압력 | 없음 | 모든 프레임이 GC 대상 |
| continuation | 불가 | first-class |

C, Rust, Go, Java JIT이 stack을 고집하는 이유가 여기 있다.
Io는 표현력을 택하고 raw performance를 포기했다.

---

## 22. I/O intensive 백엔드에서 합리적인 트레이드오프

현대 백엔드 서비스 대부분은 CPU intensive가 아니라 I/O intensive다.
병목이 DB 응답(ms), 외부 API 대기(ms)이지 CPU 연산(ns)이 아니다.

```
CPU stack locality 이점: ns 단위
DB 쿼리 대기: ms 단위  → stack 이점이 묻힘
```

Io의 heap frame 방식이 오히려 I/O intensive에서 강점:
- I/O 기다리는 동안 코루틴 pause → 다른 코루틴 실행
- switching 비용이 극히 작음 (포인터 저장)
- 수천 개 동시 연결을 코루틴으로 처리

성능 부족 시 IoState (WASM 인스턴스) 더 띄우면 됨 → stateless scale-out.

---

## 23. Debugger 구조와 한계

**장점: heap frame이라 모든 코루틴 상태가 항상 살아있음**

```io
// 코루틴 frame chain 직접 순회
f := Coroutine currentCoroutine currentFrame
while(f != nil,
    f description println  // state, target, locals, message 전부 노출
    f = f parent
)

// 예외 발생 시 backtrace
e catch(Exception,
    writeln(e coroutine backtraceString)
)
```

Debugger 자체가 Io 코루틴:
- target 코루틴의 매 메시지 전송마다 debugger 코루틴이 깨어남
- message, self, locals, coroutine 전부 슬롯으로 노출
- 검사 후 resume 결정

**한계: 코루틴 간 인과관계는 안 보임**

```
coroutineA → @message → coroutineB → @message → coroutineC
```

각 코루틴의 frame chain은 독립적이다.
"누가 이 actor를 깨웠나"의 cross-coroutine 인과관계는 frame에 안 남는다.
분산 트레이싱과 같은 문제 — 별도 instrumentation(로깅/tracing) 없이는 추적 어렵다.

---

## 24. JS get("Promise") resolve() 문법 분해

```io
JS get("Promise") resolve("hello from promise")
```

메시지 체인:
1. `JS` → globalThis를 감싼 JSObject proxy
2. `JS get("Promise")` → Promise **생성자**를 감싼 JSObject proxy (FutureProxy 아님)
3. `(Promise proxy) resolve("hello from promise")` → `Promise.resolve(...)` 호출 → JS Promise 반환 → 브리지 TYPE_FUTURE → **IoFuture**

`JS get("Promise")`의 반환값은 FutureProxy가 아니라 JSObject proxy(Promise 생성자)다.
FutureProxy/IoFuture는 `resolve()` 결과인 JS Promise가 브리지를 건너올 때 생긴다.

---

## 25. IoFuture vs FutureProxy

| | FutureProxy (`@`) | IoFuture (JS Promise에서 온 것) |
|--|--|--|
| 생성 | `obj @method()` | JS Promise가 브리지 통과 시 |
| unwrap | 투명 (`_become`으로 값으로 교체) | `await` 명시 필요 |
| await 방식 | 메시지 도착 시 자동 | `result await` 명시적 호출 |
| 결과 | proxy가 값 자체가 됨 | `await`가 값을 직접 반환 |

`result await`는 FutureProxy를 반환하지 않는다. 해결된 값 자체를 반환한다.

---

## 26. WASM에서 await의 구현: status=2 패턴

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · 실행 프레임은 힙에 보존되며, 호스트가 구동하는 스케줄러에서 대기 코루틴이 재개된다. [레슨 9](lesson_learned_9.md)

**문제**: WASM은 동기 실행이다. `io_eval_input()` 호출 중 JS 이벤트 루프는 frozen.
코루틴이 "잠든다"고 해도 깨워줄 Scheduler가 없다.

**해결**: "못 자니까 그냥 반환한다" (status=2)

```
result await 실행
→ 현재 실행 상태를 heap frame에 저장
→ io_eval_input() 반환: status=2
→ WASM 종료 → JS 이벤트 루프 unfreeze

JS: status=2 확인 → promise.then(값 오면 io_resolve_future 호출)
→ 이벤트 루프 계속

... Promise 해결 ...
→ io_resolve_future(값): 저장된 frame에 값 주입
→ io_resume_eval(): frame 복원 → 중단점부터 이어서 실행
→ status=0 반환
```

heap-based frame이기 때문에 WASM이 완전히 종료되고 나중에 다시 불려와도
**중단점이 heap에 살아있다.** stack 기반이었다면 반환 시 스택 소멸로 불가능했다.

continuation first-class + heap frame + status=2 세 가지가 맞물려
WASM의 동기 실행 제약을 돌파한다.

---

## 27. 스택 포기의 의미

스택의 "반환하면 사라진다"는 특성 하나에서 파생되는 제약들:

- function coloring — async가 전파됨
- stack overflow — 재귀 깊이 제한
- continuation 불가 — 돌아갈 곳이 사라지니까
- coroutine 구현 복잡 — 스택 저장/복원 필요
- WASM async 불가 — 반환하면 끝

스택을 포기하면 이 제약들이 한꺼번에 사라진다.
남는 건 순수하게 "객체들이 서로 메시지를 주고받는다"는 모델만.

진정한 객체 지향(모든 것이 객체, 모든 것이 메시지)을 끝까지 밀어붙이면
실행 상태(frame)도 객체여야 하고, 객체는 heap에 있어야 한다.
heap-first는 OOP의 철학적 귀결이다.

---

## 28. Io의 frame chain: 스택과 동일한 개념, heap 위에 구현

메서드 호출 체인은 **frame chain (linked list)**으로 관리한다.
Scheduler의 yieldingCoros queue와는 별개다.

```
frame C (현재)
  parent → frame B (caller)
              parent → frame A
                          parent → nil
```

각 frame이 보유한 정보:
```
result   ← 이 frame의 계산 결과
parent   ← 나를 부른 frame 포인터 (return address 역할)
target   ← self (receiver)
locals   ← 지역 변수
message  ← 지금 평가 중인 메시지
state    ← 실행 상태 머신 위치
```

반환 흐름:
```
frame C 계산 완료 → result 슬롯에 값 저장
→ 현재 frame을 parent(frame B)로 교체
→ frame B가 frame C의 result를 읽음
```

스택의 "인접 메모리 = 암묵적 caller" →
Io의 "parent 포인터 = 명시적 caller"

개념은 동일하고 구현만 다르다.
parent 포인터가 살아있는 한 어디서든 돌아갈 곳을 알 수 있어서
continuation이 자유롭다.

---

## 29. heap frame chain으로 디버깅: stack trace보다 풍부

```io
f := Coroutine currentCoroutine currentFrame
while(f != nil,
    f description println
    f = f parent
)
```

stack trace는 "어디서 호출됐나" (위치 정보)만 보여준다.
Io frame chain은 **실행 중인 모든 상태가 live 객체**로 살아있다:

- `f target` — 누가 (receiver, self)
- `f message` — 뭘 (메시지 이름, 인자)
- `f locals` — 지역 변수 전부
- `f result` — 지금까지 계산된 값
- `f state` — 실행 상태 머신 어디쯤인지

코루틴마다 독립적인 frame chain이 있어
여러 코루틴이 동시에 돌고 있어도 각각의 맥락을 따로 조회 가능하다.
"어디서 왔는지"뿐 아니라 "지금 뭘 들고 있는지"까지 전부 보인다.
