# Io + WASM + Node.js: Lessons Learned

이 문서는 Io 언어 WASM 빌드(`io_browser.wasm`)를 Node.js에서 운용하면서
직접 확인한 사실과 함정을 기록한다.

---

## 1. WASM 빌드 선택

| 빌드 | 위치 | 용도 |
|------|------|------|
| `io_browser.wasm` | `/opt/io/browser/` | JS 통합용 (reactor 모듈). `js.*` import + bridge buf 포함 |
| `io_static` | `build/bin/io_static` | 독립 CLI 인터프리터. JS 브리지 없음 |

**Node.js에서 JS↔Io 양방향 통신이 필요하면 반드시 `io_browser.wasm`을 사용한다.**  
`io_static`은 JS bridge import가 없어 `JS get(...)` 등이 동작하지 않는다.

---

## 2. WASM 초기화 순서

```
WebAssembly.instantiate(bytes, importObject)
  → wasm.exports._initialize()   // WASI reactor 초기화 (필수)
  → wasm.exports.io_init()       // Io VM 초기화
```

`_initialize()`를 생략하면 Io VM이 크래시하거나 오작동한다.

---

## 3. 표준 Bridge API (Bridge.md 기준)

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · Node 패키지의 공개 진입점은 `loadIo`, `ioCall`, `ioEval`, `closeIo`다. `ioCall`로 Lobby에 직접 정의한 메서드를 호출한다. [레슨 9](lesson_learned_9.md)

공식 인터페이스는 `/opt/io/agents/wasm/Bridge.md` 참조.

```javascript
// 브리지 객체 (io.js 기준)
io.lobby          // IoProxy — Io Lobby에 대한 JS Proxy
io.lobby.method() // Io에 "method" 메시지 전송, 반환값을 JS 값으로 역직렬화
io.send(handle, msg, ...args)  // 저수준 — handle이 가리키는 Io 객체에 메시지 전송
```

"뒷구멍(workaround)" 없이 표준 인터페이스만 사용한다.  
`io.lobby.hello()` 같은 호출이 권장 패턴이다.

---

## 4. WASM exports 핵심 목록

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · 호스트는 `io_tick`과 `io_next_wake_ms`로 스케줄러를 구동한다. [레슨 9](lesson_learned_9.md)

| export | 역할 |
|--------|------|
| `io_init()` | Io VM 초기화 |
| `io_eval_input(ptr, len)` | Io 코드 평가. 반환값: 0=정상, 1=예외, 2=AWAIT_JS |
| `io_resume_eval()` | JS await 후 재개. 동일 반환 규약 |
| `io_get_output() / io_get_output_len()` | 출력 버퍼 포인터/길이 |
| `io_get_bridge_buf()` | 직렬화 공유 버퍼 (64KB) |
| `io_get_lobby_handle()` | Lobby 객체 핸들 |
| `io_resolve_future(id, val_ptr)` | JS Promise 결과를 Io Future에 주입 |
| `io_reject_future(id, err_ptr)` | JS Promise 오류를 Io Future에 주입 |
| `_initialize()` | WASI reactor 초기화 |

---

## 5. 비동기 평가 상태 머신

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · Promise를 기다리는 코루틴은 Future에 대기하고, Promise가 끝나면 호스트가 다음 tick을 예약한다. [레슨 9](lesson_learned_9.md)

`io_eval_input` / `io_resume_eval`의 반환값:

```
status = 0  → 평가 완료 (정상)
status = 1  → 평가 완료 (uncaught exception)
status = 2  → AWAIT_JS: Io가 JS Promise 결과를 기다리는 중
              → io_resolve_future 또는 io_reject_future 후 io_resume_eval 호출
```

Node.js 구현 패턴:

