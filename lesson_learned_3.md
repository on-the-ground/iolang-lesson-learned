# Io + WASM + Node.js: Lessons Learned 3

이 문서는 lesson_learned_2.md에 이어, Io의 철학적 설계에 대한 심층 논의를 기록한다.

---

## 1. `do()`는 lexical binding이 아니라 contextual binding

`do()`는 인자로 받은 코드를 **receiver의 context에서 실행**한다.

```io
IHaveX := Object clone do(x := 42)
IDontHaveX := Object clone

IHaveX do(x println)      // x를 IHaveX 슬롯에서 찾음 → 42 출력
IDontHaveX do(x println)  // x를 IDontHaveX에서 찾음 → 없음 → 예외
```

C-like lexical scope는 코드가 **어디에 작성됐는지**가 기준.
Io `do()`는 **누구에게 do()를 보냈는지 (receiver)**가 기준.

`bind()`가 아니라 `do()`인 이유: 슬롯 할당뿐 아니라 조건문, 루프, 메서드 호출 등
**임의의 코드를 실행**하는 것이기 때문. 바인딩이 아니라 실행이 본질.

---

## 2. `do()`는 object-scoped eval

```io
// "someObject야, 네 맥락에서 이거 해봐"
someObject do(x println)
```

`do()`, `doString()`, `doFile()` 은 같은 패밀리:
모두 "이 코드를 receiver를 self로 삼아 실행한다."

```io
someObject doFile("extension.io")    // 파일을 receiver context에서 실행
someObject doString("x := 42")       // 문자열을 receiver context에서 실행
```

본질: **"누구야~" "이것 좀 해봐" → receiver가 자기 세계에서 실행**

---

## 3. Io에서 scope = object (proto chain)

C-like: scope = 컴파일러가 결정한 정적 구조, 암묵적

```c
int a = 1;
{ /* a를 어디서 찾을지 프로그래머가 지정 불가 */ }
```

Io: scope = 런타임에 내가 지정한 object + 그 proto chain, 명시적

```io
obj1 do(a println)   // obj1의 세계에서 a를 찾아
obj2 do(a println)   // obj2의 세계에서 a를 찾아
```

"lexical scope"라는 개념이 Io에서 **object + proto chain으로 대체**된다.
언어가 암묵적으로 관리하던 것을 프로그래머가 명시적으로 다룰 수 있다.

proto chain 조회 순서:
```
obj → obj의 proto → proto의 proto → ... → Lobby → 없으면 예외
```

---

## 4. JS vs Io: 함수 중심 vs 객체 중심

JS가 OOP스럽지 않은 이유:
1. 철저히 stack 기반
2. object의 역할이 극도로 축소 — 함수가 메인이고, object는 ambient context 지정 수단 정도
3. 함수형 프로그래밍 냄새가 강함 (first-class function, closure 중심)

Io: **객체와 메시지 외에 아무것도 없다.**
함수도 없고, 키워드도 없고, 특별한 구문도 없다.

---

## 5. Java static의 실패: 잘못된 OOP

Java static 메서드는 함수의 implicit함을 억지로 class에 쑤셔넣었지만,
implicit을 explicit으로 승격시키는 작업은 안 했다:

```java
// 함수를 억지로 class에 넣었을 뿐
// 상태 공유도 없고, 메시지도 없고, prototype도 없고
// 그냥 namespacing용 함수
class MathUtils {
    static int add(int a, int b) { return a + b; }
}
```

OOP도 아니고 함수도 아닌 어중간한 것.

---

## 6. Procedural function → Object: 진화의 과정

함수의 implicit한 모든 것을 explicit으로 승격시키면 object + message가 된다:

| 함수의 implicit한 것 | Io에서 explicit한 것 |
|--|--|
| scope (lexical) | receiver (do()로 지정) |
| caller (stack frame) | parent frame 포인터 |
| 동기성 (무조건) | `@` (결과 봄), `@@` (결과 안 봄) |
| context (this 혼란) | object (명시적) |
| 상태 (클로저 캡처) | slot (객체에 귀속) |

함수가 퇴화한 것이 object가 아니라,
**함수가 mature해지면서 object가 된 것이다.**

Io는 procedural function의 해체 후 재조립이다.
기존에 암묵적이었던 모든 것이 first-class로 드러난다.

---

