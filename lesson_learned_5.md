# Io + OOP + FP: Session 5 Lessons — 패러다임 심층 논의

---

## 1. Heap 기반 Object의 함의: State는 기본적으로 지속된다

Io의 모든 것은 heap에 있다. `locals`는 메서드 활성화마다 새로 생성되어 GC되는 임시 object — stack temporal variable의 의미론적 복제다. 하지만 `self` 슬롯은 object가 살아있는 한 계속 남는다.

실용적 결론:
- `self` 슬롯에 쓰면 → 메시지 간 상태 지속
- `locals`(named parameter) 만 쓰면 → 매 호출마다 fresh

`locals`가 heap object이기 때문에 `call sender`로 런타임에 검사 가능하고, continuation으로 탈출시키면 메서드 종료 후에도 살아있을 수 있다. 진짜 stack과 다른 점이다.

**서버 맥락 주의**: WASM 인스턴스 = IoState = Lobby 싱글턴. 요청 간 Lobby 슬롯 상태가 공유된다. request-scoped state를 기대하면 버그가 난다.

---

## 2. `_` prefix: private + state가 동시에

Io 공식 관례: `_` prefix = "내부 슬롯, 외부에서 직접 접근하지 마라"

두 의미가 수렴한다:
- 외부에 노출할 슬롯 → 안정적, 변하지 않거나 명시적 API
- 변하는 것(state) → 내부에서만 관리해야 invariant 유지

결론: **"mutable이면 encapsulate하라"** 가 `_` 하나에 압축되어 있다.

---

## 3. Object의 존재 이유: 메시지 해석의 경계

Io에서 object가 존재하는 이유를 세 가지로 정리:

1. **메시지 해석 경계**: 같은 메시지가 다른 object에 도달하면 다른 슬롯이 실행된다. object가 없으면 메시지의 의미 자체가 없다.
2. **Proto chain을 통한 context 공유**: 의존성 탐색, ambient context 위임.
3. **State 보존**: 메시지 간 기억 유지.

ambient context도 결국 메시지 해석의 일부다 (slot lookup은 proto chain을 타건 안 타건 동일한 메커니즘). 세 가지 전부 "메시지 해석 경계" 하나로 귀결된다.

> **Object는 메시지를 해석하는 해석의 경계다.**

---

## 4. Object = Bounded Context (DDD)

DDD의 Bounded Context: 같은 단어("주소")가 배송팀과 주문팀에서 전혀 다른 의미를 가진다. 경계 안에서만 의미가 유효하다.

Io의 object가 정확히 이것이다. 같은 메시지 이름이 다른 object에서 전혀 다른 슬롯을 실행한다. Object가 bounded context고, 슬롯 이름이 ubiquitous language다.

Alan Kay가 object의 metaphor로 든 것이 생물 세포였다. 세포막 = 경계, 내부 유전자 발현 체계 = ubiquitous language. DDD는 이 개념을 아키텍처 패턴으로 재발견했고, Io는 이것을 언어의 원자 단위로 구현했다.

나머지는 전부 귀결이다:
- proto chain → 해석 경계의 위임 체계
- `_` slot → 경계 내부 상태
- `clone` → 새로운 해석 경계 생성
- `forward` → 해석 불가 시 다른 경계로 위임
- `@` actor → 경계 간 비동기 메시지 전달

---

## 5. Duck Typing: OOP의 핵심은 Lazy Receiver

전통 함수 호출:
- caller와 callee가 tightly coupled. signature를 부르면 그 아래 implementation이 불린다. 컴파일 타임에 확정.

Message passing:
- sender는 receiver를 모른다. "bark"라고 외쳤는데 누가 받을지, 받고 뭘 할지 sender는 관여하지 않는다. 런타임에 결정.

> **OOP의 핵심: sender와 receiver를 의도적으로 헐겁게 만든 것.**

이를 가능하게 하는 것이 duck typing이다. "이 메시지를 이해하면 됩니다. 누가 올지는 모릅니다."

**소프트웨어 설계의 핵심 질문과 연결된다:**
> "이 의존을 지금 확정할 것인가, 나중으로 미룰 것인가."
- function: 지금 확정. tight, predictable, fragile.
- message: 나중으로 미룸. loose, unpredictable, resilient.

