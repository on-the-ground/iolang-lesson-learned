# Io + JS Bridge + Block 의미론: Session 8 Lessons

---

## 1. `bridge.mjs` vs `_bridge.mjs` — 두 파일의 역할 분리

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · `bridge.mjs`가 Worker 풀을 관리하고 `bridge-worker.mjs`가 `@iolanguage/io`로 VM을 시작한다. [레슨 9](lesson_learned_9.md)

`@on-the-ground/io-nodejs` 패키지에는 두 개의 bridge 파일이 있다.

| 파일 | 역할 | `ioFiles` 지원 |
|---|---|---|
| `bridge.mjs` | 메인 export. Worker pool (multi-worker) 버전 | ✓ |
| `_bridge.mjs` | Worker thread 내부 전용. 단일 스레드 버전 | ✗ |

`bridge.mjs`의 `loadIo`:
```js
export async function loadIo(wasmPath, { workers = 2, maxQueue = 1000, ioFiles = [] } = {}) {
    await Promise.all(
        Array.from({ length: workers }, () => spawnWorker(wasmPath, ioFiles))
    );
}
```

Worker pool에서 `ioFiles`는 각 worker 초기화 시 `bridge-worker.mjs`가 `ioEval(readFileSync(file))`로 처리한다.

`import from '@on-the-ground/io-nodejs'` 시 항상 `bridge.mjs`를 얻는다. `_bridge.mjs`는 직접 import 금지.

---

## 2. `loadIo` 없이 `ioCall`을 호출하면 안 된다

```js
// 틀림 — Io VM이 초기화되지 않은 상태에서 호출
ioCall("hello").then(...)

// 맞음 — loadIo가 resolve된 후에 호출
loadIo(WASM_PATH, { ioFiles: [DOMAIN_PATH] })
    .then(() => ioCall("hello"))
    .then(...)
```

`ioCall` 내부에서 `io.lobby`에 접근하는데, `loadIo` 전에는 WASM 인스턴스 자체가 없어 즉시 에러.

---

## 3. Express 서버의 올바른 teardown 패턴

`.finally(closeIo)`를 `main()` Promise에 붙이면 `app.listen()` 직후 Io VM이 종료된다. 요청이 오기 전에 이미 VM이 닫힌다.

```js
// 틀림
main().finally(closeIo);  // main()은 listen() 호출 후 즉시 resolve → VM 종료

// 맞음
const server = app.listen(3000, () => { ... });

const shutdown = () => {
    server.closeAllConnections();   // keep-alive 커넥션 강제 종료
    server.close(async () => {      // 신규 요청 차단 + 기존 요청 drain 후
        await closeIo();            // VM 종료 (async이므로 await 필수)
        process.exit(0);
    });
};

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
```

`process.on("SIGTERM", closeIo)` 처럼 async 함수를 직접 넘기면 Promise가 무시되어 teardown이 완료되기 전에 프로세스가 종료될 수 있다.

`server.closeAllConnections()`가 없으면 keep-alive 커넥션이 남아있는 한 `server.close()` 콜백이 호출되지 않는다 (Node.js 18.2+).

---

## 4. Io 파라미터 전달: 전부 reference, value copy 없음

Io에서 파라미터 전달은 예외 없이 **reference** 전달이다. 어떤 타입도 자동으로 value copy되지 않는다.

"immutable이라 value처럼 동작한다"는 표현은 정확하지 않다. 정확한 구분은 **mutable vs immutable**이다.

---

## 5. 연산 시 새 객체를 반환하는 타입 vs in-place 변경 타입

**새 객체를 반환하는 타입** (내부 데이터가 고정된 primitive):

| 타입 | 근거 |
|---|---|
| `Number` | "return a freshly minted Number via IONUMBER" |
| `BigInt` | "every arithmetic method follows the copy-into-new-BigInt pattern" |
| `Symbol` (문자열 리터럴) | immutable + interned — `rawClone`도 원본 그대로 반환 |

`a := 1; b := a + 1` — `a + 1`은 새 Number를 만들고 `b`에 할당. `a`는 그대로. value copy가 아니라 **새 객체 생성 후 reference 반환**.