## 7. 코드는 런타임에 검사/수정 가능한 데이터: Homoiconicity

Io는 Lisp에서 이 원칙을 가져왔다:

```
"Lisp (code is a runtime-inspectable message tree)"
```

파싱 결과는 Message 객체 트리다:

```
IoMessage {
    name: "println"
    arguments: [...]
    next: (다음 메시지 포인터)
}
```

이 트리는 런타임에:
- 읽을 수 있다 (`message name`, `message argAt(0)`)
- 수정할 수 있다 (`setName()`, `setNext()`)
- 평가할 수 있다 (`doMessage()`)

Lisp S-expression(리스트)과 원칙은 같지만 표현이 다르다:
Io는 메시지 전송 구조를 그대로 반영한 Message 객체 트리.

---

## 8. `message()`와 `doMessage()`: Io의 laziness

```io
// 즉시 실행이 아니라 메시지 트리를 "캡처"
blueprint := message(
    x := 1
    y := x + 1
    y println
)

// 원하는 시점에 원하는 context에서 실행
obj1 doMessage(blueprint)
obj2 doMessage(blueprint)
```

함수형의 laziness와 대응:

| 함수형 | Io |
|--|--|
| 함수 합성 | message 트리 조합 (`setNext()`) |
| lazy evaluation | `doMessage()` 호출 전까지 실행 안 됨 |
| thunk | `message()` 로 캡처한 메시지 트리 |
| 최종 eval | `obj doMessage(blueprint)` |

단 thunk보다 강력하다:
- 검사 가능 (name, args 읽기)
- 수정 가능 (트리 재작성)
- context 명시 (`doMessage`의 receiver가 scope)

---

## 9. `if`, `while`, `for`는 언어 내장이 아니다

Io에서 제어 흐름 키워드는 컴파일러 내장이 아니라
**Io 코드로 구현된 메서드**다.

인자들이 **평가되지 않은 채로** 메시지 트리로 전달되기 때문에 가능하다:

```io
// if()를 Io 안에서 직접 구현
myif := method(
    (call sender doMessage(call message argAt(0))) ifTrue(
     call sender doMessage(call message argAt(1))) ifFalse(
     call sender doMessage(call message argAt(2)))
)

myif(foo == bar, write("true"), write("false"))
```

`call message argAt(0)` → 첫 번째 인자의 **미평가 메시지 트리**
`doMessage()` → 원하는 시점에 평가

이것이 가능한 이유: 메시지는 first-class 객체이기 때문.
DSL, 매크로, 메타프로그래밍이 특별한 장치 없이 그냥 된다.

---

## 10. Pure OOP로 Pure FP: 이미 구현되어 있다

homoiconicity + message + actor로 algebraic effect 패턴이 자연스럽게 나온다.

현재 codebase가 이미 그렇게 되어 있다:

```io
// 순수 도메인 (Io) — 효과 없음, 순수 메시지
result := HandlerActor @fetch("hello")
result await

// 효과는 actor 경계 너머 JS로 격리
HandlerActor := Object clone do(
    fetch := method(msg,
        jsfunction("return Promise.resolve(...)") call(msg)
    )
)
```

| Algebraic Effects 개념 | 이 코드에서 |
|--|--|
| effect 선언 | `@fetch` 메시지 |
| effect handler | `HandlerActor` |
| pure 도메인 | Io 로직 |
| 효과 경계 | JS bridge |

Haskell `IO monad`가 타입 시스템으로 효과를 추적한다면,
Io는 **object boundary로 효과를 격리**한다.
도달하는 곳이 같다 — 도메인은 순수하고, 효과는 경계 밖에.

---

## 11. Io의 본질

버린 것:
- 스택
- lexical scope
- 함수
- 언어 내장 키워드 (if, while, for)
- 코드와 데이터의 경계

남은 것:
```
객체, 메시지. 끝.
```

그리고 이 두 가지만으로 위에서 버린 것들을 전부 다시 만들 수 있다.
언어 안에서, 언어로.

Alan Kay의 원래 OOP 비전 + Lisp의 homoiconicity를 message passing 위에 올려놓은 것.
작은 언어인데 우주가 들어있다.

---

## 12. Proto는 Poor Man's Class인가?

표면적으로는 그렇게 보인다:

```io
Dog := Object clone        // 이거 그냥 class 아니야?
myDog := Dog clone         // 이거 그냥 instance 아니야?
```

