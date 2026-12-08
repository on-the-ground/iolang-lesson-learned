# Io WASM 코루틴 스케줄러 — Session 7 Lessons

---

## 1. `yieldingCoros`는 이름은 queue지만 actor 경로에선 stack처럼 동작한다

### 소스 근거 (`IoVMInit.c`)

```io
// yield (일반 코루틴 양보) — FIFO
yieldingCoros append(self)     // 현재 코루틴은 뒤에 추가
next := yieldingCoros removeFirst  // 다음은 앞에서 꺼냄

// actorRun (새 actor 코루틴 생성) — LIFO
Coroutine yieldingCoros atInsert(0, actorCoroutine)  // 항상 앞에 삽입

// resumeLater (Future resolve 후 대기 코루틴 복귀) — LIFO
yieldingCoros remove(self)
yieldingCoros atInsert(0, self)  // 항상 앞에 삽입

// pause (코루틴 일시정지) — 앞에서 꺼냄
yieldingCoros remove(self)
next := yieldingCoros removeFirst
next resume
```

### 결론

| 경로 | 삽입 | 제거 | 동작 |
|---|---|---|---|
| `yield` | 뒤 (`append`) | 앞 (`removeFirst`) | FIFO (라운드로빈) |
| `actorRun` / `resumeLater` | 앞 (`atInsert(0)`) | 앞 (`removeFirst`) | **LIFO (스택)** |

가장 최근에 활성화된 코루틴이 항상 먼저 실행된다.

---

## 2. JSYielder가 실행되지 않는 이유 — 스케줄러 스택 분석

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · Node에서는 `timeSlice`로 CPU 작업 중 JS 이벤트 루프에 실행 기회를 준다. [레슨 9](lesson_learned_9.md)

### 현상

```io
Lobby sleep := method(ms,
    yielder := JSYielder clone
    yielder @@start          // JSYielder_coro → position 0

    mock := Object clone
    mock method1 := method("method1 called")

    loop(
        jsfunction("...setTimeout...") call(ms) await  // FRAME_STATE_AWAIT_JS
        mock @method1 await                            // Io 레벨 yield
    )
)
```

`console.log("Yielding...")` 이 단 한 번도 출력되지 않는다.

### 실행 흐름

```
yielder @@start
  → actorRun(JSYielder): atInsert(0) → yieldingCoros = [JSYielder_coro]
  → main은 계속 실행 (yield 없음)

jsfunction call await
  → FRAME_STATE_AWAIT_JS: VM 전체 정지
  → io_resume_eval() → main 재개 (JSYielder_coro는 스케줄링 기회 없었음)

mock @method1 await
  → actorRun(mock): atInsert(0) → yieldingCoros = [mock_coro, JSYielder_coro]
  → main pause → removeFirst = mock_coro → mock_coro 실행

  method1 완료 → Future.setResult
    → waitingCoros.foreach(resumeLater)
    → main.resumeLater → atInsert(0) → yieldingCoros = [main, JSYielder_coro]
  actorQueue 비었으니 yield 없이 → mock_coro pause
    → removeFirst = main → main 재개

  JSYielder_coro는 계속 position 1에서 대기

← 루프 반복 →
```

### 핵심 원인 3가지

1. **`actorRun`이 항상 position 0에 삽입** — 새로 생성된 mock_coro가 JSYielder_coro 앞을 가로막는다
2. **`resumeLater`도 position 0에 삽입** — Future resolve 후 main이 즉시 앞으로 복귀
3. **`actorProcessQueue`는 더 처리할 메시지가 없으면 yield 하지 않는다** (`if(actorQueue first, yield)`) — method1 처리 후 바로 pause로 직행, JSYielder에게 기회를 주지 않음

### JSYielder가 유효한 실제 사용 케이스

JSYielder는 JS `await`가 **전혀 없는** 순수 Io 계산 루프에서만 의미가 있다.

```io
// 올바른 사용 — 순수 Io 계산, JS await 없음
Lobby heavyCompute := method(n,
    JSYielder @@start   // 100ms마다 JS 이벤트 루프에 양보
    i := 0
    loop(
        i = i + 1
        (i >= n) ifTrue(break)
    )
    i
)
```

루프 내에 `jsfunction(...) call await`가 있는 경우, 해당 `await`가 이미 JS 이벤트 루프에 직접 양보하므로 JSYielder는 불필요하고 동작하지도 않는다.

---

## 3. `FRAME_STATE_AWAIT_JS`와 Io 스케줄러의 관계

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · Promise의 결과는 Future에 전달되고, 스케줄러가 기다리던 코루틴을 재개한다. [레슨 9](lesson_learned_9.md)

- `FRAME_STATE_AWAIT_JS` (`await` on JS Promise) → **VM 전체 정지** (`io_eval_input` returns status=2)
- `io_resume_eval()` → FRAME_STATE_AWAIT_JS를 **트리거한 코루틴**을 직접 재개 (Io 스케줄러 우회)
- 즉, JS Promise await는 Io 코루틴 스케줄러의 `yieldingCoros`를 거치지 않는다

FRAME_STATE_AWAIT_JS가 main 코루틴에서 발생하면, resume 후 항상 main이 실행된다. JSYielder가 `yieldingCoros`에 있더라도 무관.
