# Io WASM tick 스케줄러와 Node 브리지 · 레슨 9

2026-12-08 · 검증 기준은 `@on-the-ground/io-nodejs@1.0.0-rc.1`, 번들 `@iolanguage/io@2026.12.7`과 그 소스 리비전 `d04d311`이다.

## 1. JS Promise와 Io 스케줄러

[브라우저 스케줄러 변경 `cc45e13`](https://github.com/IoLanguage/io/commit/cc45e13) 이후 JS Promise를 기다리는 코루틴은 Io Future에 대기한다. 다른 코루틴은 실행할 준비가 되어 있으면 같은 VM 안에서 진행한다. 호스트는 `io_tick`으로 실행을 진전시키고 `io_next_wake_ms`를 참고해 다음 타이머를 예약한다. Promise가 완료되면 결과를 Future에 전달하고 tick을 예약한다. 코루틴은 힙에 보존한 프레임에서 이어서 실행하므로 메서드에 별도의 `async` 표식이 필요 없다.

`@`의 Future는 결과가 필요한 메시지를 받으면 대기하고, 나중에 결과로 동작한다. 숫자 Future에는 `f + 0`처럼 결과에 맞는 메시지를 보낸다. JS Promise용 `await`를 그 Future에 보내면 실제 결과에 `await`가 전달된다. 예외는 `@` 경계를 넘어 호출자에게 전파되지 않으므로 actor 안에서 잡아 오류값을 반환할 수 있다. `@@`는 결과를 기다리지 않는 메시지다. 처리 완료가 중요하면 `@`와 결과 소비를 사용한다.

한 코루틴에서 작업을 하나씩 시작하고 `await`하면 대기가 직렬로 이어진다. 서로 독립적인 I/O를 먼저 시작하고 결과를 나중에 기다리거나, 여러 코루틴으로 실행하면 대기가 겹칠 수 있다. 하나의 VM은 한 번에 하나의 실행 흐름을 진행한다. 공개 `ioEval`은 해당 Worker에서 단독으로 실행되고, 기본 설정에서는 공개 호출도 Worker당 하나씩 실행된다. `loadIo`의 `concurrency`를 높이면 독립적인 `ioCall` 작업이 같은 VM에서 대기 시간을 겹칠 수 있다. 여러 Worker는 별도의 VM과 Lobby를 가지고 CPU 작업을 병렬로 실행할 수 있다.

긴 CPU 작업에는 `timeSlice`를 설정해 스케줄러가 Worker의 JS 타이머와 메시지에 실행 기회를 주도록 할 수 있다. 하나의 오래 걸리는 WASM 프리미티브를 실행하는 도중에는 이 방식으로 양보할 수 없다. [Io WASM 런타임 문서](https://github.com/IoLanguage/io/blob/d04d311640c0591de09514a2bf045ae4bfa8f9c4/browser/README.md)

## 2. 호출 결과와 출력

Node에서는 번들 WASM을 쓰도록 `loadIo({ ioFiles })`로 시작하고, Lobby에 직접 정의한 메서드는 `ioCall`로 호출한다. `ioCall`은 마지막 값의 문자열 표현을 돌려준다. `nil`은 빈 문자열로 변환되며 문자열의 줄바꿈은 보존된다. JS Promise의 결과를 반환할 메서드는 내부에서 `await`한 값을 반환한다. `await` 이후에 처리되지 않은 예외도 호출을 reject한다.

`ioEval`은 상태와 출력 텍스트를 함께 반환한다. upstream VM의 `eval(code, { onOutput })`은 평가 중 발생한 출력도 전달하며, VM의 `onOutput`은 독립적인 백그라운드 출력도 받을 수 있다. 앞선 호출에서 시작한 분리 코루틴이 나중 평가 중에 출력할 수 있어, stdout으로 호출의 반환값을 추출하면 다른 작업의 로그가 응답에 섞일 수 있다. `ioCall`은 메서드 반환값을 stdout과 분리한다. [Node 브리지 패키지](https://www.npmjs.com/package/@on-the-ground/io-nodejs/v/1.0.0-rc.1)

## 3. 중단과 Worker의 수명

upstream의 `interrupt()`는 미결 Promise를 기다리는 foreground eval도 중단한다. Worker가 재사용되면 분리된 자식과 이미 대기 중인 백그라운드 코루틴은 남을 수 있다. 협력적 취소 플래그는 코루틴이 실행을 재개하고 플래그를 읽을 때 적용된다. 영원히 완료되지 않는 Promise에 대기 중인 코루틴은 플래그를 설정해도 깨어나지 않는다.

`closeIo()`는 진행 중인 작업과 큐의 작업을 모두 reject한 뒤 Worker를 종료한다. 다음 `loadIo()`는 새 Worker와 새 큐로 시작한다. 실행 중인 작업을 종료하는 것과 별개로 큐도 비워야 이전 요청을 새 풀에서 실행하는 일을 막을 수 있다. [스케줄러 전환](https://github.com/on-the-ground/io-nodejs/issues/2) · [Worker 동시 호출](https://github.com/on-the-ground/io-nodejs/issues/3)

## 4. 이전 레슨의 관련 대목

| 레슨 | 이 레슨으로 갱신한 주제 |
| --- | --- |
| [1](lesson_learned_1.md) §3–6, §10-3, §11 | 공개 호출 API, WASM export, 재개 API와 Promise 대기, 출력 보존 |
| [2](lesson_learned_2.md) §9, §26 | Worker 풀과 VM 내 동시성, 상태 코드 2로 재개하던 흐름 |
| [3](lesson_learned_3.md) §18, §24–25 | `println`, 코루틴 대기, JS 이벤트 루프의 실행 기회 |
| [4](lesson_learned_4.md) §1, §6 | 동기·비동기 진입점 분리, `JSYielder`와 Future 사용 |
| [5](lesson_learned_5.md) §14 | WASM 호스트 호출 사이에 남는 힙 프레임 |
| [6](lesson_learned_6.md) §11, §13 | 함수 표식 없이 JS Promise 대기, 미결 Promise와 `@@` |
| [7](lesson_learned_7.md) §2–3 | `JSYielder` 실행과 스케줄러를 우회하던 재개 경로 |
| [8](lesson_learned_8.md) §1, §9 | Worker 브리지 구성과 `ioCall` 반환값 |
