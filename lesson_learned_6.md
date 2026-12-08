# Io + OOP + FP: Session 6 Lessons — 심화 논의

---

## 1. Proto 동적 조작 API — 확인된 것과 불확실한 것

**문서에서 확인된 것:**
- `obj appendProto(p)` — proto 추가 ✓ (예제 있음)
- `obj protos` — proto 목록 반환 (List) ✓

**문서에서 확인 안 된 것:**
- `removeProto` — llms-full.txt에 Io-visible API로 미등장. C 레벨 `rawRemoveProto_`는 존재하나 Io 코드에서 직접 호출 가능한지 불확실.

우회 가능성: `obj protos remove(someProto)` (List 조작). 실험 필요.

---

## 2. `withHandler` + `signal` = Algebraic Effects (단일 코루틴 안)

Io의 `withHandler` / `signal` / `raise`는 algebraic effect의 세 가지 control flow를 모두 지원한다.

### 2-1. Resumable (1번 패턴)

```io
result := withHandler(MyEffect, block(e, resume,
    resume invoke(42)              // body에 42 돌려주고 재개
),
    MyEffect signal("값 줘") + 1  // ==> 43
)
```

`signal`의 반환값 = handler의 반환값. body가 그 값으로 이어서 실행된다.

### 2-2. Fire-and-forget (2번 패턴)

```io
withHandler(LogEffect, block(e, resume,
    LogActor @@log(e error)  // 비동기 통보
    nil                      // body는 nil 받고 계속 실행
),
    LogEffect signal("event")
    // body 계속 실행
)
```

handler가 `resume` 무시하고 nil 반환 → body는 nil 받고 계속.

### 2-3. Abortive (3번 패턴)

```io
withHandler(AbortEffect, block(e, resume,
    Exception raise(e error)  // resume 안 부르고 raise
    // signal 지점, body 전부 unwind → withHandler 밖으로 탈출
),
    AbortEffect signal("중단!")
    // 여기 도달 안 함
)
```

handler 안에서 `raise` 호출 → frames unwind → `withHandler` 경계 밖으로 탈출.

---

## 3. Actor 경계에서의 Algebraic Effect 한계

`signal`은 **현재 코루틴의 handlerStack → parentCoroutine 체인**을 걷는다.
`@` actor는 별도의 코루틴이며, actor의 `parentCoroutine`은 Scheduler이지 caller가 아니다.

```
caller 코루틴          actor 코루틴
┌─────────────┐        ┌─────────────┐
│ withHandler │        │ signal(e)   │ ← 여기서 시작
│ handlerStack│        │ parentCoro  │ → Scheduler (caller 아님)
└─────────────┘        └─────────────┘
       ↑ 닿지 않음
```

actor의 `signal`은 caller의 `withHandler`에 닿지 않는다. 코루틴 격리가 막는다.

**해결책**: actor가 명시적으로 전파해야 한다. lesson_learned의 hexagonal adapter 패턴 (actor가 내부에서 예외를 catch하고 도메인 값으로 변환해 반환)이 올바른 접근이다.

**근본적 이유**: 코루틴 격리와 effect 투명성은 본질적으로 긴장 관계다. OCaml 5 effects도 domain 경계를 넘지 못한다.

---

## 4. 최소 Signal 공유: AbortController 패턴

코루틴 간 context 공유는 위험하다. 단, **최소한의 abort signal** 하나는 공유할 수 있다.

```io
AbortSignal := Object clone do(
    _aborted := false
    abort     := method(_aborted = true)
    isAborted := method(_aborted)
)

signal := AbortSignal clone
MyActor @@run(signal)   // actor에 signal 참조 전달

// 상위에서
signal abort            // actor는 다음 yield에서 인식
```

```io
// actor 내부
run := method(signal,
    loop(
        signal isAborted ifTrue(break)
        yield
    )
)
```

이것은 context 공유가 아니다. heap 위의 같은 object를 두 코루틴이 **참조**할 뿐이다. JS `AbortController`와 구조적으로 동일하다:

```
caller 코루틴          actor 코루틴
     │                      │
     └──→ AbortSignal ←─────┘
              (heap)
```

---

## 5. `forward` vs JS `Proxy`: 철학적 차이