---

## 6. FP의 Bounded Context: 코드 수준에서 없다

FP의 답: **"context도 그냥 데이터야. 명시적으로 넘겨."**

```haskell
makeNoise :: (Animal -> String) -> Animal -> String
makeNoise barkImpl animal = barkImpl animal
```

FP는 "해석의 주체"라는 개념 자체를 거부하고, 그걸 함수값으로 납작하게 만든다. Dog가 bark를 해석하는 게 아니라, bark 함수가 Dog 데이터를 입력받는다. **주체가 객체로 강등된다.**

- OOP: context = 살아있는 주체. 정체성이 있고, 상태가 진화하고, 메시지를 해석하는 interpreter.
- FP: context = 그냥 데이터. 명시적으로 전달되는 frozen 값. 주체 없음.

Ambient context를 FP에서 처리하는 방법: Reader Monad (명시적 전파) 또는 고차 함수로 구현 주입.

---

## 7. OOP vs FP의 Polymorphism 대응

| 문제 | OOP/Io | FP |
|---|---|---|
| 같은 식별자 다른 해석 | Duck typing (런타임) | Type class (컴파일타임) |
| 케이스 열거형 분기 | if/else chain | Sum type + Pattern matching |
| Ambient context | Proto chain | Reader Monad |
| Effect 위임 | Actor pattern | Algebraic Effects |

**Sum type + PM = closed world**: 케이스를 미리 열거. 새 케이스 추가 시 모든 match 수정 필요. 컴파일러가 찾아주지만 수정량은 그대로.

**Type class = open world**: Go interface와 유사하나 컴파일타임 dictionary passing. 런타임 vtable인 Go interface와 차이.

---

## 8. Expression Problem: Row vs Column

```
          | Dog | Cat | Robot |
──────────┼─────┼─────┼───────┤
bark()    |  ✓  |  ✓  |   ✓   |
sound()   |  ✓  |  ✓  |   ✓   |
move()    |  ✓  |  ✓  |   ✓   |
```

OOP는 **열(type)** 로 묶는다: Dog 클래스 안에 모든 메서드. 새 타입 추가 쉽고, 새 연산 추가 어렵다.

FP는 **행(operation)** 으로 묶는다: `sound` 함수 안에 모든 케이스. 새 연산 추가 쉽고, 새 타입 추가 어렵다.

DB 비유: row-oriented(entity 인접) vs column-oriented(operation 인접). **어느 축이 더 자주 바뀌느냐가 설계의 기준이다.**

---

## 9. Lazy/Eager의 대칭적 역전

둘 다 자기가 중요하게 생각하는 곳에서 **lazy**하다:

| | Lazy한 곳 (= 핵심 가치) | Eager한 곳 (= 부차적 처리) |
|---|---|---|
| **FP** | 실행 (lazy eval — 필요할 때까지 계산 미룸) | 타입 (컴파일타임 증명) |
| **OOP** | Receiver (런타임까지 누가 받을지 미룸) | 실행 (receiver 결정되면 즉시 dispatch) |

Laziness가 각 패러다임의 핵심 능력이고, 미루는 대상이 다를 뿐이다.

---

## 10. FP의 Precision이 오히려 발목 잡는 경우

**"sum type에 하나 추가하고 match case 하나만"** — 부분적으로 거짓말이다.

```
Bird를 Animal에 추가
→ sound의 Bird case 추가
→ move의 Bird case 추가
→ bark의 Bird case 추가
→ ... 모든 pattern match 수정
```

컴파일러가 빠진 곳을 찾아주지만 변경이 수평으로 퍼진다.

더 근본적으로: FP의 explicit type은 **도메인이 안정적이라는 베팅**이다.

```
타입 정밀도 = 명세 정밀도
도메인 변화 = 명세 변화 = 타입 변화 = cascade
```

**FP가 강한 곳**: 컴파일러, 금융 계산, 프로토콜 — 도메인이 수학적으로 안정적.
**OOP/duck typing이 강한 곳**: 비즈니스 로직, 스타트업 — 요구사항이 매주 바뀜.

> **"타입을 덜 정밀하게 잡는 것도 기술이다."** 경계에서만 strict하게, 내부는 느슨하게.