### class 기반 OOP 반론

class는 인공적이고 정제된 bounded context를 모델링하는 수단이다.
소프트웨어는 원래 인공적 개념을 정제해서 시스템을 제어하는 것이고,
그게 class다. 합당한 주장이다.

### class의 진짜 문제

1. **도메인을 충분히 모를 초창기에 시스템의 판을 깔아버린다.**
2. **도메인 이해가 바뀌어도 초기 시각이 코드에 고정된다.**

class는 개념 모델을 언어 구조(타입 계층)에 인코딩하기 때문에 수정 비용이 크다.

### Proto도 같은 문제를 가진다

`Dog := Object clone`을 Lobby에 박고 10,000줄을 쌓으면,
proto도 class만큼 비싸게 틀려있다.

**Proto가 class보다 낫다는 주장은 이 문제의 해답이 아니다.**

### Io의 진짜 탈출구: Message-First 설계

proto vs class 논쟁은 여전히 "object의 essence를 먼저 정의하고 출발"하는 프레임이다.
Io의 진짜 주장은 다른 데 있다:

> **object의 essence를 정의하지 마라. 주고받을 message를 정의해라.**

```io
// "Dog가 뭔지"가 아니라 "Dog에게 무슨 메시지를 보낼건지"가 설계의 출발점
something bark
something move(10)
// something이 Dog든 Robot이든 상관없음 — 메시지에 응답만 하면 된다
```

object는 그 message에 응답하는 현재 최선의 구현체일 뿐이다.
개념이 바뀌면 object를 갈아끼우면 된다.

| 설계 방식 | 계약 위치 | 수정 비용 |
|---|---|---|
| class | 타입 계층 (구조) | 비쌈 |
| proto | 객체 그래프 (런타임) | 중간 |
| message-first | 메시지 프로토콜 (행동) | 가장 쌈 |

이것이 Alan Kay가 말한 OOP의 본질이다:
OOP에서 O보다 P(assing)가 중요하다.
메시지 패싱이 본질이고, 객체는 그 메시지를 처리하는 **현재의 담당자**다.

이미 우리 codebase가 그렇게 되어 있다:

```io
result := HandlerActor @fetch("hello")
// HandlerActor가 뭔지 중요한 게 아니다
// fetch 메시지에 응답하는 현재 담당자일 뿐
// 내일 MockHandlerActor로 갈아끼워도 이 줄은 안 바뀐다
```

이는 Go interface, Hexagonal Architecture의 port/adapter, Erlang PID 전부 같은 말이다:
계약은 message(interface/port/protocol), 구현은 교체 가능한 object.

---

## 13. Duck Typing의 신뢰 문제: `forward`

### 문제 제기

object와 method를 뜯어냈으니, method 안의 참조가 해당 object에 있을지 없을지 알 방법이 없다.

Go는 interface로 컴파일 타임에 계약을 검증한다:
```go
type Fetcher interface { Fetch(url string) string }
// 구현체가 이를 충족하는지 컴파일러가 확인
```

Io는 어떻게 처리하는가?

### 메커니즘: `forward`

slot 조회가 proto chain 끝까지 올라가도 없으면 → `forward` 호출:

```io
MyObject forward := method(
    write("message name = ", call message name, "\n")
    args := call message argsEvaluatedIn(call sender)
    // 여기서 뭘 할지 결정
)
```

Ruby `method_missing`, Smalltalk `doesNotUnderstand`와 같은 개념.
`forward`도 없으면 그때 exception.

특이한 점: Lobby의 기본 `forward`는 **Importer**다.
못 찾으면 그 이름의 `.io` 파일을 자동 load한다.

방어적 pre-check도 가능하다 (opt-in):
```io
if(obj respondsTo("fetch"),
    obj fetch("hello"),
    Exception raise("contract violation")
)
```

### Io의 철학적 입장

컴파일 타임 계약 검증을 의도적으로 포기했다:

> **"계약을 구조가 아니라 행동으로 정의하고, 검증은 테스트가 한다."**

이는 트레이드오프다:
- 팀이 크고 도메인이 안정적 → Go interface 압승
- 시스템이 계속 변하고 유연성이 중요 → dynamic 쪽에 이점

### `forward`는 에러 처리가 아니라 동적 proxy

