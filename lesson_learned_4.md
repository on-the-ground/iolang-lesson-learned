# Io + Node.js Hexagonal Architecture: Session 4 Lessons

---

## 1. io.lobby.method() vs ioEval — sync/async 분리

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · `ioCall`은 일반 Lobby 메서드와 내부에서 JS Promise를 기다리는 Lobby 메서드를 같은 방식으로 호출한다. [레슨 9](lesson_learned_9.md)

`io.lobby.method()` (IoProxy)는 `io_send` 기반 동기 호출이다.  
Io 메서드 내부에 `@actor await`가 있으면 동작하지 않는다 — `io_send`는 AWAIT_JS(status=2)를 처리하지 못한다.

| API | 특성 |
|-----|------|
| `io.lobby.method()` | 동기 전용. 순수 계산 Io 메서드만 안전 |
| `ioEval(code)` | async 완전 지원. AWAIT_JS 처리 포함 |

어댑터(NestJS 등)는 Io 메서드가 sync인지 async인지 알아야만 호출 방식을 결정할 수 있다 — **추상화 누수**.

---

## 2. io.lobby 자체가 아키텍처 위반

`io.lobby.hello()`는 JS 어댑터가 도메인 내부 슬롯 이름을 직접 안다는 뜻이다.  
올바른 hexagonal에서 어댑터는 포트 계약(메서드 이름)을 알아도 되지만, Lobby 전체를 탐색하는 창문(`io.lobby`)이 열려 있는 것 자체가 문제다.  
`io.lobby`는 low-level 디버그/부트스트랩 용도로만 써야 한다.

---

## 3. bridge의 공식 인자 전달 갭

`io_send` / `io.lobby.method()` — bridge_buf 이진 직렬화로 구조체 인자 완벽 지원, **동기 전용**.  
`ioEval(code)` — async 완전 지원, **코드 문자열만 받음** (구조화 인자 없음).

> 구조화 인자 + async를 동시에 지원하는 공식 API가 없다. 브리지 설계 갭.

---

## 4. ioCall 컨벤션 — 브리지의 계약

갭을 메우는 컨벤션. **bridge에 둬야 한다** — 양쪽(JS 호출자, Io 구현자)이 같은 지식을 갖고 구현해야 하기 때문이다.

```javascript
// bridge.mjs
export async function ioCall(method, args = {}) {
    io.lobby[IO_CALL_ARGS_SLOT] = args;   // bridge_buf로 직렬화
    const { status, output } = await ioEval(`${method}(${IO_CALL_ARGS_SLOT})`);
    if (status === 1) throw new Error(output.trim());
    return output.trim().replace(/^==> /, "");
}
```

```io
// Io 도메인
Lobby placeOrder := method(args,
    userId := args at("userId")
    ...
)
```

**규칙: JS는 `ioCall("method", { key: value })`로만 호출. Io는 단일 args 객체로만 받는다.**

Lobby slot staging (`__io_call_args`)은 bridge_buf 공식 직렬화를 그대로 활용하고,  
Node.js single-threaded 특성상 staging 충돌이 없다.

---

## 5. Promise 래핑은 blocking을 해결하지 않는다

```javascript
new Promise((resolve) => {
    resolve(io.lobby.hello()); // 여전히 blocking
});
```

Promise executor는 동기 실행된다. 래핑해도 event loop은 막힌다.  
`.then()` 콜백도 microtask queue로 미룰 뿐, 실행 시엔 blocking이다.

실용적 결론: Io 도메인 로직이 빠른 순수 계산이면 수 ms blocking은 문제없다.

---

## 6. Cooperative scheduling — yield 체인의 전모

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · JS Promise 대기는 해당 코루틴에 적용된다. `timeSlice`로 Worker의 JS 이벤트 루프에 실행 기회를 줄 수 있다. `@`가 반환한 Future는 결과처럼 사용한다. [레슨 9](lesson_learned_9.md)

### WASM suspend vs Io coroutine switch

| 상황 | 무슨 일이 |
|------|-----------|
| `yield` / FutureProxy await | Io 스케줄러 내부 coroutine switch. WASM 계속 실행 중 |
| JS Promise `await` | WASM 전체 suspend (status=2). Io 세계 전체 정지 |

순수 Io actor 체인은 `io_eval_input` 한 번 안에서 전부 끝난다. JS는 모른다.

### JS event loop까지 가는 유일한 경로

```
FutureProxy await / explicit yield
  → Io 스케줄러가 JSYielder 코루틴 실행 기회 획득
    → JSYielder의 setTimeout await
      → WASM 전체 suspend (status=2)
        → JS event loop 실행
          → resumeIfAwaiting() → WASM 재개
```

중간 어디라도 끊기면 JS event loop은 굶는다.

### JSYielder는 yield 없이 혼자 못 돈다

JSYielder도 Io 스케줄러의 코루틴이다.  
메인 코드가 `yield`를 안 하거나 FutureProxy를 resolve하지 않으면  
스케줄러가 JSYielder에게 실행 기회를 줄 수 없다.  
**JSYielder는 Io 코드가 cooperative하게 동작할 때만 의미가 있다.**

### `@` 호출 시점은 yield가 아니다

```io
f := obj @method()   // 큐에 쌓고 FutureProxy 반환 — yield 없음. 현재 코루틴 계속 실행
f await              // 여기서 yield — 스케줄러가 actor 코루틴 실행
```

FutureProxy **생성** 시점이 아니라 **사용(await/auto-wait)** 시점이 yield point다.

---

## 7. @ 메시지 사용 원칙 — "마다할 이유 없으면 @"

`@`는 yield point를 만들고 cooperative scheduling을 가능하게 한다.  
Erlang/Akka의 "기본은 메시지, 동기 호출은 예외"와 같은 원칙.

**`@` 쓰지 말아야 할 경우:**

| 상황 | 이유 |
|------|------|
| `self @method()` | 자기 큐에 재진입 위험. 현재 메시지 처리 중 자기 메시지 충돌 |
| `a := x + y` 같은 즉각 순수 계산 | FutureProxy 오버헤드만 생김 |
| 에러 전파가 중요한 경우 | FutureProxy는 actor 내부 예외를 caller에게 자동 전파하지 않음 |

**그 외에는 기본적으로 `@`를 쓴다.**