---

## 11. Message != Function: 이게 OOP의 핵심

```
function: caller → [signature에 묶인 implementation] → 결과
          컴파일 타임에 확정. tight coupling.

message:  sender → "bark" → [?] → 결과
                              런타임에 receiver가 결정.
                              sender는 receiver를 모름.
```

FP의 입장: "ambiguity는 자기 기만이다. 어차피 누가 올지 알지 않냐."
OOP의 반론: "지금은 알아. 근데 6개월 뒤에도 알아?"

FP: **referential transparency** — `f(x)`는 언제나 어디서나 같은 결과. OOP duck typing은 `x.bark()`가 x가 누구냐에 따라 완전히 달라진다 = 같은 표현식이 다른 값 = referential transparency 위반.

---

## 12. 독립적 Message 개념을 가진 언어들

Class/object의 하위 개념이 아닌 독립적 message를 가진 언어들:

| 언어 | 특징 |
|---|---|
| **Smalltalk** | 원조. `Message` 객체로 reify. `thisContext message`로 런타임에 포착 |
| **Erlang/Elixir** | 가장 급진적. 메시지 = 순수 데이터(term). process와 완전 독립 |
| **CLOS** | generic function이 class 외부에 정의. `(defgeneric bark (animal))` |
| **Julia** | CLOS와 같은 철학. multiple dispatch. 메서드가 타입에 종속되지 않음 |
| **Io/Self** | prototype 기반. method가 독립 object로 임의 slot에 할당 가능 |

계보: `Smalltalk → Self → Io` / `Erlang (actor model로 급진화)` / `CLOS → Julia (generic function 계열)`

---

## 13. Elixir BEAM vs Io Scheduler

| | Elixir/BEAM | Io |
|---|---|---|
| 스케줄링 | Preemptive (reduction 기반, ~2000 reductions) | Cooperative (yield 필수) |
| 무한루프 | 다른 process 영향 없음 | 다른 coroutine 굶음 |
| 멀티코어 | scheduler per core, 진짜 병렬 | IoState 하나 = 단일 스레드 |

Io의 `yieldToEventLoop` 문제(JS event loop 굶기기)가 BEAM에서는 구조적으로 발생하지 않는다.

---

## 14. Io + WASM: 설계와 생존의 일치

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · 힙에 보존된 프레임을 tick 스케줄러가 재개한다. [레슨 9](lesson_learned_9.md)

Io의 heap 기반 frame이 WASM과 구조적으로 완벽히 맞아떨어졌다. WASM은 동기 실행이라 stack 기반 언어의 async가 근본적으로 어렵다. 반환하면 stack이 사라지기 때문이다. Io는 실행 상태를 heap에 보존하기 때문에 WASM이 완전히 종료된 후 나중에 재개해도 중단점이 살아있다. status=2 패턴이 자연스럽게 나오는 이유다.

아이러니: Io의 "sender는 receiver를 모른다" 철학이 생존 전략에도 그대로 반영됐다. JS Promise, Node.js event loop — 누가 올지 몰라도 IoFuture bridge로 받아서 해석한다. 언어의 철학이 생존 방식이 됐다.

---

## 15. Object는 설계하는 것이 아니라 발견하는 것

전통 OOP의 설계 순서: 명사(클래스) 먼저 → 그 안에 동사(메서드)를 채움.

Io의 설계 순서:
```
동사(메시지) 먼저 → 의존이 드러남 → 어디에 배치할까 → object가 서서히 윤곽을 드러냄
```

Object가 설계의 출발점이 아니라 귀결이다. 메시지들을 쓰다 보면 "이것들은 같은 맥락을 공유하네"하는 순간이 온다. 그 맥락의 경계가 object가 된다. 그래서 discovered다.

TDD와 같은 결이다: 테스트(내가 보내고 싶은 메시지)를 먼저 선언하고, 그것을 통과시키다 보면 object가 자연스럽게 나타난다. 설계해서 만드는 게 아니라 압력을 받아서 드러나는 것이다.

Alan Kay: "OOP를 만들면서 가장 후회하는 건 'object'라고 이름 붙인 것이다. 핵심은 messaging이었는데."