`forward`가 에러 처리였다면 이름이 `onError`였을 것이다.
**`forward`인 이유는 메시지를 어딘가로 전달하는 것 자체가 정상 동작이기 때문이다.**

Go interface의 한계: **메서드를 미리 전부 열거해야 한다.**

```go
// RemoteService proxy — 메서드를 하나하나 위임해야 함
func (r RemoteProxy) Fetch(url string) string { return remote.Call("Fetch", url) }
func (r RemoteProxy) Delete(key string)       { remote.Call("Delete", key) }
func (r RemoteProxy) Store(key, val string)   { remote.Call("Store", key, val) }
// RemoteService에 메서드 추가 → interface 수정 + proxy 수정
```

Io `forward`:

```io
RemoteProxy := Object clone do(
    forward := method(
        methodName := call message name
        args := call message argsEvaluatedIn(call sender)
        RemoteService invoke(methodName, args)
    )
)

// 어떤 메시지가 올지 전혀 모르지만 전부 처리
RemoteProxy fetch("hello")
RemoteProxy delete("key")
RemoteProxy methodThatDidntExistYet("x")   // 이것도 자동 처리
```

`forward`의 실용적 패턴 3가지:

**1. Lazy loading:**
```io
LazyProxy := Object clone do(
    _real := nil
    forward := method(
        if(_real isNil, _real := HeavyObject clone)
        _real doMessage(call message, call sender)
    )
)
```

**2. 전체 logging (wrapping 없이):**
```io
LoggingProxy forward := method(
    write("[LOG] ", call message name, "\n")
    _wrapped doMessage(call message, call sender)
)
```

**3. 미래의 protocol을 지금 proxy:**
```io
// RemoteService에 나중에 추가될 메서드도 proxy 코드 변경 없이 자동 처리
```

| | Go interface | Io forward |
|---|---|---|
| 메서드 열거 | 필수 | 불필요 |
| 새 메서드 추가 시 | proxy 수정 필요 | 자동 처리 |
| 알 수 없는 메서드 | 컴파일 에러 | forward가 받음 |
| 언제 강함 | 계약이 안정적일 때 | 계약이 dynamic하거나 미정일 때 |

Go interface는 "문 목록"이다 — 들어올 수 있는 문을 전부 미리 적어둔다.
Io `forward`는 "입구에 서있는 사람"이다 — 누가 어떤 문으로 들어오든 받아서 처리한다.

---

## 14. `forward`의 본질: "모름"을 위임으로 전환

한마디로: **"나 이 메시지 모르는데, 니가 알아서 해."**

이게 에러 처리가 아닌 이유:
**"모른다"는 게 정상 동작일 수 있기 때문이다.**

```io
// RemoteProxy는 fetch 슬롯이 없다
// 근데 forward가 있다
RemoteProxy fetch("hello")

// 내부 흐름:
// "fetch? 나 몰라. forward야, 니가 처리해."
// forward: "메시지 이름이 fetch고, 인자가 hello구나. RemoteService한테 넘길게."
```

`forward`가 없었다면 → exception.
`forward`가 있다면 → **"모름"을 위임으로 전환.**

### 누구한테 넘길지는 직접 코드로 지정한다

`forward`는 그냥 method다. 언어가 자동으로 누군가에게 넘기는 게 아니라,
**"모르는 메시지가 왔을 때 실행할 코드"를 네가 정의하는 것이다.**

```io
RemoteProxy := Object clone do(
    forward := method(
        // 여기서 원하는 곳으로 보내면 됨
        RemoteService invoke(call message name, call message argsEvaluatedIn(call sender))
    )
)
```

넘길 곳이 없으면:
```io
forward := method(
    Exception raise("모르는 메시지: " .. call message name)
)
```

이게 Object의 기본 `forward` 동작이다 (= 에러).
**기본값이 에러라서 에러 처리처럼 보이는 것뿐이다.**
오버라이드하면 에러 대신 위임이 된다.

---

## 15. `forward` + `setSlot`: 동적 메서드 생성

`forward` 안에서 슬롯을 그 자리에서 만들어버릴 수 있다:

```io
DynamicObject := Object clone do(
    forward := method(
        self setSlot(call message name, method(
            "동적으로 생성된 메서드: " .. call message name
        ))
        self doMessage(call message)
    )
)

DynamicObject foo   // foo 슬롯 없음 → forward → foo 슬롯 생성 → 실행
DynamicObject foo   // 이번엔 슬롯 있음 → forward 안 탐 → 바로 실행
```