| | Io `forward` | JS `Proxy` |
|---|---|---|
| 위치 | 객체 자신에 정의 | 객체 외부에서 감쌈 |
| 받는 정보 | `call message` 전체 (이름 + 미평가 args + sender) | 프로퍼티 이름만 |
| 호출 시점 | slot lookup 실패 시 | 모든 property 접근 시 (trap 설정 따라) |
| 철학 | receiver의 자기 선언 | sender의 불신 |

- `forward`: "내게 오는 어떤 메시지도 내가 처리한다" (receiver의 선언)
- `Proxy`: "저 객체가 이해할지 모르니 내가 중간에서 잡는다" (sender의 불신)

JS `Proxy`가 2015년(ES6)에 추가된 것은 `forward` 없이 메타 프로그래밍을 구현하기 위한 후발 보완이다.

---

## 6. `forward`의 진짜 용도

단순 위임은 proto chain이 낫다:
```io
obj setProto(myDelegate)  // 모든 unknown message가 myDelegate로 감
```

`forward`가 proto chain보다 유리한 경우는 두 가지뿐이다:

**1. 메시지 이름 자체가 입력값일 때** (무한한 슬롯 이름)
```io
DB forward := method(
    name := call message name   // "findByName", "findByEmail"...
    if(name beginsWithSeq("findBy"),
        column := name removePrefix("findBy")
        self query(column, call message argsEvaluatedIn(call sender) first)
    )
)
```
proto chain에는 무한한 슬롯을 미리 넣을 수 없다.

**2. 위임에 로직을 끼워야 할 때** (logging, 변환 등)
```io
forward := method(
    Logger log(call message name)
    _target doMessage(call message)
)
```
proto chain은 위임 자체는 되지만 위임 과정에 로직을 끼울 수 없다.

---

## 7. Io에서 Proxy 패턴 구현

JS `Proxy`와 동일한 효과를 wrapper object + `forward`로 구현:

```io
ProxyObj := Object clone do(
    _target := nil
    forward := method(
        _target respondsTo(call message name) ifTrue(
            _target doMessage(call message)
        ) ifFalse(
            // unknown message handling
        )
    )
)

wrapper := ProxyObj clone
wrapper _target := someObj
```

JS `Proxy`는 언어 메타 레벨 구조물이지만, Io에서는 그냥 평범한 객체다. `forward` 슬롯 하나로 구현된다.

---

## 8. Sender 쪽 방어 수단

| 방법 | 시점 | 특성 |
|---|---|---|
| `respondsTo` | 사전 (proactive) | sender가 receiver를 알아야 함 — duck typing 장점 반감 |
| `try` / `catch` | 사후 (reactive) | 실패 후 복구 |
| wrapper + `forward` | 투명 (Proxy 패턴) | sender 코드 변경 없음 |

---

## 9. Duck Typing의 안전망 = 신뢰 경계

모든 message sending마다 Proxy/respondsTo를 붙이는 것은 틀린 설계다. "신뢰 비용"도 비용이고 버그다.

올바른 설계: **신뢰 경계를 한 번만 세운다.**

```
외부 세계 (불신)
        ↓
  [ 경계: Adapter / Anti-corruption Layer ]  ← 검증은 여기서만
        ↓
내부 도메인 (신뢰)  ← Proxy/respondsTo 없음, 그냥 씀
```

경계 안으로 들어온 것은 신뢰된 메시지다. 내부에서 duck typing이 위험한 게 아니라, **경계가 없을 때** 위험한 것이다.

현재 코드베이스의 구조가 이미 그렇다:

```
JS 세계 (외부, 불신)
        ↓
[ io-bridge.mjs — 출입구 ]  ← 타입 검증, 직렬화, 에러 처리
        ↓
Io 도메인 (내부, 신뢰)       ← 서로 믿고 씀
```

이것이 Hexagonal Architecture, DDD Anti-corruption Layer, "parse don't validate"가 모두 같은 말로 수렴하는 지점이다.

> **내가 작성한 코드 안에서는 온전히 신뢰하고, 바깥 세상이 들어오는 출입구에서 확실히 검증한다.**

---

## 10. Stackless Evaluator: 진짜 Heap Frame (에뮬레이션 아님)