**in-place 변경 타입** (mutable):

| 타입 | 예시 |
|---|---|
| `Sequence` (mutable string) | `append`, `insert`, `remove` |
| `List` | `append`, `remove`, `atPut` |
| `Map` | `atPut`, `removeAt` |
| 일반 `Object` | slot 할당 (`=`, `:=`) |

---

## 6. `block`과 `method`의 차이: lexical scope capture

| | `method` | `block` |
|---|---|---|
| scope capture | 없음 | 선언 당시 locals 객체 reference를 캡처 |
| `self` | 호출 시점의 receiver | 캡처된 scope로부터 결정 |

`block`이 캡처하는 것은 **locals 객체 자체의 reference**이지, 선언 당시 각 변수의 값이 아니다.

```io
x := 1
b := block(x println)  // locals 객체를 캡처

x = 2
b call  // ==> 2  (선언 시점의 1이 아니라 호출 시점의 2)
```

---

## 7. Block 클로저의 lookup은 선언 당시 proto chain이 아닌 호출 시점에 동적으로 수행된다

block이 캡처한 locals 객체를 통한 name lookup은 **호출 시점**에 그 locals의 현재 proto chain을 동적으로 탐색한다.

따라서:

- 선언 당시 locals 슬롯에 있던 변수 → locals 객체를 통해 접근 가능 (locals 객체가 살아있는 한)
- 선언 당시 proto chain에만 있던 변수 → 호출 시점에 그 proto chain이 바뀌었으면 못 찾거나 다른 값을 봄

```io
# 선언 시점: x는 locals에 없고 proto chain에만 있음
b := block(x println)  # locals 객체만 캡처

# 호출 시점에 lookup 순서:
# 1. block 자신의 activation locals → 없음
# 2. 캡처한 locals 슬롯 → 없음
# 3. 캡처한 locals의 현재 proto chain → proto chain이 바뀌었으면 실패
```

**결론**: block의 lexical binding이 보장하는 건 "선언 당시 scope 객체의 reference"이다. 그 scope를 통한 탐색은 호출 시점에 동적으로 이루어진다.

---

## 8. Io 문자열 보간: `interpolate` 명시 필요

`#{expression}` 보간은 자동이 아니다. `interpolate`를 직접 호출해야 한다.

```io
// 틀림 — #{nth}가 문자열 그대로 출력됨
"#{nth} bottles of beer" println

// 맞음
"#{nth} bottles of beer" interpolate println
```

---

## 9. `ioCall` 반환값: `capturedOutput`과 return value는 합쳐진다

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · `ioCall`은 메서드의 최종 값을 텍스트로 반환한다. `println`은 진단 출력이며 `nil` 반환값은 빈 문자열이다. [레슨 9](lesson_learned_9.md)

`ioEval` 내부:

```js
let output = readCString(io_get_output());   // Io 마지막 표현식 값 ("==> value")
if (capturedOutput) output = capturedOutput + output;  // println 출력을 앞에 붙임
```

| 상황 | `ioCall` 반환값 |
|---|---|
| `println`만 사용 | capturedOutput (println으로 출력한 내용 전부) |
| `return value`만 사용 | return value (io_get_output에서 "==> " 제거 후) |
| 둘 다 사용 | `capturedOutput + return_value` 이어붙인 문자열 |

`println`은 어떤 Io 객체에서 호출하든 WASI `fd_write`를 통해 `capturedOutput`에 쌓인다. Lobby와 다른 객체 간 차이 없음.

**HTTP 응답에 쓸 때는 `println` 없이 문자열을 만들어 return하는 것이 깔끔하다.**

```io
// println 방식 — capturedOutput에 쌓여 return value와 합쳐짐 (지저분)
99bottles := method(
    loop( song headLyric println ... )
)

// return 방식 — ioCall이 깔끔한 문자열 하나를 반환
99bottles := method(
    result := ""
    loop(
        result = result .. song headLyric .. "\n"
        song step
        result = result .. song tailLyric .. "\n"
        (song endOfLyric) ifTrue(break)
    )
    result
)