두 번째 호출부터는 `forward`를 안 탄다. **슬롯이 캐시된 것처럼 동작한다.**

이게 Rails의 `find_by_*` 패턴과 같다:

```io
// find_by_name, find_by_email 등을 메서드 정의 없이 구현
DB forward := method(
    name := call message name
    if(name beginsWithSeq("findBy"),
        column := name removePrefix("findBy") asLowercase
        self query(column, call message argsEvaluatedIn(call sender) first)
    )
)

DB findByName("alice")    // 슬롯 없음 → forward가 처리
DB findByEmail("a@b.com") // 슬롯 없음 → forward가 처리
```

**메서드 이름 자체가 인자다.** 메서드 정의 없이 무한한 API가 생긴다.

---

## 16. 슬롯의 영속성 = 자연스러운 Memoize

슬롯이 object에 귀속된 영속 저장소이기 때문에 memoize가 자연스럽게 된다:

```io
Memoized := Object clone do(
    forward := method(
        name := call message name
        args := call message argsEvaluatedIn(call sender)
        cacheKey := name .. args join(",")

        if(self hasSlot(cacheKey),
            self getSlot(cacheKey),
            result := self rawCompute(name, args)
            self setSlot(cacheKey, result)
            result
        )
    )
)
```

또는 메서드 자체를 결과값으로 교체하는 방식:

```io
// 첫 호출: 계산하고 슬롯을 결과값으로 덮어씀
// 두 번째 호출부터: 슬롯에서 바로 반환
self setSlot("fib_" .. n asString, result)
```

이게 가능한 이유가 바로 object의 본질:

> **object는 영속성을 가진다.**

함수였으면 호출 끝나면 사라진다.
object의 슬롯은 남는다.
**영속성이 곧 캐시 공간이다. 별도 자료구조 없이 object 자체가 자기 캐시다.**

---

## 17. `_` vs `__` prefix: Io 관례 vs 범언어적 관례

Io 공식 스타일 가이드의 private 슬롯 관례는 **단일 언더스코어 `_`**:

> *A slot whose name begins with an underscore (`_`) is a hint that it is internal and should not be relied on from outside.*

`__` (double underscore)는 Io 공식 스타일이 아니다. 언어별로는:
- **Python**: name mangling (`__name` → `_ClassName__name`, 실제 접근 차단)
- **JS/일반**: 비공식 "매우 내부적인 것" 강조
- **C/C++**: 구현체 예약어 (사용 금지)

`__t6` 같은 패턴은 작성자가 다른 언어 습관에서 빌린 것이다.
Io 스타일대로라면 `_t6`이 맞다.

---

## 18. try/catch 상세 메커니즘

### try의 인자

`try`는 인자를 **미평가 메시지 트리**로 받아 내부에서 실행한다.
`if`, `while`과 같은 계열 — 언어 키워드가 아니라 lazy eval 메서드다.

### catch의 타입 매칭: string이 아니라 proto chain

```io
ParseError := Exception clone

e catch(ParseError, ...)
// 내부적으로: e isKindOf(ParseError) 체크
// = ParseError가 e의 proto chain에 있냐?
```

string 매칭이 아니라 **`isKindOf` (proto chain 순회)** 로 매칭한다.
커스텀 예외도 clone이면 충분하다:

```io
NetworkError := Exception clone
DatabaseError := Exception clone

e catch(NetworkError, ...)
 catch(DatabaseError, ...)
 catch(Exception, ...)   // 타입 안 맞으면 catch가 e 반환 → 다음으로 체이닝
```

"타입"이라는 개념이 proto chain으로 대체된 것이다.

### `==>` 출력 메커니즘 (println 없이)

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · `ioEval` 출력에는 대기 전의 `println`도 들어간다. `ioCall`은 stdout을 거치지 않고 계산 결과를 돌려준다. [레슨 9](lesson_learned_9.md)

`ioEval`은 REPL evaluator를 쓴다. REPL은 **표현식의 반환값을 자동으로 `==> value` 형태로 출력**한다.

```
ioEval("test_promiseReject")
  → 메서드 호출
  → 메서드가 __t6 반환 ("caught: ...")
  → REPL: "==> caught: ..." 자동 출력   ← test harness가 캡처
```