문서 확인 기준. 동기 메시지 호출 frame이 진짜 heap에 있는지, C stack + continuation 에뮬레이션인지를 명확히 한다.

**결론: 진짜 heap. 에뮬레이션 아님.**

> *"The C stack stays shallow — one loop iteration deep — regardless of how deep the Io call graph gets."*
> *"There is no C recursion for message evaluation."*
> *"Every piece of execution state lives in GC-managed frame objects on the heap."*

C 스택에는 `while(1)` eval loop 하나만 있다. Io 메시지 호출이 아무리 깊어도 C 스택은 변하지 않는다.

과거(구버전)는 달랐다:
> *"Historically Io evaluated messages by recursive descent in C — every Io call nested a real C frame."*

현재 `stackless` 브랜치에서 완전히 heap frame으로 교체됐다.

### Eval Loop 구조

```
C stack:  [ IoState_evalLoop_() ]   ← 항상 이게 전부
               while(1) {
                   frame = state->currentFrame   ← heap에서 꺼냄
                   switch(frame->state) {
                       START → LOOKUP_SLOT → ACTIVATE
                       RETURN → pop frame, store result
                       WHILE_*, IF_*, CORO_*, AWAIT_* ...
                   }
               }
```

모든 동기 메시지 호출, 제어 흐름, 코루틴 전환이 이 하나의 루프 안에서 heap frame을 push/pop하는 것으로 처리된다.

---

## 11. Function Coloring이 없는 근본 이유

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · JS Promise를 기다릴 때도 코루틴의 힙 프레임은 보존된다. 호스트가 예약한 tick에서 이어서 실행한다. [레슨 9](lesson_learned_9.md)

동기 호출과 FutureProxy await의 eval loop 관점:

```
동기 obj method:
  frame push → eval loop 처리 → result → frame pop

FutureProxy await (코루틴 전환):
  state->currentFrame = otherCoro->savedFrame  ← 포인터 교체만
  eval loop 계속 돌아감 → 다른 frame chain 처리
```

eval loop 입장에서 둘 다 **heap의 frame chain을 처리하는 것**이다. "이건 async니까 특별 처리"가 없다. 동기/비동기 모두 heap frame이기 때문에 구분할 이유 자체가 없다.

```io
42 println   // 동기: frame → eval → println
f  println   // FutureProxy: frame → 코루틴 전환 → await → println
```

문법이 동일하고 eval loop도 동일하게 처리한다. function coloring이 "없는" 게 아니라 **애초에 구분이 필요 없는 구조**다.

WASM status=2는 유일한 예외: JS Promise 대기 시 eval loop 자체를 빠져나가지만, frame chain은 heap에 보존되어 `io_resume_eval()` 호출 시 그대로 이어진다.

---

## 12. Heap Frame과 Multi-threading의 두 차원 비교

execution flow의 두 차원으로 분리하면 Io stackless와 전통 multi-threading의 관계가 명확해진다.

### Dimension 1: Frame 보존 (call stack)

| 전통 multi-threading | Io stackless |
|---|---|
| 각 thread의 C stack | 각 coroutine의 heap frame chain |
| OS가 메모리 할당/관리 | GC가 관리 |
| 여러 stack이 동시에 메모리에 존재 | 여러 frame chain이 동시에 heap에 존재 |

구조적으로 동일하다. 여러 실행 흐름의 "지금 어디까지 왔나"가 동시에 존재한다.

동기 메시지 호출 중에도 sender의 frame은 heap에 살아있다. child frame의 `parent` 포인터가 sender frame을 참조하며, GC도 이것을 살아있는 객체로 본다. 단, eval loop는 currentFrame(가장 깊은 frame) 하나만 처리한다 — 동시 실행이 아닌 pause된 상태로 공존.

### Dimension 2: Context 보존 (thread-local state)

| 전통 multi-threading | Io stackless |
|---|---|
| Thread-local storage (TLS) | Coroutine object의 slots |
| thread 단위 귀속 | coroutine 단위 귀속 |
| OS thread control block에 귀속 | Coroutine object에 귀속 |

구조적으로 동일하다. frame chain 안의 모든 frame이 해당 coroutine의 slots에 접근할 수 있다.

### 진짜 차이: Scheduling