```javascript
// js_watch_promise: JS Promise가 resolve/reject되면 Io에 결과 주입 후 재개
function js_watch_promise(id, promise) {
    promise.then(
        val  => { io_resolve_future(id, val); resumeIfAwaiting(); },
        err  => { io_reject_future(id, err);  resumeIfAwaiting(); }
    );
}

// ioEval: status=2이면 Promise 반환, pendingAsyncResolve로 나중에 완료
async function ioEval(code) {
    const status = wasm.exports.io_eval_input(ptr, len);
    if (status === 2) {
        return new Promise(resolve => { pendingAsyncResolve = resolve; });
    }
    return { status, output };
}
```

---

## 6. output_clear() — 가장 중요한 함정

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · `ioEval`은 `await` 전의 출력도 보존한다. `ioCall`에서는 메서드 반환값과 진단 출력이 별개다. [레슨 9](lesson_learned_9.md)

**C 소스 `io_browser.c`의 `do_resume_eval`은 재개 시 출력 버퍼를 먼저 비운다.**

```
Phase 1: io_eval_input → status=2 (AWAIT_JS)
         → 이 시점의 println 출력은 capturedOutput에 누적
Phase 2: io_resume_eval → output_clear() 호출 → 버퍼 초기화
         → 마지막 표현식의 "==> value"만 살아남음
```

결론:
- `await` 이전의 `println` 출력은 phase 2에서 **지워진다.**
- 테스트 기대값 추출은 항상 `result.output.trim().replace(/^==> /, "")` 패턴으로.
- 디버그 출력을 `await` 앞에 넣어도 최종 캡처에 반영되지 않는다.

---

## 7. Io 문법: 핵심 규칙

### 7-1. 주석

```io
// ASCII 전용    ← 안전
# ASCII 전용     ← 안전
```

**`//` 또는 `#` 주석 안에 비ASCII(한글, em dash 등)를 넣으면 Io 렉서가 오작동한다.**  
주석 내용은 반드시 ASCII만 사용할 것.

증상: `Exception: Object does not respond to '/'`  
원인: 멀티바이트 UTF-8 시퀀스의 중간 바이트가 렉서를 혼란시킴.

### 7-2. 메시지 패싱 (모든 것은 메시지)

```io
obj method arg         // obj에 method(arg) 메시지
obj method(arg1, arg2) // 인자 여러 개
```

### 7-3. 슬롯 할당

```io
obj slotName := value   // 새 슬롯 생성
obj slotName  = value   // 기존 슬롯 수정 (없으면 예외)
Lobby name := value     // 전역 슬롯
```

### 7-4. 메서드 정의

```io
Lobby myMethod := method(arg1, arg2,
    // 마지막 표현식이 반환값
    arg1 + arg2
)
```

### 7-5. 블록 (`do`)

```io
obj := Object clone do(
    slot := value
    method1 := method(...)
)
```

### 7-6. 문자열 연결

```io
"hello" .. " world"   // ".." 연산자
```

---

## 8. Actor 시스템 (FutureProxy)

### 8-1. 기본 문법

```io
f  := obj @method(args)   // async: FutureProxy 반환 (auto-wait on message use)
f2 := obj @@method(args)  // fire-and-forget: nil 반환
```

### 8-2. FutureProxy 사용 패턴

```io
// 안전한 패턴: 변수에 먼저 저장
f := obj @method(21)
f println          // auto-wait + print

result := actor @method("msg")
result await println   // 명시적 await
```

인라인 체인 `obj @method() await`는 빈 출력이나 오작동을 일으킬 수 있다.  
**항상 FutureProxy를 변수에 저장한 뒤 사용한다.**

### 8-3. JS Promise → IoFuture 역전파

```io
// actor 내부에서 JS Promise 반환 → 자동으로 IoFuture로 래핑됨
HandlerActor := Object clone do(
    fetch := method(msg,
        jsfunction("return Promise.resolve('handled: ' + arguments[0])") call(msg)
    )
)
result := HandlerActor @fetch("hello")
result await println   // ==> "handled: hello"
```

### 8-4. Actor 예외 전파 규칙 (중요)

**FutureProxy는 actor 내부 예외를 caller의 try/catch로 자동 전파하지 않는다.**

```io
// 이 패턴은 동작하지 않음
f := FailActor @run
e := try(f await)   // catch 안 됨, status=1 uncaught
```