`println`의 stdout은 `do_resume_eval`이 clear하고, `==>` 출력만 살아남는다.

- `__t6` → 반환값 → `==> caught: ...` ✓
- `__t6 println` → stdout (cleared) + 반환값 → `==> caught: ...` ✓ (결과 같음)

`f println`이 필요한 경우는 FutureProxy에 메시지를 보내 강제로 resolve해야 할 때뿐이다.

---

## 19. 모든 인자는 Lazy by Default

**Io VM의 실제 기본값: 모든 인자는 미평가 메시지 트리로 넘어간다.**

```
인자 전달           → 항상 lazy (미평가 메시지 트리)
         ↓
named parameter     → 자동 strict eval  (편의 기능, opt-in)
call message argAt  → 그대로 lazy       (raw 트리, doMessage로 원하는 시점에 eval)
```

named parameter는 lazy 위에 얹은 **편의 기능**이다.
편의 기능을 안 쓰면 lazy가 default다.

```io
// strict (named parameter 사용)
add := method(a, b, a + b)

// lazy (named parameter 없이 raw 트리 접근)
myIf := method(
    cond   := call message argAt(0)
    truthy := call message argAt(1)
    falsy  := call message argAt(2)
    (call sender doMessage(cond))
        ifTrue(call sender doMessage(truthy))
        ifFalse(call sender doMessage(falsy))
)
```

`if`, `while`, `for`, `try`가 언어 키워드가 아닌 이유:
**특별한 컴파일러 지원 없이 그냥 named parameter를 안 쓴 메서드일 뿐이다.**
커스텀 메서드도 동일하게 lazy eval로 만들 수 있다. 제약 없다.

| 함수형 | Io |
|---|---|
| eager evaluation | named parameter |
| lazy evaluation | `call message argAt(n)` |
| thunk | 미평가 메시지 트리 |
| force (강제 eval) | `doMessage` |

Haskell이 타입 시스템으로 lazy/strict를 추적한다면,
Io는 **"이름 붙이냐 마냐"** 로 결정한다.

---

## 20. Io vs Lisp / Scheme / Haskell

각 언어가 별도 메커니즘으로 해결한 것들을 Io는 **메시지 패싱 하나에서 흘러나오게** 했다:

| 언어 | 메커니즘 |
|---|---|
| Lisp | S-expression → code as data (별도 자료구조) |
| Scheme | `delay`/`force` 명시적 API |
| Haskell | 타입 시스템으로 lazy/strict 추적 |
| **Io** | **"인자는 메시지 트리다" 하나로 전부** |

특별한 문법, 타입 시스템, 별도 API 없이:
- code as data → 메시지 트리가 first-class 객체
- lazy eval → named parameter 안 쓰면 자동
- macro → `call message argAt`으로 그냥 됨
- thunk → 미평가 트리 그대로 저장
- 제어 흐름 → 그냥 메서드

설계 방향이 반대다.
저 언어들은 "이 기능이 필요하니 추가하자"고 쌓아 올렸고,
Io는 "가장 작은 핵심이 뭔가"를 찾아 내려갔다.

내려가다 보니 밑바닥에 **메시지 패싱** 하나가 남았고, 그게 전부였다.
---

## 21. Linux task_struct와 Io Object의 구조적 유사성

| Linux kernel | Io runtime |
|---|---|
| `task_struct` | Object (슬롯 + proto chain) |
| run queue | Actor message queue |
| scheduler | Io Scheduler |
| context switch | coroutine yield/resume |
| PID | object identity |
| process state | coroutine state |

둘 다 같은 insight: **실행 주체를 first-class 데이터 구조로 만들면 scheduler가 자료구조로 다룰 수 있다.**

차이는 preemption(Linux) vs cooperative scheduling(Io)뿐이다. 관리 철학은 동일하다.

---

## 22. Io에서 상태를 기록할 수 있는 유일한 곳

```
Object 슬롯. 끝.
```

다른 언어의 "기록 공간"이 Io에서 전부 슬롯으로 귀결된다:

| 다른 언어 | Io에서는 |
|---|---|
| 전역 변수 | Lobby 슬롯 |
| 지역 변수 | locals object 슬롯 |
| 클로저 캡처 | block의 생성 context object 슬롯 |
| 스택 프레임 | frame object 슬롯 |
| static 변수 | proto 슬롯 |