| | 전통 multi-threading | Io coroutine |
|---|---|---|
| 전환 주체 | OS (preemptive) | VM scheduler (cooperative) |
| 병렬 실행 | 가능 (multi-core) | 불가 (IoState 하나 = 단일 스레드) |
| context switch 비용 | OS context switch | frame pointer 교체 (O(1)) |

구조는 multi-threading과 같은데 실행 모델이 다르다. "여러 실행 흐름이 heap에 공존"은 맞고, "동시에 진행"은 아니다.

**scheduling 대상으로서의 actor**: `@` 메시지를 붙이면 해당 coroutine이 Scheduler의 관리 대상이 된다. 이 시점부터 Linux task처럼 별도의 실행 흐름으로 존재하며 cooperative scheduling을 받는다. Erlang process, Go goroutine과 같은 결이다 — 구조는 thread와 동일하되 scheduling model이 다르다.

---

## 13. `@@` fire-and-forget actor가 실제로 실행되는 조건

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · JS Promise가 미결인 동안 실행 가능한 `@@` 작업이 기회를 얻을 수 있다. 완료가 필요하면 `@`로 보내고 결과를 사용한다. [레슨 9](lesson_learned_9.md)

`@@method`는 항상 동작하는 게 아니다. `yieldingCoros` 스택 구조 때문에 **실행 기회를 얻으려면 조건이 필요하다**.

### 배경: `yieldingCoros`는 이름은 queue지만 actor 경로에서 stack처럼 동작한다

```io
// actorRun — 새 actor coroutine 생성
Coroutine yieldingCoros atInsert(0, actorCoroutine)  // 항상 맨 앞 삽입

// resumeLater — Future resolve 후 대기 coroutine 복귀
yieldingCoros atInsert(0, self)  // 항상 맨 앞 삽입

// yield — 일반 coroutine 양보 (round-robin)
yieldingCoros append(self)       // 맨 뒤 삽입
next := yieldingCoros removeFirst
```

새로 생성된 actor coroutine과 Future가 resolve된 대기 coroutine은 항상 position 0을 선점한다.
먼저 들어온 `@@` coroutine은 계속 뒤로 밀린다.

### `io_resume_eval()`은 Io 스케줄러를 완전히 우회한다

`FRAME_STATE_AWAIT_JS` (`jsfunction call await`) 발생 시 `state->suspendedCoro`에 C 레벨 포인터로 coroutine을 저장하고, `io_resume_eval()`은 `yieldingCoros`를 무시하고 해당 coroutine을 직접 복원한다. WASM 외부로 노출된 인터페이스에는 특정 coroutine을 선택해 실행하는 수단이 없다.

### `@@`가 실행되는 조건

**조건 1: main이 JS Promise `await` 없이 `yield`를 명시적으로 호출**

```io
backgroundActor @@run

loop(
    yield           // ← 이 순간 @@actor가 position 0으로 올라와 실행됨
    (done) ifTrue(break)
)
```

FRAME_STATE_AWAIT_JS가 없으면 `yield`는 완전한 round-robin이다. `@@`로 생성된 coroutine이 차례를 얻는다.

**조건 2: actor에 메시지가 2개 이상 쌓인 경우**

```io
worker @@step(1)
worker @@step(2)  // actorQueue에 2개 이상이면
// actorProcessQueue 내부: if(actorQueue first, yield)
// → 메시지 처리 후 yield → 다른 coroutine 기회
```

단, `resumeLater`로 main이 position 0에 복귀하면 main이 먼저 실행된다.

**조건 3: 고전 Io 패턴 — `Scheduler run`**

```io
server @@start
logger @@start
Scheduler run  // while(yieldingCoros size > 0, yield) — 모두 소진될 때까지 드레인
```

WASM 브릿지에서는 `Scheduler run`이 JS로 제어권을 반환하지 않으므로 사용 불가.

### 결론

`jsfunction call await`가 루프에 하나라도 있으면 FRAME_STATE_AWAIT_JS가 Io 스케줄러를 우회하므로 `@@` 백그라운드 actor는 실질적으로 실행 기회를 얻지 못한다. WASM 브릿지 환경에서 `@@`는 **JS Promise await가 없는 순수 Io 계산 루프에서, main이 명시적으로 `yield`를 호출할 때**만 신뢰할 수 있다.