올바른 패턴: **actor가 내부에서 예외를 catch하고 도메인 값으로 변환해 반환.**

```io
// actor 내부 처리 (hexagonal adapter 패턴)
run := method(
    Lobby __result := nil
    e := try(
        jsfunction("return Promise.reject(new Error('fail'))") call await
    )
    e catch(Exception,
        Lobby __result := "ERR:" .. e error
    )
    __result
)
```

---

## 9. try/catch 문법

Io의 try/catch는 JS와 완전히 다르다.

```io
// 올바른 패턴
Lobby __r := nil
e := try(
    // 예외 발생 가능한 코드
    result await
)
e catch(Exception,
    Lobby __r := "caught: " .. e error  // e는 외부 변수, catch body 안 e도 같음
)
__r   // 마지막 표현식으로 반환
```

규칙:
- `try(code)` → 예외 시 Exception 객체 반환, 정상 시 nil
- `e catch(ExceptionType, body)` → body 실행 후 **nil 반환** (body 결과 무시)
- catch body 결과를 꺼내려면 `Lobby __slot`에 저장 후 마지막에 `__slot`으로 반환

---

## 10. JS 호출 패턴

### 10-1. JS 전역 객체 접근

```io
JS get("Promise")         // window.Promise / global.Promise
JS get("console") log("hi")  // console.log("hi")
JS console log("hi")      // 동일 (프록시 체인)
```

### 10-2. 인라인 JS 함수

```io
jsfunction("return Promise.resolve(arguments[0] * 2)") call(21)
// arguments[0], arguments[1], ... 로 Io 인자 접근
```

### 10-3. await

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · JS Future의 `await`는 호출한 코루틴을 대기시킨다. 다른 실행 가능한 코루틴은 계속 진행할 수 있다. [레슨 9](lesson_learned_9.md)

```io
result := JS get("Promise") resolve("hello")
result await   // IoFuture.await — FRAME_STATE_AWAIT_JS 진입
result await println
```

---

## 11. Node.js 브리지 구현 시 주의사항

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · 현재 Node 패키지는 `@iolanguage/io`가 제공하는 VM과 출력 처리를 사용한다. [레슨 9](lesson_learned_9.md)

1. **`clock_time_get`**: `process.hrtime.bigint()`로 구현. `Date.now()` 등 ms 단위 사용 시 정밀도 부족.
2. **`fd_write`**: WASI stdout/stderr → `process.stdout.write` / `process.stderr.write`로 연결.
3. **WASM 로드**: `fetch` + `instantiateStreaming` 대신 `fs.readFileSync` + `WebAssembly.instantiate` 사용.
4. **`pendingAsyncResolve`**: ioEval이 status=2 반환 시 Promise를 저장해두고, `resumeIfAwaiting`에서 완료 처리.
5. **`capturedOutput`**: phase 1 println 출력을 별도로 누적해두었다가 phase 2 완료 시 합산 (실제로는 phase 2에서 지워지므로 최종 출력엔 반영 안 됨).

---

## 12. 아키텍처 결론 (Hexagonal + Actor Effect Handler)

```
[Express adapter]
     |  io.lobby.hello()
     ↓
[Io domain Lobby]
     |  HandlerActor @fetch("payload")
     ↓
[Handler actor (Io)]
     |  jsfunction("return orm.find(...)") call(...)
     ↓
[JS ORM / external system]
     |  Promise.resolve(result)
     ↓
[IoFuture → FutureProxy → domain으로 역전파]
```

- **도메인**: Io. 순수 도메인 로직, JS 의존 없음.
- **어댑터**: Actor. JS Promise를 IoFuture로 감싸 도메인에 전달.
- **에러 처리**: 어댑터(actor)가 예외를 catch하고 도메인 값으로 변환할 책임.
- **효과 추상화**: `@fetch`, `@save` 등 actor 메시지가 algebraic effect 역할.

이 패턴은 FutureProxy + AWAIT_JS 메커니즘으로 올바르게 동작함이 테스트로 검증됨.