"어디에 저장하냐"는 질문이 사라진다. **"어느 object의 슬롯에 저장하냐"만 남는다.**

이게 procedural function 진화의 귀결이다:
- 함수는 "임시 기록 공간을 빌렸다 반납"
- object는 "기록 공간 자체를 소유"

`locals`는 method 활성화 시 생성되고 끝나면 GC되는 object다.
함수 stack frame에 대응하지만, **object이기 때문에** `call sender`로 참조 가능하고 런타임에 검사 가능하다.

---

## 23. JS get()의 범위

`JS get("name")`은 내부적으로 `globalThis["name"]`이다:

```js
js_get_global()        // → globalThis 반환
js_get_prop(obj, name) // → obj[name]
```

`globalThis`에 붙어있는 것이면 뭐든 가능하다:
```io
JS get("Promise")    // Promise 생성자
JS get("fetch")      // fetch API
JS get("setTimeout") // setTimeout
JS get("Math")       // Math 객체
JS get("myFunc")     // globalThis.myFunc = ... 으로 노출한 커스텀 함수
```

module scope 변수는 접근 불가. `globalThis.myFunc = ...`으로 노출해야 한다.

---

## 24. 비동기 대기 수단 정리 및 `@@` 오해 주의

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · 미결 JS Promise를 기다리는 동안 다른 코루틴과 큐에 든 `@@` 작업이 실행될 수 있다. [레슨 9](lesson_learned_9.md)

| | 방식 | 대기 여부 |
|---|---|---|
| `@` (futureSend) | FutureProxy 반환, 메시지 보내는 순간 resolve | **대기함** |
| `JS Promise` → `await` | 명시적 cooperative 대기 | **대기함** |
| `@@` (asyncSend) | fire-and-forget | **대기 안 함** |

`@@`는 결과에 관심 없을 때 쓰는 것이다. 비동기 "대기" 수단이 아니다.

### `await`의 정확한 모델

**Io 안에서 보면**: 그냥 동기 메시지 전송이다. 다음 줄이 값을 받아서 실행된다.

**JS까지 포함해서 보면**: Io가 통제권을 JS에 던지고(status=2), JS event loop이 Promise를 처리한 뒤 `io_resume_eval()` 콜백으로 Io를 재개한다.

heap 기반 frame 덕분에 Io가 실행 상태를 통째로 보존한 채 통제권을 JS에 넘길 수 있다.
그래서 Io 코드는 어떤 메서드도 "async 메서드"로 표시할 필요 없다. **function coloring이 없는 근본 이유다.**

---

## 25. JS event loop으로 명시적 yield하는 방법 (현재 미비)

> **2026-12-08 갱신 · io-nodejs 1.0.0-rc.1** · CPU 작업 중 Worker의 JS 이벤트 루프에 차례를 주려면 `timeSlice`를 설정할 수 있다. [레슨 9](lesson_learned_9.md)

**Io에 공식적인 "JS event loop yield" primitive가 없다.**

`yield`는 Io coroutine scheduler 안에서만 동작한다 — 다른 Io coroutine에게 양보할 뿐, JS event loop으로 나가지 않는다.

JS event loop으로 나가는 유일한 경로는 **Promise를 통한 status=2**뿐이다.

### microtask vs macrotask

```io
// Promise.resolve → microtask만 소진, macrotask는 안 돎
JS get("Promise") resolve(nil) await

// setTimeout(0) → macrotask, 진짜 event loop 한 번 돌고 옴
jsfunction("return new Promise(r => setTimeout(r, 0))") call await

// setImmediate → check phase (Node.js)
jsfunction("return new Promise(r => setImmediate(r))") call await
```

### 실용 유틸

```io
Lobby yieldToEventLoop := method(
    jsfunction("return new Promise(r => setTimeout(r, 0))") call await
)
```

### 왜 중요한가

도메인 코드가 적극적으로 yield하지 않으면 JS event loop이 굶는다(starve).
IO 콜백, 타이머, 네트워크 응답 처리가 지연된다.

Io가 JS와 cooperative하게 동작하는 모델인 만큼,
**도메인 쪽에서 주기적으로 yield하는 설계가 필수다.**

bridge 레벨에 전용 primitive(`Coroutine yieldToJS` 등)를 추가하는 것이 장기적으로 필요하다.
