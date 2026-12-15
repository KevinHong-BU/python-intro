# 10장. 함수

> 9장에서 프로그램은 같은 일을 반복할 수 있게 되었습니다. 하지만 아직 코드 덩어리에 **이름을 붙여 재사용**하지는 못합니다. 평균을 구하는 코드가 세 곳에서 필요하면 세 번 복사해야 하고, 계산 방식이 바뀌면 세 곳을 모두 고쳐야 합니다. **함수**는 코드 덩어리에 이름을 붙이고, 입력(인자)을 받아 출력(반환값)을 돌려주는 구조입니다. 사실 여러분은 이미 `print()`, `len()`, `input()`, `sum()` 같은 함수를 계속 써 왔습니다. 이 장에서는 남이 만든 함수를 쓰는 단계에서, **내 함수를 직접 만드는** 단계로 넘어갑니다.

- **강의 시간:** 1주 4시간 (50분 수업 + 10분 휴식 × 4교시 기준)
- **기준 버전:** Python 3.10 이상
- **준비물:** Python이 설치된 컴퓨터, 코드 편집기(VS Code 권장)
- **선수 지식:** 8장. 조건문, 9장. 반복문 (`for`·`while`, 누적·카운터 패턴), 6장. 리스트, 7장. 튜플·딕셔너리

## 학습 목표

이 장을 마치면 다음을 할 수 있습니다.

1. 함수가 왜 필요한지, 복사·붙여넣기의 문제와 함께 설명할 수 있다.
2. `def`로 함수를 정의하고 호출할 수 있으며, 정의와 호출의 차이를 설명할 수 있다.
3. 매개변수와 인자를 구분하고, 값을 전달받는 함수를 만들 수 있다.
4. `return`으로 값을 돌려주는 함수와 `print()`만 하는 함수의 차이를 설명할 수 있다.
5. 기본값 매개변수와 키워드 인자로 호출 방식을 유연하게 만들 수 있다.
6. `*args`로 개수가 정해지지 않은 인자를 받을 수 있다.
7. 지역 변수와 전역 변수의 범위(scope)를 설명하고, 함수 안에서 바깥 변수를 함부로 바꾸지 않을 수 있다.
8. 리스트처럼 변경 가능한 값을 함수에 넘겼을 때 일어나는 일을 설명할 수 있다.
9. 하나의 일만 하는 작은 함수로 프로그램을 나누고, `main()` 패턴으로 조립할 수 있다.
10. `lambda`와 재귀 함수의 기본 모양을 읽고 간단히 사용할 수 있다.

## 4시간 강의 흐름

| 교시 | 내용 | 핵심 활동 |
|---|---|---|
| 1교시 | 10.1 함수란 무엇인가, 10.2 함수 정의와 호출, 10.3 매개변수와 인자 | 인사말·넓이 계산을 함수로 만들기 |
| 2교시 | 10.4 반환값 `return`, 10.5 기본값과 키워드 인자, 10.6 가변 인자 | 평균·학점 함수를 만들고 결과 재사용하기 |
| 3교시 | 10.7 변수의 범위, 10.8 값 전달과 리스트, 10.9 함수 설계와 `main()` | 성적 분석 프로그램을 함수로 나누기 |
| 4교시 | 10.10 `lambda` 맛보기, 10.11 재귀 맛보기, 10.12 실전 패턴, 10.13 흔한 오류, 종합 예제·실습 | 정렬 기준 바꾸기와 팩토리얼 완성 |

> **강의 운영 팁:** 함수에서 학생들이 가장 많이 혼동하는 것은 세 가지입니다. 첫째, 정의만 하고 호출하지 않아 아무 일도 일어나지 않는 경우. 둘째, `print()`한 값을 결과라고 착각해 변수에 담으려는 경우. 셋째, 함수 안의 지역 변수를 밖에서 쓰려는 경우입니다. 실행 흐름을 화살표로 그려 "호출 지점에서 함수 본문으로 점프했다가, `return`에서 원래 자리로 돌아온다"는 그림을 반복해서 보여 주세요. 또 매개변수와 인자는 이름이 달라도 된다는 점, 함수 안에서는 매개변수 이름으로만 값을 다룬다는 점을 예제로 확인시켜 주세요.

---

## 10.1 함수란 무엇인가

### 복사·붙여넣기의 한계, 두 번째

9장에서는 반복문으로 "같은 일의 반복"을 해결했습니다. 그런데 이런 상황은 반복문으로 해결되지 않습니다.

```python
# 학생 세 명의 평균을 각각 구하는 코드
kim_scores = [85, 92, 78]
lee_scores = [90, 88, 95]
park_scores = [70, 76, 82]

kim_average = sum(kim_scores) / len(kim_scores)
lee_average = sum(lee_scores) / len(lee_scores)
park_average = sum(park_scores) / len(park_scores)

print(f"김철수 평균: {kim_average:.1f}")
print(f"이영희 평균: {lee_average:.1f}")
print(f"박민수 평균: {park_average:.1f}")
```

실행 결과:

```text
김철수 평균: 85.0
이영희 평균: 91.0
박민수 평균: 76.0
```

동작은 하지만 문제가 있습니다.

1. **같은 계산식이 세 번** 등장합니다. 소수점 반올림 방식이 바뀌면 세 곳을 모두 고쳐야 합니다.
2. 한 곳만 고치고 나머지를 잊으면 학생마다 다른 기준으로 계산되는 버그가 생깁니다.
3. 코드가 길어질수록 "이 덩어리가 무슨 일을 하는지" 한눈에 보이지 않습니다.

필요한 것은 "평균 구하기"라는 절차 자체에 이름을 붙여 두고, 점수 목록만 바꿔 가며 불러 쓰는 것입니다.

### 이미 써 온 함수들

사실 함수는 낯선 개념이 아닙니다. 지금까지 쓴 것들을 떠올려 보세요.

| 함수 | 입력(인자) | 출력(반환값) |
|---|---|---|
| `len("파이썬")` | 문자열 | 글자 수 `3` |
| `sum([1, 2, 3])` | 리스트 | 합계 `6` |
| `int("42")` | 문자열 | 정수 `42` |
| `input("이름: ")` | 안내 문구 | 사용자가 입력한 문자열 |
| `print("안녕")` | 출력할 값 | 없음 (`None`) |

함수는 **입력 → 처리 → 출력**의 상자입니다. 상자 안이 어떻게 동작하는지 몰라도, 무엇을 넣으면 무엇이 나오는지만 알면 사용할 수 있습니다. `len()`이 내부에서 글자를 어떻게 세는지 몰라도 되는 것과 같습니다.

이 장에서는 이 상자를 직접 만듭니다. 위 평균 계산을 함수로 만들면 이렇게 됩니다. 문법은 뒤에서 자세히 배우니 지금은 모양만 보세요.

```python
def average(scores):
    return sum(scores) / len(scores)

print(f"김철수 평균: {average([85, 92, 78]):.1f}")
print(f"이영희 평균: {average([90, 88, 95]):.1f}")
print(f"박민수 평균: {average([70, 76, 82]):.1f}")
```

실행 결과:

```text
김철수 평균: 85.0
이영희 평균: 91.0
박민수 평균: 76.0
```

계산식은 한 곳에만 있고, 호출하는 쪽은 "평균을 구해 달라"고 이름으로 요청합니다. 학생이 100명이 되어도 계산식은 한 줄 그대로입니다.

### 함수를 쓰면 좋은 점

1. **재사용**: 한 번 만든 코드를 여러 곳에서 호출합니다.
2. **수정 지점 단일화**: 규칙이 바뀌면 함수 한 곳만 고칩니다.
3. **읽기 쉬움**: `average(scores)`처럼 이름이 의도를 설명합니다.
4. **테스트 쉬움**: 함수 하나만 따로 호출해 결과를 확인할 수 있습니다.
5. **협업**: "평균 함수는 네가, 출력은 내가"처럼 일을 나눌 수 있습니다.

### 이번 장에서 만들 것

인사말 출력에서 시작해 넓이·평균·학점 계산, 할인·배송비 계산으로 이어집니다. 마지막 종합 예제에서는 9장의 성적 분석 프로그램을 함수로 나누어 다시 만들고, 카페 주문 금액을 계산하는 프로그램을 완성합니다. 함수를 배우면 프로그램이 "긴 한 덩어리"에서 "이름 붙은 부품들의 조립"으로 바뀝니다.

## 10.2 함수 정의와 호출

### 기본 형태

함수는 `def` 키워드로 정의합니다.

```python
def greet():
    print("안녕하세요!")
    print("파이썬 수업에 오신 것을 환영합니다.")

greet()
greet()
```

실행 결과:

```text
안녕하세요!
파이썬 수업에 오신 것을 환영합니다.
안녕하세요!
파이썬 수업에 오신 것을 환영합니다.
```

구조를 뜯어보면 이렇습니다.

```text
def 함수이름():
    함수 본문 (들여쓰기)
```

- `def`는 "함수를 정의(define)한다"는 키워드입니다.
- 함수 이름 뒤의 괄호 `()`는 "이것은 함수다"라는 표시입니다. 지금은 비어 있습니다.
- 콜론 `:` 뒤의 들여쓴 블록이 함수 본문입니다. 조건문·반복문과 같은 규칙입니다.
- `greet()`처럼 이름 뒤에 괄호를 붙여 **호출**하면 본문이 실행됩니다.

### 정의만으로는 실행되지 않는다

가장 먼저 짚어야 할 점입니다. `def` 블록은 "이런 함수가 있다"고 등록만 할 뿐, 본문을 실행하지 않습니다.

```python
def greet():
    print("안녕하세요!")

print("프로그램 시작")
# greet()를 호출하지 않았으므로 인사말은 출력되지 않습니다
print("프로그램 끝")
```

실행 결과:

```text
프로그램 시작
프로그램 끝
```

호출이 있어야 본문이 실행됩니다. 반대로, 호출은 몇 번이든 할 수 있습니다. 위 첫 예제에서 `greet()`를 두 번 호출했더니 인사말이 두 번 출력된 것을 확인하세요.

### 실행 흐름: 점프했다가 돌아오기

호출이 일어나면 실행 위치가 함수 본문으로 점프하고, 본문이 끝나면 호출했던 다음 줄로 돌아옵니다.

```python
def step_two():
    print("2단계 실행 중")

print("1단계")
step_two()
print("3단계")
```

실행 결과:

```text
1단계
2단계 실행 중
3단계
```

순서를 번호로 매기면 이렇습니다.

1. `print("1단계")` 실행
2. `step_two()` 호출 → 본문으로 점프
3. `print("2단계 실행 중")` 실행
4. 본문 끝 → 호출 지점으로 복귀
5. `print("3단계")` 실행

함수 정의가 코드 위쪽에 있어도, 실행 순서는 호출 위치가 결정합니다.

### 정의는 호출보다 먼저

함수를 호출하려면 그 전에 정의가 실행되어 있어야 합니다.

```python
# 오류 예제: 실행하면 NameError 발생
greet()

def greet():
    print("안녕하세요!")
```

실행하면 `NameError: name 'greet' is not defined` 오류가 발생합니다. 파이썬은 코드를 위에서 아래로 실행하므로, 첫 줄에서 `greet`라는 이름을 아직 모르는 상태입니다.

그래서 관례적으로 **함수 정의들을 파일 위쪽에 모아 두고, 실제 실행 코드는 아래쪽에** 둡니다. 이 구조는 10.9절의 `main()` 패턴에서 완성됩니다.

### 함수 이름 짓기

함수 이름은 변수 이름과 같은 규칙을 따릅니다(영문자·숫자·밑줄, 숫자로 시작 금지). 여기에 관례가 더해집니다.

- 소문자와 밑줄로 쓰는 snake_case: `calculate_average`, `print_receipt`
- **동사로 시작**해 동작을 드러내기: `get_grade`, `is_passed`, `count_vowels`
- 참/거짓을 돌려주는 함수는 `is_`, `has_`로 시작하면 읽기 좋습니다.
- 한 글자 이름이나 `func1`, `do_it` 같은 이름은 피하세요. 이름만 보고 무슨 일을 하는지 알 수 있어야 합니다.

```python
def print_divider():
    print("-" * 30)

print_divider()
print("성적표")
print_divider()
```

실행 결과:

```text
------------------------------
성적표
------------------------------
```

구분선 길이를 바꾸고 싶으면 함수 안의 `30`만 고치면 됩니다. 호출한 곳이 열 군데라도 마찬가지입니다.

### 함수 안에서 함수 호출하기

함수 본문에서 다른 함수를 호출할 수도 있습니다.

```python
def print_divider():
    print("-" * 30)

def print_title(title):
    print_divider()
    print(title)
    print_divider()

print_title("2026학년도 성적표")
```

실행 결과:

```text
------------------------------
2026학년도 성적표
------------------------------
```

`print_title`이 `print_divider`를 두 번 호출합니다. 작은 부품을 조합해 큰 부품을 만드는 것이 함수 설계의 기본입니다. 여기서 `title`처럼 값을 받는 부분은 다음 절에서 다룹니다.

## 10.3 매개변수와 인자: 값 전달받기

### 매개변수란

지금까지의 함수는 항상 똑같은 일만 했습니다. `greet()`는 언제나 같은 인사말을 출력합니다. 호출할 때마다 다른 값을 넣어 다른 결과를 얻으려면 **매개변수(parameter)**가 필요합니다.

```python
def greet(name):
    print(f"안녕하세요, {name}님!")

greet("김철수")
greet("이영희")
```

실행 결과:

```text
안녕하세요, 김철수님!
안녕하세요, 이영희님!
```

- 정의 쪽 괄호 안의 `name`이 **매개변수**입니다. 함수 안에서 쓰는 변수 이름입니다.
- 호출 쪽에서 실제로 넘기는 `"김철수"`가 **인자(argument)**입니다.
- 호출이 일어나는 순간, 인자 값이 매개변수에 대입됩니다. `name = "김철수"`가 자동으로 일어나는 셈입니다.

용어를 정리하면 이렇습니다.

| 용어 | 위치 | 예 |
|---|---|---|
| 매개변수 (parameter) | 함수 정의 | `def greet(name):`의 `name` |
| 인자 (argument) | 함수 호출 | `greet("김철수")`의 `"김철수"` |

일상 대화에서는 둘 다 "인자"라고 부르기도 하지만, 오류 메시지를 읽을 때 구분이 도움이 됩니다.

### 매개변수는 함수 안의 변수

매개변수는 함수 본문 안에서만 존재하는 지역 변수입니다. 호출할 때마다 새로 만들어지고, 함수가 끝나면 사라집니다. 이 점은 10.7절에서 자세히 다룹니다.

인자는 변수에 담긴 값이어도 되고, 식이어도 됩니다.

```python
def print_square(number):
    print(f"{number}의 제곱은 {number ** 2}입니다.")

value = 7
print_square(value)      # 변수 전달
print_square(3 + 4)      # 식의 결과 전달
print_square(len("파이썬"))  # 다른 함수의 결과 전달
```

실행 결과:

```text
7의 제곱은 49입니다.
7의 제곱은 49입니다.
3의 제곱은 9입니다.
```

인자는 먼저 계산되어 값 하나로 확정된 뒤 매개변수에 대입됩니다.

### 매개변수 여러 개

매개변수는 쉼표로 구분해 여러 개 둘 수 있습니다. 인자는 **순서대로** 대응합니다.

```python
def introduce(name, age, city):
    print(f"저는 {city}에 사는 {age}살 {name}입니다.")

introduce("김철수", 20, "서울")
introduce("이영희", 22, "부산")
```

실행 결과:

```text
저는 서울에 사는 20살 김철수입니다.
저는 부산에 사는 22살 이영희입니다.
```

순서를 바꾸면 의미가 달라집니다. `introduce(20, "김철수", "서울")`이라고 호출하면 오류 없이 "저는 서울에 사는 김철수살 20입니다"라는 엉뚱한 문장이 출력됩니다. 파이썬은 자료형을 검사하지 않으므로, 순서 실수는 프로그래머가 조심해야 합니다. 순서를 헷갈리기 쉬운 경우에는 10.5절의 키워드 인자를 쓰면 안전합니다.

### 인자 개수 오류

매개변수 개수와 인자 개수가 다르면 `TypeError`가 발생합니다.

```python
def add(a, b):
    print(a + b)

add(3, 5)
# 오류 예제: 아래 두 줄은 각각 TypeError 발생
# add(3)        # 인자가 부족함
# add(3, 5, 7)  # 인자가 너무 많음
```

실행 결과:

```text
8
```

`add(3)`을 실행하면 `TypeError: add() missing 1 required positional argument: 'b'`라는 메시지가 나옵니다. "필수 위치 인자 'b'가 빠졌다"는 뜻입니다. 오류 메시지에 함수 이름과 빠진 매개변수 이름이 나오니, 당황하지 말고 메시지를 읽으세요.

### 예제: 넓이와 둘레 출력하기

```python
def print_rectangle(width, height):
    area = width * height
    perimeter = (width + height) * 2
    print(f"가로 {width}, 세로 {height}인 직사각형")
    print(f"  넓이: {area}, 둘레: {perimeter}")

print_rectangle(5, 3)
print_rectangle(10, 4)
```

실행 결과:

```text
가로 5, 세로 3인 직사각형
  넓이: 15, 둘레: 16
가로 10, 세로 4인 직사각형
  넓이: 40, 둘레: 28
```

함수 안에서 만든 `area`, `perimeter`도 지역 변수입니다. 호출할 때마다 새로 계산됩니다.

### 예제: 조건문·반복문과 결합하기

함수 본문에는 지금까지 배운 모든 문법을 쓸 수 있습니다.

```python
def print_grade(score):
    if score >= 90:
        grade = "A"
    elif score >= 80:
        grade = "B"
    elif score >= 70:
        grade = "C"
    elif score >= 60:
        grade = "D"
    else:
        grade = "F"
    print(f"{score}점 → {grade}학점")

for score in [95, 83, 71, 64, 42]:
    print_grade(score)
```

실행 결과:

```text
95점 → A학점
83점 → B학점
71점 → C학점
64점 → D학점
42점 → F학점
```

8장에서 만든 학점 판정이 함수 하나로 묶였습니다. 이제 점수 목록이 어떻게 주어지든 `print_grade(점수)` 한 줄로 처리할 수 있습니다.

## 10.4 반환값: `return`으로 결과 돌려주기

### `print()`와 `return`의 차이

지금까지의 함수는 결과를 화면에 출력했습니다. 하지만 출력된 값은 프로그램이 다시 사용할 수 없습니다. 계산 결과를 변수에 담아 다음 계산에 쓰려면 `return`으로 **돌려줘야** 합니다.

```python
def add_print(a, b):
    print(a + b)

def add_return(a, b):
    return a + b

result1 = add_print(3, 5)
result2 = add_return(3, 5)
print(f"result1 = {result1}")
print(f"result2 = {result2}")
print(f"result2 * 10 = {result2 * 10}")
```

실행 결과:

```text
8
result1 = None
result2 = 8
result2 * 10 = 80
```

- `add_print`는 화면에 `8`을 보여 주지만, 돌려주는 값이 없어 `result1`에는 `None`이 담깁니다.
- `add_return`은 화면에 아무것도 보여 주지 않지만, `8`을 돌려줘서 `result2`에 담기고 이후 계산에 쓸 수 있습니다.

이 구분이 이 장에서 가장 중요합니다.

| | `print()` | `return` |
|---|---|---|
| 목적 | 사람에게 보여 주기 | 프로그램이 쓸 값 돌려주기 |
| 받는 쪽 | 화면 | 호출한 코드 (변수, 식) |
| 없으면 | 아무것도 안 보임 | `None`이 반환됨 |

**계산하는 함수는 `return`, 보여 주는 함수는 `print`**가 원칙입니다. 계산 결과를 출력까지 하고 싶으면, 호출한 쪽에서 받아서 출력하세요. 그래야 같은 계산을 출력 없이도 재사용할 수 있습니다.

### 반환값 사용하기

반환값은 변수에 담거나, 식 안에 바로 넣거나, 다른 함수의 인자로 넘길 수 있습니다.

```python
def average(scores):
    return sum(scores) / len(scores)

scores = [85, 92, 78, 90]
avg = average(scores)
print(f"평균: {avg:.1f}점")
print(f"평균의 두 배: {average(scores) * 2:.1f}")
print(f"반올림한 평균: {round(average(scores))}점")
```

실행 결과:

```text
평균: 86.2점
평균의 두 배: 172.5
반올림한 평균: 86점
```

`round(average(scores))`처럼 함수 호출을 겹쳐 쓰는 것도 가능합니다. 안쪽 호출이 먼저 실행되어 값이 확정되고, 그 값이 바깥 함수의 인자가 됩니다.

### `return`은 함수를 즉시 끝낸다

`return`이 실행되는 순간 함수는 종료되고, 그 아래 코드는 실행되지 않습니다.

```python
def check_age(age):
    if age < 0:
        return "잘못된 나이입니다."
    if age >= 20:
        return "성인입니다."
    return "미성년자입니다."

print(check_age(-5))
print(check_age(25))
print(check_age(17))
```

실행 결과:

```text
잘못된 나이입니다.
성인입니다.
미성년자입니다.
```

이 성질을 이용하면 조건을 하나씩 검사하며 일찍 빠져나오는 **조기 반환(early return)** 패턴을 만들 수 있습니다. 중첩 `if-else`보다 읽기 쉬운 경우가 많습니다.

```python
def get_grade(score):
    if score >= 90:
        return "A"
    if score >= 80:
        return "B"
    if score >= 70:
        return "C"
    if score >= 60:
        return "D"
    return "F"

for score in [95, 83, 71, 64, 42]:
    print(f"{score}점 → {get_grade(score)}학점")
```

실행 결과:

```text
95점 → A학점
83점 → B학점
71점 → C학점
64점 → D학점
42점 → F학점
```

`elif`를 쓰지 않아도 되는 이유는, 조건이 참인 순간 `return`으로 함수를 떠나기 때문입니다. 아래 조건들은 앞 조건이 거짓일 때만 검사됩니다.

### 값 없이 `return`하기, `return`이 없는 함수

`return` 뒤에 값을 쓰지 않으면 `None`을 돌려주며 종료합니다. 특정 조건에서 일찍 끝내고 싶을 때 씁니다.

```python
def print_even(numbers):
    for number in numbers:
        if number % 2 == 0:
            print(f"첫 번째 짝수: {number}")
            return
    print("짝수가 없습니다.")

print_even([1, 3, 4, 6])
print_even([1, 3, 5])
```

실행 결과:

```text
첫 번째 짝수: 4
짝수가 없습니다.
```

`return`이 아예 없는 함수는 본문이 끝나면 자동으로 `None`을 반환합니다. `print()` 함수가 그렇습니다. `print(print("안녕"))`을 실행하면 `안녕` 다음 줄에 `None`이 출력되는 이유입니다.

### 여러 값 반환하기: 튜플로 묶어 돌려주기

파이썬 함수는 값을 하나만 반환할 수 있지만, 그 하나가 튜플이면 여러 값을 한꺼번에 돌려주는 효과를 냅니다. 7장에서 배운 언패킹과 결합합니다.

```python
def analyze(scores):
    total = sum(scores)
    avg = total / len(scores)
    return total, avg, max(scores)

total, avg, best = analyze([85, 92, 78, 90])
print(f"합계: {total}, 평균: {avg:.1f}, 최고점: {best}")
```

실행 결과:

```text
합계: 345, 평균: 86.2, 최고점: 92
```

`return total, avg, max(scores)`는 사실 튜플 `(total, avg, max(scores))`를 반환하는 것입니다. 받는 쪽에서 언패킹하면 각 값이 변수에 나뉘어 담깁니다.

필요 없는 값은 밑줄 `_`로 받을 수 있습니다.

```python
def divide_with_remainder(a, b):
    return a // b, a % b

quotient, remainder = divide_with_remainder(17, 5)
print(f"몫: {quotient}, 나머지: {remainder}")

quotient, _ = divide_with_remainder(20, 6)
print(f"몫만 필요: {quotient}")
```

실행 결과:

```text
몫: 3, 나머지: 2
몫만 필요: 3
```

3장에서 배운 `divmod()`가 정확히 이렇게 동작하는 내장 함수입니다.

## 10.5 기본값 매개변수와 키워드 인자

### 기본값: 안 넘기면 정해진 값 사용

자주 쓰는 값이 정해져 있으면 매개변수에 **기본값(default value)**을 지정할 수 있습니다. 인자를 생략하면 기본값이 쓰입니다.

```python
def greet(name, greeting="안녕하세요"):
    print(f"{greeting}, {name}님!")

greet("김철수")
greet("이영희", "반갑습니다")
greet("박민수", "좋은 아침입니다")
```

실행 결과:

```text
안녕하세요, 김철수님!
반갑습니다, 이영희님!
좋은 아침입니다, 박민수님!
```

이미 써 온 내장 함수에도 기본값이 있습니다. `print()`의 `sep=" "`, `end="\n"`, `range()`의 시작값 `0`이 그렇습니다.

실전에서는 할인율, 배송비 기준처럼 "대개는 정해져 있지만 가끔 바꾸는 값"에 기본값을 둡니다.

```python
def final_price(price, discount_rate=0.1):
    return int(price * (1 - discount_rate))

print(f"기본 할인 적용: {final_price(50000):,}원")
print(f"30% 할인 적용: {final_price(50000, 0.3):,}원")
print(f"할인 없음: {final_price(50000, 0):,}원")
```

실행 결과:

```text
기본 할인 적용: 45,000원
30% 할인 적용: 35,000원
할인 없음: 50,000원
```

### 기본값 매개변수는 뒤에 둔다

기본값이 있는 매개변수는 기본값이 없는 매개변수보다 **뒤에** 와야 합니다.

```python
# 오류 예제: 실행하면 SyntaxError 발생
# def greet(greeting="안녕하세요", name):
#     print(f"{greeting}, {name}님!")
```

이유는 순서 대응 때문입니다. `greet("김철수")`라고 호출하면 인자 하나가 첫 매개변수에 들어가는데, 그게 기본값 있는 쪽이면 정작 필수인 `name`이 비게 됩니다. 그래서 파이썬은 이런 정의를 문법 오류로 막습니다. 규칙은 간단합니다. **필수 매개변수 먼저, 기본값 매개변수는 뒤에.**

### 키워드 인자: 이름으로 지정해 넘기기

호출할 때 `매개변수이름=값` 형태로 넘기면 순서를 바꿀 수 있고, 코드만 봐도 어떤 값인지 알 수 있습니다.

```python
def introduce(name, age, city):
    print(f"저는 {city}에 사는 {age}살 {name}입니다.")

introduce(name="김철수", age=20, city="서울")
introduce(city="부산", name="이영희", age=22)
introduce("박민수", city="대구", age=21)
```

실행 결과:

```text
저는 서울에 사는 20살 김철수입니다.
저는 부산에 사는 22살 이영희입니다.
저는 대구에 사는 21살 박민수입니다.
```

위치 인자(순서로 넘기는 방식)와 키워드 인자를 섞을 때는 위치 인자가 먼저 와야 합니다. `introduce(name="김철수", 20, "서울")`처럼 키워드 뒤에 위치 인자를 두면 `SyntaxError`가 발생합니다.

키워드 인자가 특히 빛나는 경우는 참/거짓 값이나 숫자가 여러 개라 순서만으로는 의미를 알 수 없을 때입니다.

```python
def create_account(name, is_admin=False, is_active=True):
    print(f"{name}: 관리자={is_admin}, 활성={is_active}")

create_account("김철수")
create_account("이영희", is_admin=True)
create_account("박민수", is_active=False)
```

실행 결과:

```text
김철수: 관리자=False, 활성=True
이영희: 관리자=True, 활성=True
박민수: 관리자=False, 활성=False
```

`create_account("이영희", True)`라고 쓰면 `True`가 무엇인지 코드를 읽는 사람이 알 수 없지만, `is_admin=True`라고 쓰면 바로 이해됩니다.

### 기본값으로 리스트를 쓰지 않기 (미리 보는 함정)

기본값은 함수가 정의될 때 **한 번만** 만들어집니다. 그래서 기본값이 리스트처럼 변경 가능한 값이면, 호출할 때마다 같은 리스트를 공유하는 사고가 생깁니다.

```python
def add_item(item, basket=[]):
    basket.append(item)
    return basket

print(add_item("사과"))
print(add_item("바나나"))
print(add_item("포도"))
```

실행 결과:

```text
['사과']
['사과', '바나나']
['사과', '바나나', '포도']
```

매번 새 바구니를 기대했지만, 이전 항목이 남아 있습니다. 기본값 리스트가 한 번만 만들어져 계속 재사용되기 때문입니다.

올바른 패턴은 기본값을 `None`으로 두고, 함수 안에서 새 리스트를 만드는 것입니다.

```python
def add_item(item, basket=None):
    if basket is None:
        basket = []
    basket.append(item)
    return basket

print(add_item("사과"))
print(add_item("바나나"))
print(add_item("포도", ["우유"]))
```

실행 결과:

```text
['사과']
['바나나']
['우유', '포도']
```

"기본값에 리스트·딕셔너리·집합을 직접 쓰지 않는다"는 규칙으로 기억하세요. 숫자·문자열·`True`/`False`·`None` 같은 불변 값은 안전합니다.

## 10.6 가변 인자: 개수가 정해지지 않은 입력 받기

### `*args`: 위치 인자를 튜플로 모으기

`sum()`은 리스트를 받지만, `max(3, 7, 5)`처럼 값을 나열해서 넘기는 함수도 있습니다. 매개변수 이름 앞에 `*`를 붙이면 남는 위치 인자들이 튜플로 모입니다.

```python
def total(*numbers):
    print(f"받은 값들: {numbers}")
    return sum(numbers)

print(total(1, 2, 3))
print(total(10, 20))
print(total(5))
print(total())
```

실행 결과:

```text
받은 값들: (1, 2, 3)
6
받은 값들: (10, 20)
30
받은 값들: (5,)
5
받은 값들: ()
0
```

`*numbers`는 "몇 개가 오든 튜플로 묶어 `numbers`에 담아라"는 뜻입니다. 인자가 없으면 빈 튜플이 됩니다. 관례적으로 이름은 `args`(arguments의 줄임말)를 많이 쓰지만, 의미 있는 이름(`*numbers`, `*scores`)이 더 읽기 좋습니다.

고정 매개변수와 함께 쓸 수도 있습니다. 고정 매개변수가 먼저 값을 받고, 나머지가 `*args`로 모입니다.

```python
def average_of(name, *scores):
    avg = sum(scores) / len(scores)
    print(f"{name} 평균: {avg:.1f}점 ({len(scores)}과목)")

average_of("김철수", 85, 92, 78)
average_of("이영희", 90, 88, 95, 100)
```

실행 결과:

```text
김철수 평균: 85.0점 (3과목)
이영희 평균: 93.2점 (4과목)
```

### 리스트를 펼쳐서 넘기기: 호출 쪽의 `*`

반대 방향도 가능합니다. 리스트 앞에 `*`를 붙여 호출하면 원소들이 낱개 인자로 펼쳐집니다.

```python
def total(*numbers):
    return sum(numbers)

scores = [85, 92, 78, 90]
print(total(*scores))
print(max(*scores))
```

실행 결과:

```text
345
92
```

`total(*scores)`는 `total(85, 92, 78, 90)`과 같습니다. 7장에서 배운 언패킹의 별표와 같은 기호입니다. 정의 쪽 `*`는 "모으기", 호출 쪽 `*`는 "펼치기"로 기억하세요.

### `**kwargs`: 키워드 인자를 딕셔너리로 모으기

매개변수 앞에 `**`를 붙이면 키워드 인자들이 딕셔너리로 모입니다.

```python
def print_profile(name, **info):
    print(f"이름: {name}")
    for key, value in info.items():
        print(f"  {key}: {value}")

print_profile("김철수", 나이=20, 도시="서울", 전공="컴퓨터공학")
print_profile("이영희", 나이=22)
```

실행 결과:

```text
이름: 김철수
  나이: 20
  도시: 서울
  전공: 컴퓨터공학
이름: 이영희
  나이: 22
```

`info`는 `{"나이": 20, "도시": "서울", "전공": "컴퓨터공학"}` 같은 딕셔너리입니다. 어떤 항목이 올지 미리 알 수 없을 때 씁니다. 관례적인 이름은 `kwargs`(keyword arguments)입니다.

호출 쪽에서 딕셔너리를 `**`로 펼치는 것도 가능합니다.

```python
def introduce(name, age, city):
    print(f"저는 {city}에 사는 {age}살 {name}입니다.")

info = {"name": "김철수", "age": 20, "city": "서울"}
introduce(**info)
```

실행 결과:

```text
저는 서울에 사는 20살 김철수입니다.
```

딕셔너리의 키가 매개변수 이름과 일치해야 합니다.

### 언제 가변 인자를 쓸까

가변 인자는 편리하지만, 남용하면 함수가 무엇을 받는지 알기 어려워집니다.

- 개수가 정말로 유동적일 때: 합계, 평균, 최댓값처럼 값 나열이 자연스러운 경우
- 고정된 개수가 정해져 있을 때는 일반 매개변수가 더 명확합니다.
- 리스트 하나를 받는 방식(`average([85, 92])`)과 나열 방식(`average(85, 92)`) 중, 데이터가 이미 리스트로 모여 있다면 리스트 방식이 편합니다.

초보 단계에서는 `*args`의 모양을 읽을 수 있으면 충분합니다. `print()`가 값을 여러 개 받을 수 있는 이유가 바로 이 가변 인자입니다.

## 10.7 변수의 범위: 지역 변수와 전역 변수

### 지역 변수: 함수 안에서만 산다

함수 안에서 만든 변수와 매개변수는 **지역 변수(local variable)**입니다. 함수 밖에서는 보이지 않습니다.

```python
def calculate():
    result = 10 + 20
    print(f"함수 안: {result}")

calculate()
# 오류 예제: 아래 줄은 NameError 발생
# print(result)
```

실행 결과:

```text
함수 안: 30
```

`print(result)`를 함수 밖에서 실행하면 `NameError: name 'result' is not defined`가 발생합니다. `result`는 `calculate()`가 실행되는 동안만 존재하고, 함수가 끝나면 사라지기 때문입니다.

이 격리는 장점입니다. 함수 안에서 어떤 변수 이름을 쓰든 바깥 코드와 충돌하지 않습니다. 두 함수가 모두 `total`이라는 지역 변수를 써도 서로 간섭하지 않습니다.

```python
def sum_scores(scores):
    total = sum(scores)
    return total

def sum_prices(prices):
    total = sum(prices)
    return total

print(sum_scores([85, 92, 78]))
print(sum_prices([4500, 5000, 4000]))
```

실행 결과:

```text
255
13500
```

### 전역 변수: 함수 밖에서 만든 변수

함수 밖(파일의 최상위)에서 만든 변수는 **전역 변수(global variable)**입니다. 함수 안에서 **읽는 것**은 가능합니다.

```python
school_name = "한국대학교"

def print_school():
    print(f"학교: {school_name}")

print_school()
print(f"밖에서도: {school_name}")
```

실행 결과:

```text
학교: 한국대학교
밖에서도: 한국대학교
```

### 함수 안에서 전역 변수에 대입하면 지역 변수가 된다

함수 안에서 같은 이름에 대입하면, 그 이름은 전역 변수가 아니라 **새 지역 변수**로 취급됩니다. 바깥 변수는 바뀌지 않습니다.

```python
count = 0

def increase():
    count = 1
    print(f"함수 안 count: {count}")

increase()
print(f"함수 밖 count: {count}")
```

실행 결과:

```text
함수 안 count: 1
함수 밖 count: 0
```

`increase()` 안의 `count = 1`은 지역 변수 `count`를 새로 만든 것이고, 전역 `count`는 그대로 `0`입니다. "함수 안에서 값을 바꿨는데 밖에 반영이 안 된다"는 초보자의 단골 질문이 바로 이 상황입니다.

더 헷갈리는 경우도 있습니다. 대입이 함수 안에 있으면, 그 이름 전체가 지역 변수로 간주되어 대입 전에 읽으려 하면 오류가 납니다.

```python
count = 0

def increase():
    # 오류 예제: 실행하면 UnboundLocalError 발생
    count = count + 1
    print(count)

# increase()
```

`count = count + 1`에서 오른쪽 `count`는 아직 값이 없는 지역 변수로 해석되어 `UnboundLocalError`가 발생합니다. 전역 `count`를 읽으려던 의도와 다르게 동작하는 것입니다.

### `global` 키워드와 그 대가

함수 안에서 전역 변수를 정말로 바꾸려면 `global` 선언이 필요합니다.

```python
count = 0

def increase():
    global count
    count += 1

increase()
increase()
increase()
print(f"count: {count}")
```

실행 결과:

```text
count: 3
```

동작은 하지만, `global`은 가급적 피하는 것이 좋습니다.

- 어떤 함수가 전역 변수를 바꾸는지 코드를 일일이 뒤져야 합니다.
- 함수 실행 순서에 따라 결과가 달라져 버그를 찾기 어렵습니다.
- 함수를 따로 테스트하기 어렵습니다. 전역 상태가 준비되어 있어야 하기 때문입니다.

### 권장 패턴: 인자로 받고, 반환으로 돌려주기

전역 변수에 의존하는 대신, 필요한 값은 매개변수로 받고 결과는 `return`으로 돌려주는 것이 원칙입니다.

```python
# 나쁜 예: 전역 변수에 의존
total = 0

def add_score_bad(score):
    global total
    total += score

# 좋은 예: 인자와 반환값만 사용
def add_score(current_total, score):
    return current_total + score

total = 0
total = add_score(total, 85)
total = add_score(total, 92)
print(f"합계: {total}")
```

실행 결과:

```text
합계: 177
```

좋은 예의 함수는 입력이 같으면 출력이 항상 같습니다. 이런 함수를 **순수 함수**라고 하며, 이해와 테스트가 쉽습니다. 상수처럼 변하지 않는 값(예: `TAX_RATE = 0.1`)을 전역으로 두고 읽기만 하는 것은 괜찮습니다. 문제는 전역 변수를 함수 안에서 **바꾸는** 경우입니다.

### 이름이 겹칠 때: 안쪽이 우선

지역 변수와 전역 변수의 이름이 같으면 함수 안에서는 지역 변수가 우선합니다.

```python
name = "전역 이름"

def show():
    name = "지역 이름"
    print(f"함수 안: {name}")

show()
print(f"함수 밖: {name}")
```

실행 결과:

```text
함수 안: 지역 이름
함수 밖: 전역 이름
```

혼동을 피하려면 전역 상수는 대문자로 쓰는 관례(`MAX_SCORE = 100`)를 따르고, 지역 변수와 이름이 겹치지 않게 하는 것이 좋습니다.

## 10.8 값 전달 방식: 숫자와 리스트의 차이

### 불변 값은 함수 안에서 바꿔도 밖이 안전하다

숫자, 문자열, 튜플처럼 변경할 수 없는(불변) 값을 넘기면, 함수 안에서 매개변수에 다른 값을 대입해도 바깥 변수는 영향을 받지 않습니다.

```python
def double(number):
    number = number * 2
    print(f"함수 안: {number}")

value = 10
double(value)
print(f"함수 밖: {value}")
```

실행 결과:

```text
함수 안: 20
함수 밖: 10
```

매개변수 `number`는 처음에 `value`와 같은 값 `10`을 가리키지만, `number = number * 2`는 지역 변수 `number`가 새 값 `20`을 가리키게 바꿀 뿐, 바깥 `value`와는 무관합니다.

### 리스트는 함수 안에서 바꾸면 밖도 바뀐다

리스트, 딕셔너리, 집합처럼 변경 가능한(가변) 값을 넘기면 이야기가 다릅니다. 매개변수와 바깥 변수가 **같은 객체**를 가리키므로, 함수 안에서 원소를 바꾸면 바깥에서도 바뀐 내용이 보입니다.

```python
def add_bonus(scores):
    scores.append(100)

my_scores = [85, 92, 78]
add_bonus(my_scores)
print(f"호출 후: {my_scores}")
```

실행 결과:

```text
호출 후: [85, 92, 78, 100]
```

6장에서 배운 별칭(aliasing) 현상과 같습니다. `scores`와 `my_scores`는 같은 리스트의 두 이름입니다. `append()`는 리스트 자체를 수정하므로 양쪽에서 모두 보입니다.

원소 값을 바꾸는 경우도 마찬가지입니다.

```python
def raise_all(scores, amount):
    for i in range(len(scores)):
        scores[i] += amount

scores = [70, 80, 90]
raise_all(scores, 5)
print(scores)
```

실행 결과:

```text
[75, 85, 95]
```

### 재대입과 수정의 차이

핵심은 "매개변수에 새 값을 대입하는 것"과 "객체 자체를 수정하는 것"의 차이입니다.

```python
def replace_list(items):
    items = [1, 2, 3]
    print(f"함수 안: {items}")

def modify_list(items):
    items.append(99)
    print(f"함수 안: {items}")

numbers = [10, 20]
replace_list(numbers)
print(f"replace 후 밖: {numbers}")
modify_list(numbers)
print(f"modify 후 밖: {numbers}")
```

실행 결과:

```text
함수 안: [1, 2, 3]
replace 후 밖: [10, 20]
함수 안: [10, 20, 99]
modify 후 밖: [10, 20, 99]
```

- `items = [1, 2, 3]`은 지역 변수 `items`가 새 리스트를 가리키게 할 뿐, 바깥 리스트는 그대로입니다.
- `items.append(99)`는 같은 객체를 수정하므로 바깥에서도 보입니다.

### 원본을 지키고 싶을 때: 복사본 넘기기

함수가 원본을 바꾸지 않게 하려면 복사본을 넘기거나, 함수 안에서 새 리스트를 만들어 반환하세요.

```python
def raised_scores(scores, amount):
    result = []
    for score in scores:
        result.append(score + amount)
    return result

scores = [70, 80, 90]
new_scores = raised_scores(scores, 5)
print(f"원본: {scores}")
print(f"새 목록: {new_scores}")
```

실행 결과:

```text
원본: [70, 80, 90]
새 목록: [75, 85, 95]
```

리스트 컴프리헨션(9.12절)을 쓰면 더 짧게 쓸 수 있습니다.

```python
def raised_scores(scores, amount):
    return [score + amount for score in scores]

scores = [70, 80, 90]
print(raised_scores(scores, 5))
print(scores)
```

실행 결과:

```text
[75, 85, 95]
[70, 80, 90]
```

호출하는 쪽에서 복사본을 넘기는 방법도 있습니다.

```python
def add_bonus(scores):
    scores.append(100)
    return scores

my_scores = [85, 92, 78]
result = add_bonus(my_scores.copy())
print(f"원본: {my_scores}")
print(f"결과: {result}")
```

실행 결과:

```text
원본: [85, 92, 78]
결과: [85, 92, 78, 100]
```

### 설계 지침

- 함수가 인자를 수정하는지, 새 값을 반환하는지 **하나로 정하고 일관되게** 유지하세요.
- 초보 단계에서는 "원본을 건드리지 않고 새 값을 반환"하는 쪽이 예측하기 쉽습니다.
- 수정이 목적인 함수라면 이름에 드러내세요. 예: `sort_in_place`, `add_to_cart`.
- 딕셔너리도 리스트와 같습니다. 함수 안에서 키를 추가하면 바깥 딕셔너리에도 반영됩니다.

```python
def register(student, course):
    student["수강 과목"] = course

kim = {"이름": "김철수", "나이": 20}
register(kim, "파이썬")
print(kim)
```

실행 결과:

```text
{'이름': '김철수', '나이': 20, '수강 과목': '파이썬'}
```

## 10.9 함수 설계: 나누고, 이름 붙이고, 조립하기

### 하나의 함수는 하나의 일만

좋은 함수는 한 가지 일만 합니다. "평균을 구하고, 학점을 정하고, 출력까지 하는" 함수보다, 각각을 나눈 함수가 재사용하기 쉽습니다.

```python
# 나누기 전: 계산과 출력이 섞인 함수
def process_scores(scores):
    avg = sum(scores) / len(scores)
    if avg >= 90:
        grade = "A"
    elif avg >= 80:
        grade = "B"
    elif avg >= 70:
        grade = "C"
    elif avg >= 60:
        grade = "D"
    else:
        grade = "F"
    print(f"평균 {avg:.1f}점, 학점 {grade}")

process_scores([85, 92, 78, 90])
```

실행 결과:

```text
평균 86.2점, 학점 B
```

```python
# 나눈 뒤: 계산 함수와 출력 함수를 분리
def average(scores):
    return sum(scores) / len(scores)

def grade_of(score):
    if score >= 90:
        return "A"
    if score >= 80:
        return "B"
    if score >= 70:
        return "C"
    if score >= 60:
        return "D"
    return "F"

def print_report(name, scores):
    avg = average(scores)
    print(f"{name}: 평균 {avg:.1f}점, 학점 {grade_of(avg)}")

print_report("김철수", [85, 92, 78, 90])
print_report("이영희", [95, 98, 92, 96])
```

실행 결과:

```text
김철수: 평균 86.2점, 학점 B
이영희: 평균 95.2점, 학점 A
```

나눈 뒤에는 `average()`만 따로, `grade_of()`만 따로 재사용할 수 있습니다. 학점 기준이 바뀌면 `grade_of()` 한 곳만 고치면 됩니다.

### 입력·처리·출력 나누기

프로그램은 대체로 세 단계로 나뉩니다.

1. **입력**: `input()`으로 받거나 데이터 준비
2. **처리**: 계산과 판정 (순수 함수로 만들기 좋음)
3. **출력**: 결과 보여 주기

처리 함수를 입력·출력과 분리하면, 같은 계산을 화면 출력에도, 파일 저장(12장)에도 재사용할 수 있습니다.

```python
def shipping_fee(order_amount):
    if order_amount >= 50000:
        return 0
    return 3000

def total_payment(order_amount):
    return order_amount + shipping_fee(order_amount)

for amount in [32000, 50000, 78000]:
    print(f"주문 {amount:,}원 → 배송비 {shipping_fee(amount):,}원, "
          f"총 {total_payment(amount):,}원")
```

실행 결과:

```text
주문 32,000원 → 배송비 3,000원, 총 35,000원
주문 50,000원 → 배송비 0원, 총 50,000원
주문 78,000원 → 배송비 0원, 총 78,000원
```

8장에서 조건문으로 만들었던 배송비 계산이 함수로 묶였습니다. 무료 배송 기준이 바뀌면 `shipping_fee()`만 고치면 됩니다.

### 문서화 문자열(docstring)

함수 본문 첫 줄에 문자열을 쓰면 그 함수의 설명서가 됩니다. 이를 docstring이라고 합니다.

```python
def average(scores):
    """점수 목록의 평균을 반환한다. 빈 목록은 허용하지 않는다."""
    return sum(scores) / len(scores)

print(average([80, 90, 100]))
print(average.__doc__)
```

실행 결과:

```text
90.0
점수 목록의 평균을 반환한다. 빈 목록은 허용하지 않는다.
```

긴 설명은 삼중 따옴표로 여러 줄을 쓸 수 있습니다.

```python
def final_price(price, discount_rate=0.1):
    """할인 적용 후 최종 가격을 반환한다.

    price: 원래 가격(원)
    discount_rate: 할인율 (0.1이면 10%)
    """
    return int(price * (1 - discount_rate))

print(f"{final_price(50000):,}원")
```

실행 결과:

```text
45,000원
```

모든 함수에 docstring이 필요한 것은 아니지만, 이름만으로 알기 어려운 함수의 규칙(단위, 허용 범위, 반환값의 의미)은 적어 두는 것이 좋습니다.

### `main()` 패턴: 프로그램의 입구

함수 정의를 위에 모아 두고, 실행 코드는 `main()` 함수에 넣어 마지막에 호출하는 구조가 관례입니다.

```python
def average(scores):
    return sum(scores) / len(scores)

def grade_of(score):
    if score >= 90:
        return "A"
    if score >= 80:
        return "B"
    if score >= 70:
        return "C"
    if score >= 60:
        return "D"
    return "F"

def main():
    scores = [85, 92, 78, 90]
    avg = average(scores)
    print(f"평균: {avg:.1f}점")
    print(f"학점: {grade_of(avg)}")

main()
```

실행 결과:

```text
평균: 86.2점
학점: B
```

이 구조의 장점은 이렇습니다.

- 파일 위쪽은 부품(함수 정의), 아래쪽은 조립(실행)이라 구조가 한눈에 보입니다.
- `main()` 안의 변수도 지역 변수라 전역 변수가 늘어나지 않습니다.
- 11장에서 모듈을 배울 때 `if __name__ == "__main__":` 패턴으로 자연스럽게 이어집니다. 지금은 `main()` 호출 한 줄로 충분합니다.

### 함수 크기 감각

- 본문이 화면 한 페이지를 넘어가면 나누는 것을 검토하세요.
- 같은 코드 덩어리가 두 번 이상 등장하면 함수로 뽑을 신호입니다.
- 반대로, 한 줄짜리 계산까지 전부 함수로 만들면 오히려 읽기 어려워집니다. 이름이 의도를 설명해 줄 때 가치가 생깁니다.
- 매개변수가 5개를 넘어가면 딕셔너리나 리스트로 묶는 것을 검토하세요.

## 10.10 `lambda` 맛보기: 이름 없는 작은 함수

### 기본 형태

`lambda`는 한 줄짜리 작은 함수를 이름 없이 만드는 문법입니다.

```python
square = lambda x: x ** 2
print(square(5))
print(square(9))
```

실행 결과:

```text
25
81
```

`lambda x: x ** 2`는 아래 함수와 같습니다.

```python
def square(x):
    return x ** 2

print(square(5))
```

실행 결과:

```text
25
```

- `lambda` 뒤에 매개변수를 쓰고, 콜론 뒤에 반환할 식 하나를 씁니다.
- `return`을 쓰지 않습니다. 식의 결과가 자동으로 반환됩니다.
- 문장(`if` 문, `for` 문, 대입)은 넣을 수 없고 식 하나만 가능합니다.

이름을 붙여 여러 번 쓸 함수라면 `def`가 더 명확합니다. `lambda`의 진가는 **다른 함수에 인자로 넘길 때** 드러납니다.

### `sorted()`의 정렬 기준 바꾸기

6장에서 `sorted()`를 배웠습니다. `key` 인자에 함수를 넘기면 그 함수의 반환값을 기준으로 정렬합니다.

```python
words = ["banana", "kiwi", "apple", "fig"]
print(sorted(words))
print(sorted(words, key=len))
print(sorted(words, key=lambda word: word[-1]))
```

실행 결과:

```text
['apple', 'banana', 'fig', 'kiwi']
['fig', 'kiwi', 'apple', 'banana']
['banana', 'apple', 'fig', 'kiwi']
```

- `key=len`: 글자 수 기준 정렬. 이미 있는 함수는 이름만 넘기면 됩니다(괄호 없이).
- `key=lambda word: word[-1]`: 마지막 글자 기준 정렬. `banana`의 `a`, `apple`의 `e`, `fig`의 `g`, `kiwi`의 `i` 순서입니다.

튜플·딕셔너리 목록 정렬에서 특히 자주 씁니다.

```python
students = [("김철수", 85), ("이영희", 92), ("박민수", 78)]
by_score = sorted(students, key=lambda student: student[1])
by_score_desc = sorted(students, key=lambda student: student[1], reverse=True)
print(by_score)
print(by_score_desc)
```

실행 결과:

```text
[('박민수', 78), ('김철수', 85), ('이영희', 92)]
[('이영희', 92), ('김철수', 85), ('박민수', 78)]
```

```python
products = [
    {"이름": "무선 마우스", "가격": 32000},
    {"이름": "키보드", "가격": 89000},
    {"이름": "노트북 거치대", "가격": 45000},
]
for product in sorted(products, key=lambda p: p["가격"]):
    print(f"{product['이름']}: {product['가격']:,}원")
```

실행 결과:

```text
무선 마우스: 32,000원
노트북 거치대: 45,000원
키보드: 89,000원
```

### 함수를 인자로 받는다는 것

`sorted(..., key=함수)`에서 보듯, 파이썬에서는 함수 자체를 값처럼 넘길 수 있습니다. 괄호를 붙이면 호출한 **결과**가 넘어가고, 괄호 없이 이름만 쓰면 **함수 자체**가 넘어갑니다.

```python
def double(x):
    return x * 2

numbers = [1, 2, 3, 4]
print(list(map(double, numbers)))
print(list(map(lambda x: x * 2, numbers)))
print([x * 2 for x in numbers])
```

실행 결과:

```text
[2, 4, 6, 8]
[2, 4, 6, 8]
[2, 4, 6, 8]
```

`map(함수, 목록)`은 각 원소에 함수를 적용합니다. 5장에서 쓴 `map(int, input().split())`이 바로 이 형태였습니다. 리스트 컴프리헨션으로도 같은 일을 할 수 있으니, 읽기 쉬운 쪽을 고르면 됩니다.

조건에 맞는 원소만 고르는 `filter()`도 있습니다.

```python
scores = [85, 42, 92, 58, 77]
passed = list(filter(lambda score: score >= 60, scores))
print(passed)
print([score for score in scores if score >= 60])
```

실행 결과:

```text
[85, 92, 77]
[85, 92, 77]
```

### `lambda` 사용 지침

- 한 줄 식으로 끝나고, 그 자리에서 한 번만 쓸 때 적합합니다.
- 두 줄 이상이 필요하거나 여러 곳에서 쓰면 `def`로 이름을 붙이세요.
- `lambda`에 이름을 붙여 변수에 담는 것은 가능하지만, 그럴 바에는 `def`가 명확합니다.
- 초보 단계에서는 `sorted(key=...)`를 읽고 쓸 수 있으면 충분합니다.

## 10.11 재귀 함수 맛보기: 자기 자신을 호출하기

### 팩토리얼로 보는 재귀

함수는 자기 자신을 호출할 수도 있습니다. 이를 **재귀(recursion)**라고 합니다. 대표적인 예가 팩토리얼입니다. `5! = 5 × 4 × 3 × 2 × 1 = 120`입니다.

팩토리얼에는 이런 규칙이 있습니다.

- `n! = n × (n-1)!`
- `0! = 1`, `1! = 1` (더 이상 쪼개지 않는 지점)

이 규칙을 그대로 코드로 옮기면 재귀 함수가 됩니다.

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

print(factorial(5))
print(factorial(1))
print(factorial(0))
print(factorial(10))
```

실행 결과:

```text
120
1
1
3628800
```

### 실행 과정 따라가기

`factorial(4)`를 호출하면 이렇게 전개됩니다.

```text
factorial(4)
= 4 * factorial(3)
= 4 * (3 * factorial(2))
= 4 * (3 * (2 * factorial(1)))
= 4 * (3 * (2 * 1))
= 24
```

호출이 안쪽으로 파고들었다가, 가장 작은 문제(`factorial(1)`)의 답이 정해지면 바깥쪽으로 돌아오며 곱셈이 완성됩니다.

재귀 함수에는 반드시 두 요소가 필요합니다.

1. **종료 조건(base case)**: 더 이상 재귀 호출하지 않고 바로 반환하는 경우. 위 예제의 `if n <= 1: return 1`입니다.
2. **작아지는 입력**: 재귀 호출할 때마다 문제가 작아져 종료 조건에 가까워져야 합니다. 위 예제의 `n - 1`입니다.

종료 조건이 없거나 입력이 작아지지 않으면 호출이 끝없이 이어져 `RecursionError`가 발생합니다. `while` 문의 무한 루프와 같은 종류의 실수입니다.

```python
# 오류 예제: 종료 조건이 없어 RecursionError 발생
# def countdown(n):
#     print(n)
#     countdown(n - 1)
#
# countdown(3)
```

### 반복문과 비교하기

팩토리얼은 반복문으로도 만들 수 있습니다.

```python
def factorial_loop(n):
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result

print(factorial_loop(5))
print(factorial_loop(10))
```

실행 결과:

```text
120
3628800
```

어느 쪽이 항상 낫지는 않습니다. 재귀는 "문제를 같은 모양의 작은 문제로 쪼갤 수 있을 때" 코드가 수학 정의와 닮아 읽기 쉽습니다. 반면 반복문은 실행 과정을 따라가기 쉽고, 아주 큰 입력에서도 호출 깊이 제한에 걸리지 않습니다. 초보 단계에서는 재귀의 모양과 종료 조건의 중요성을 이해하면 충분합니다.

### 예제: 1부터 n까지의 합

```python
def sum_to(n):
    if n <= 1:
        return n
    return n + sum_to(n - 1)

print(sum_to(10))
print(sum_to(100))
```

실행 결과:

```text
55
5050
```

`sum_to(100)`은 `100 + 99 + ... + 1`을 재귀로 계산합니다. 다만 `n`이 수천 단위가 되면 파이썬의 재귀 깊이 제한(약 1000)에 걸리므로, 큰 입력은 반복문이 안전합니다.

### 예제: 거듭제곱

```python
def power(base, exponent):
    if exponent == 0:
        return 1
    return base * power(base, exponent - 1)

print(power(2, 10))
print(power(3, 4))
print(power(5, 0))
```

실행 결과:

```text
1024
81
1
```

물론 실제로는 `2 ** 10`을 쓰면 됩니다. 재귀의 구조를 익히는 연습으로 보세요.

## 10.12 실전 패턴

지금까지 배운 내용을 실제 프로그램에서 자주 쓰는 모양으로 정리합니다.

### 패턴 1: 판정 함수 (`is_`로 시작, 참/거짓 반환)

조건 검사를 함수로 만들면 `if` 문이 문장처럼 읽힙니다.

```python
def is_even(number):
    return number % 2 == 0

def is_passed(score):
    return score >= 60

def is_valid_age(age):
    return 0 <= age <= 150

for number in [3, 4, 7, 10]:
    if is_even(number):
        print(f"{number}은(는) 짝수")
print(is_passed(85), is_passed(42))
print(is_valid_age(25), is_valid_age(-3))
```

실행 결과:

```text
4은(는) 짝수
10은(는) 짝수
True False
True False
```

비교식 자체가 이미 `True`/`False`이므로 `if 조건: return True else: return False`라고 길게 쓸 필요가 없습니다. 식을 그대로 반환하세요.

### 패턴 2: 변환 함수 (입력 하나 → 출력 하나)

단위 변환, 서식 변환처럼 값 하나를 다른 값으로 바꾸는 함수입니다.

```python
def celsius_to_fahrenheit(celsius):
    return celsius * 9 / 5 + 32

def km_to_miles(km):
    return km * 0.621371

def format_won(amount):
    return f"{amount:,}원"

for celsius in [0, 20, 36.5, 100]:
    print(f"{celsius}°C = {celsius_to_fahrenheit(celsius):.1f}°F")
print(f"10km = {km_to_miles(10):.2f}마일")
print(format_won(1234567))
```

실행 결과:

```text
0°C = 32.0°F
20°C = 68.0°F
36.5°C = 97.7°F
100°C = 212.0°F
10km = 6.21마일
1,234,567원
```

### 패턴 3: 목록을 받아 통계 반환하기

9장의 누적·카운터 패턴을 함수로 감싼 형태입니다.

```python
def count_passed(scores, cutoff=60):
    count = 0
    for score in scores:
        if score >= cutoff:
            count += 1
    return count

def best_student(names, scores):
    best_index = 0
    for i in range(len(scores)):
        if scores[i] > scores[best_index]:
            best_index = i
    return names[best_index], scores[best_index]

names = ["김철수", "이영희", "박민수", "최지우"]
scores = [85, 92, 78, 90]
print(f"합격자: {count_passed(scores)}명")
print(f"80점 이상: {count_passed(scores, 80)}명")
name, score = best_student(names, scores)
print(f"최고 점수: {name} {score}점")
```

실행 결과:

```text
합격자: 4명
80점 이상: 3명
최고 점수: 이영희 92점
```

기준 점수 `cutoff`에 기본값 `60`을 두어, 필요할 때만 바꿀 수 있게 했습니다.

### 패턴 4: 새 목록 만들어 반환하기 (원본 유지)

필터링과 변환을 함수로 만들면 원본을 건드리지 않습니다.

```python
def passed_scores(scores):
    return [score for score in scores if score >= 60]

def to_grades(scores):
    grades = []
    for score in scores:
        if score >= 90:
            grades.append("A")
        elif score >= 80:
            grades.append("B")
        elif score >= 70:
            grades.append("C")
        elif score >= 60:
            grades.append("D")
        else:
            grades.append("F")
    return grades

scores = [85, 42, 92, 58, 77]
print(passed_scores(scores))
print(to_grades(scores))
print(scores)
```

실행 결과:

```text
[85, 92, 77]
['B', 'F', 'A', 'F', 'C']
[85, 42, 92, 58, 77]
```

### 패턴 5: 입력 검증 함수

올바른 입력이 들어올 때까지 다시 묻는 9장의 패턴을 함수로 만들면 여러 곳에서 재사용할 수 있습니다.

```python
def input_score(prompt):
    while True:
        score = int(input(prompt))
        if 0 <= score <= 100:
            return score
        print("0부터 100 사이의 점수를 입력하세요.")

# 사용 예 (실행하면 입력을 기다립니다)
# korean = input_score("국어 점수: ")
# english = input_score("영어 점수: ")
# print(f"평균: {(korean + english) / 2:.1f}")
```

숫자가 아닌 입력에서 발생하는 `ValueError` 처리는 11장에서 배웁니다. 지금은 범위 검증만 담당합니다.

### 패턴 6: 요금 계산 함수 (구간별 규칙)

주차 요금, 배송비처럼 구간 규칙이 있는 계산은 함수로 분리하면 규칙 변경에 강합니다.

```python
def parking_fee(minutes):
    """주차 요금을 반환한다. 30분까지 1,000원, 이후 10분마다 500원 추가."""
    if minutes <= 30:
        return 1000
    extra_blocks = (minutes - 30 + 9) // 10
    return 1000 + extra_blocks * 500

for minutes in [20, 30, 31, 60, 125]:
    print(f"{minutes}분 → {parking_fee(minutes):,}원")
```

실행 결과:

```text
20분 → 1,000원
30분 → 1,000원
31분 → 1,500원
60분 → 2,500원
125분 → 6,000원
```

`(minutes - 30 + 9) // 10`은 "10분 단위로 올림"하는 계산입니다. 31분이면 초과 1분이 한 블록으로 계산되어 500원이 붙습니다.

### 패턴 7: 문자열 처리 함수

4장의 문자열 메서드를 조합해 자주 쓰는 검사를 함수로 만듭니다.

```python
def mask_phone(phone):
    """010-1234-5678 → 010-****-5678 형태로 가린다."""
    parts = phone.split("-")
    return f"{parts[0]}-****-{parts[2]}"

def is_valid_email(email):
    return "@" in email and "." in email.split("@")[-1]

print(mask_phone("010-1234-5678"))
print(is_valid_email("student@example.com"))
print(is_valid_email("student.example.com"))
print(is_valid_email("student@example"))
```

실행 결과:

```text
010-****-5678
True
False
False
```

`is_valid_email`은 간이 검사입니다. 실제 이메일 검증은 훨씬 복잡하지만, "검사 규칙을 함수 한 곳에 모은다"는 구조는 같습니다.

## 10.13 흔한 오류 모음

### 오류 1: 정의만 하고 호출하지 않기 (오류 없이 아무 일도 안 일어남)

```python
def greet():
    print("안녕하세요!")

# greet를 호출하지 않음
print("프로그램 끝")
```

실행 결과:

```text
프로그램 끝
```

오류 메시지가 없어 더 찾기 어렵습니다. 함수가 실행되지 않는 것 같으면 호출 코드가 있는지, 호출에 괄호 `()`가 붙었는지 확인하세요. `greet`라고만 쓰면 함수 자체를 가리킬 뿐 실행되지 않습니다.

### 오류 2: `print()`한 값을 반환값으로 착각하기 (오류 없이 틀림)

```python
def average(scores):
    print(sum(scores) / len(scores))

result = average([80, 90, 100])
print(f"결과: {result}")
# print(result + 10)  # TypeError: None에 숫자를 더할 수 없음
```

실행 결과:

```text
90.0
결과: None
```

화면에 보이는 `90.0`과 변수에 담긴 `None`은 별개입니다. 계산 결과를 이어서 쓰려면 `return`이 필요합니다.

```python
def average(scores):
    return sum(scores) / len(scores)

result = average([80, 90, 100])
print(f"결과: {result}")
print(f"결과 + 10: {result + 10}")
```

실행 결과:

```text
결과: 90.0
결과 + 10: 100.0
```

### 오류 3: 호출이 정의보다 먼저 오기 (`NameError`)

```python
# 오류 예제: 실행하면 NameError 발생
# print(average([80, 90]))
#
# def average(scores):
#     return sum(scores) / len(scores)
```

파이썬은 위에서 아래로 실행합니다. 함수 정의들을 파일 위쪽에, 실행 코드를 아래쪽에 두는 `main()` 패턴을 따르면 이 오류를 피할 수 있습니다.

### 오류 4: 인자 개수·순서 실수 (`TypeError` / 오류 없이 틀림)

```python
def introduce(name, age, city):
    print(f"저는 {city}에 사는 {age}살 {name}입니다.")

introduce("김철수", 20, "서울")
# introduce("김철수", 20)            # TypeError: 인자 부족
introduce(20, "김철수", "서울")      # 오류는 없지만 의미가 뒤바뀜
introduce(name="김철수", age=20, city="서울")  # 키워드 인자로 안전하게
```

실행 결과:

```text
저는 서울에 사는 20살 김철수입니다.
저는 서울에 사는 김철수살 20입니다.
저는 서울에 사는 20살 김철수입니다.
```

개수 실수는 오류 메시지가 알려 주지만, 순서 실수는 조용히 틀린 결과를 냅니다. 매개변수가 많거나 같은 자료형이 여럿이면 키워드 인자를 쓰세요.

### 오류 5: 지역 변수를 밖에서 쓰기 (`NameError`)

```python
def calculate():
    total = 85 + 92 + 78
    return total

result = calculate()
print(result)
# print(total)  # NameError: total은 함수 안에서만 존재
```

실행 결과:

```text
255
```

함수 안에서 만든 값을 밖에서 쓰려면 `return`으로 돌려받아 변수에 담아야 합니다.

### 오류 6: 기본값에 리스트 쓰기 (오류 없이 틀림)

10.5절에서 본 함정입니다.

```python
def add_item(item, basket=[]):
    basket.append(item)
    return basket

print(add_item("사과"))
print(add_item("바나나"))
```

실행 결과:

```text
['사과']
['사과', '바나나']
```

기본값 리스트는 한 번만 만들어져 호출 사이에 공유됩니다. `basket=None`으로 두고 함수 안에서 `basket = []`로 새로 만드세요.

### 오류 7: 들여쓰기와 콜론 실수 (`SyntaxError` / `IndentationError`)

```python
# 오류 예제 1: 콜론 누락 → SyntaxError
# def greet()
#     print("안녕하세요!")

# 오류 예제 2: 본문이 들여쓰기되지 않음 → IndentationError
# def greet():
# print("안녕하세요!")
```

함수 정의도 조건문·반복문과 같은 규칙입니다. `def 이름(매개변수):` 뒤에 콜론, 본문은 들여쓰기. 본문이 한 줄도 없으면 오류이므로, 아직 내용을 정하지 않았다면 `pass`를 넣어 두세요.

```python
def not_ready_yet():
    pass

not_ready_yet()
print("오류 없이 실행됩니다.")
```

실행 결과:

```text
오류 없이 실행됩니다.
```

### 오류를 고치는 순서

1. 오류 메시지의 마지막 줄에서 오류 종류와 함수 이름을 확인합니다.
2. `NameError`면 정의가 호출보다 위에 있는지, 지역 변수를 밖에서 쓰지 않는지 봅니다.
3. `TypeError`면 인자 개수와 자료형을 확인합니다.
4. 오류 없이 결과가 이상하면 `print()`와 `return`을 혼동하지 않았는지, 인자 순서를 확인합니다.
5. 함수가 아예 실행되지 않으면 호출 코드와 괄호를 확인합니다.

## 종합 예제: 함수로 조립하는 프로그램

### 종합 예제 1. 성적 분석 프로그램 (함수 버전)

9장의 성적 분석 프로그램을 함수로 나누어 다시 만듭니다. 계산 함수와 출력 함수를 분리한 구조를 확인하세요.

```python
# 성적 분석 프로그램 (함수 버전)

def average(scores):
    """점수 목록의 평균을 반환한다."""
    return sum(scores) / len(scores)

def grade_of(score):
    """점수에 대한 학점을 반환한다."""
    if score >= 90:
        return "A"
    if score >= 80:
        return "B"
    if score >= 70:
        return "C"
    if score >= 60:
        return "D"
    return "F"

def count_passed(scores, cutoff=60):
    """기준 점수 이상인 학생 수를 반환한다."""
    count = 0
    for score in scores:
        if score >= cutoff:
            count += 1
    return count

def best_student(names, scores):
    """최고 점수 학생의 (이름, 점수)를 반환한다."""
    best_index = 0
    for i in range(len(scores)):
        if scores[i] > scores[best_index]:
            best_index = i
    return names[best_index], scores[best_index]

def print_report(names, scores):
    print("=" * 36)
    print("성적 분석 보고서")
    print("=" * 36)
    for name, score in zip(names, scores):
        print(f"{name}: {score}점 ({grade_of(score)})")
    print("-" * 36)
    avg = average(scores)
    print(f"평균: {avg:.1f}점 (학점 {grade_of(avg)})")
    print(f"합격자: {count_passed(scores)}명 / {len(scores)}명")
    name, score = best_student(names, scores)
    print(f"최고 점수: {name} {score}점")

def main():
    names = ["김철수", "이영희", "박민수", "최지우", "정민준"]
    scores = [85, 92, 78, 90, 64]
    print_report(names, scores)

main()
```

실행 결과:

```text
====================================
성적 분석 보고서
====================================
김철수: 85점 (B)
이영희: 92점 (A)
박민수: 78점 (C)
최지우: 90점 (A)
정민준: 64점 (D)
------------------------------------
평균: 81.8점 (학점 B)
합격자: 5명 / 5명
최고 점수: 이영희 92점
```

**해설**

- `average`, `grade_of`, `count_passed`, `best_student`는 계산만 하고 `print`하지 않습니다. 그래서 다른 프로그램에서도 그대로 재사용할 수 있습니다.
- `print_report`는 계산 함수들을 호출해 결과를 보여 주는 역할만 합니다.
- `main()`은 데이터 준비와 실행 시작만 담당합니다.
- 학점 기준이 바뀌면 `grade_of` 한 곳만, 합격 기준이 바뀌면 `count_passed`의 기본값만 고치면 됩니다.
- 각 함수를 따로 테스트할 수 있습니다. 예를 들어 `grade_of(90)`이 `"A"`, `grade_of(89)`가 `"B"`인지 경계값을 확인해 보세요.

### 종합 예제 2. 카페 주문 금액 계산 프로그램

메뉴, 주문, 할인, 영수증 출력을 함수로 나눈 프로그램입니다. 기본값 매개변수와 키워드 인자를 함께 사용합니다.

```python
# 카페 주문 금액 계산 프로그램

MENU = {
    "아메리카노": 4500,
    "카페라테": 5000,
    "녹차": 4000,
    "치즈케이크": 6000,
}

def order_total(order):
    """주문 딕셔너리 {메뉴: 수량}의 합계 금액을 반환한다."""
    total = 0
    for name, count in order.items():
        total += MENU[name] * count
    return total

def discounted(amount, discount_rate=0.0):
    """할인율을 적용한 금액을 반환한다."""
    return int(amount * (1 - discount_rate))

def print_receipt(order, discount_rate=0.0):
    print("=" * 34)
    print("영수증")
    print("=" * 34)
    for name, count in order.items():
        subtotal = MENU[name] * count
        print(f"{name} x{count}: {subtotal:,}원")
    total = order_total(order)
    final = discounted(total, discount_rate)
    print("-" * 34)
    print(f"합계: {total:,}원")
    if discount_rate > 0:
        print(f"할인 ({discount_rate:.0%}): -{total - final:,}원")
    print(f"결제 금액: {final:,}원")

def main():
    order = {"아메리카노": 2, "치즈케이크": 1}
    print_receipt(order)
    print()
    print_receipt(order, discount_rate=0.1)

main()
```

실행 결과:

```text
==================================
영수증
==================================
아메리카노 x2: 9,000원
치즈케이크 x1: 6,000원
----------------------------------
합계: 15,000원
결제 금액: 15,000원

==================================
영수증
==================================
아메리카노 x2: 9,000원
치즈케이크 x1: 6,000원
----------------------------------
합계: 15,000원
할인 (10%): -1,500원
결제 금액: 13,500원
```

**해설**

- `MENU`는 변하지 않는 상수성 데이터라 전역으로 두고 읽기만 합니다. 10.7절에서 말한 허용 가능한 전역 사용입니다.
- `order_total`은 계산만, `print_receipt`는 출력만 담당합니다. 할인 계산은 `discounted`로 분리되어 있어 다른 곳에서도 쓸 수 있습니다.
- `discount_rate`의 기본값은 `0.0`이라 할인 없는 호출은 인자를 생략할 수 있고, 할인 호출은 키워드 인자로 의미를 드러냅니다.
- 메뉴 가격이 바뀌면 `MENU` 딕셔너리만 고치면 됩니다. 주문에 없는 메뉴가 들어오면 `KeyError`가 발생하는데, 이 오류를 우아하게 처리하는 방법은 11장에서 배웁니다.

## 실습 문제

### 기본 실습

**문제 1.** 이름과 나이를 받아 `"저는 {나이}살 {이름}입니다."`를 출력하는 함수 `introduce(name, age)`를 정의하고, 두 번 호출하세요.

**문제 2.** 두 수를 받아 곱을 **반환**하는 함수 `multiply(a, b)`를 정의하세요. `multiply(6, 7)`의 결과를 변수에 담아 출력하고, 그 값에 2를 더한 값도 출력하세요.

**문제 3.** 섭씨 온도를 받아 화씨 온도를 반환하는 함수 `to_fahrenheit(celsius)`를 정의하세요. (화씨 = 섭씨 × 9/5 + 32) 섭씨 0도, 25도, 100도를 변환해 소수점 첫째 자리까지 출력하세요.

**문제 4.** 점수를 받아 학점을 반환하는 함수 `grade_of(score)`를 조기 반환 패턴으로 작성하세요. (90 이상 A, 80 이상 B, 70 이상 C, 60 이상 D, 그 외 F) 95, 82, 67, 45점에 대해 결과를 출력하세요.

**문제 5.** 너비와 높이를 받아 직사각형의 넓이를 반환하는 함수 `rectangle_area(width, height=1)`를 정의하세요. 높이 기본값은 1입니다. `rectangle_area(5, 3)`과 `rectangle_area(7)`을 호출해 결과를 출력하세요.

**문제 6.** 여러 개의 숫자를 가변 인자로 받아 평균을 반환하는 함수 `average_of(*numbers)`를 정의하세요. `average_of(80, 90, 100)`과 `average_of(70, 85)`의 결과를 출력하세요.

**문제 7.** 문자열을 받아 모음(a, e, i, o, u, 대소문자 모두)의 개수를 반환하는 함수 `count_vowels(text)`를 정의하세요. `"Hello Python"`에 대해 결과를 출력하세요.

### 응용 실습

**문제 8.** 점수 목록을 받아 (합계, 평균, 최고점)을 튜플로 반환하는 함수 `analyze(scores)`를 정의하세요. `[72, 88, 95, 60, 47]`을 넘겨 언패킹으로 받아 출력하세요.

**문제 9.** 상품 목록 `[("사과", 1500), ("바나나", 3000), ("포도", 8000), ("우유", 2500)]`을 가격 오름차순으로 정렬해 출력하세요. `sorted()`와 `lambda`를 사용하세요.

**문제 10.** 가격과 할인율을 받아 최종 가격을 반환하는 함수 `final_price(price, discount_rate=0.1)`를 정의하세요. 기본 할인, 30% 할인(키워드 인자 사용), 할인 없음을 각각 적용해 80,000원 상품의 가격을 출력하세요.

### 도전 실습

**문제 11.** 재귀 함수로 피보나치 수열의 n번째 값을 반환하는 `fibonacci(n)`을 작성하세요. 정의는 `fibonacci(0) = 0`, `fibonacci(1) = 1`, 그 외에는 `fibonacci(n) = fibonacci(n-1) + fibonacci(n-2)`입니다. 0번째부터 10번째까지 출력하세요. (힌트: 종료 조건이 두 개입니다.)

**문제 12.** 아래 코드에서 문제 3개를 찾고, 올바르게 고치세요.

```python
# 오류 예제: 아래 코드에서 문제 3개를 찾으세요
def average(scores):
    print(sum(scores) / len(scores))

def add_student(name, students=[]):
    students.append(name)
    return students

result = average([80, 90, 100])
print(f"평균에 5점을 더하면: {result + 5}")

print(add_student("김철수"))
print(add_student("이영희"))

total = 0
def add_score(score):
    total += score

add_score(85)
print(f"합계: {total}")
```

## 장 정리

- 함수는 코드 덩어리에 이름을 붙인 것으로, 입력(인자)을 받아 처리하고 출력(반환값)을 돌려줍니다. 재사용, 수정 지점 단일화, 가독성이 장점입니다.
- `def 이름(매개변수):`로 정의하고 `이름(인자)`로 호출합니다. 정의만으로는 실행되지 않으며, 정의가 호출보다 먼저 실행되어야 합니다.
- 매개변수는 정의 쪽의 변수 이름, 인자는 호출 쪽에서 실제로 넘기는 값입니다. 인자는 순서대로 대응합니다.
- `print()`는 사람에게 보여 주고, `return`은 프로그램이 쓸 값을 돌려줍니다. 계산 함수는 `return`, 출력 함수는 `print`가 원칙입니다. `return`이 없으면 `None`이 반환됩니다.
- `return`은 함수를 즉시 종료하므로, 조건을 검사하며 일찍 빠져나오는 조기 반환 패턴을 만들 수 있습니다. 여러 값은 튜플로 묶어 반환하고 언패킹으로 받습니다.
- 기본값 매개변수는 생략 가능한 인자를 만들며, 필수 매개변수 뒤에 둡니다. 키워드 인자는 이름으로 값을 지정해 순서 실수를 막습니다.
- 기본값에 리스트 같은 가변 값을 직접 쓰면 호출 사이에 공유됩니다. `None`을 기본값으로 두고 함수 안에서 새로 만드세요.
- `*args`는 위치 인자를 튜플로, `**kwargs`는 키워드 인자를 딕셔너리로 모읍니다. 호출 쪽의 `*`와 `**`는 반대로 펼칩니다.
- 지역 변수는 함수 안에서만 존재합니다. 전역 변수는 읽을 수 있지만, 함수 안에서 대입하면 지역 변수가 됩니다. `global`보다 인자와 반환값을 쓰는 패턴이 안전합니다.
- 리스트·딕셔너리를 넘기면 함수 안의 수정이 바깥에도 반영됩니다. 원본을 지키려면 새 값을 만들어 반환하거나 복사본을 넘기세요.
- 하나의 함수는 하나의 일만 하게 나누고, 입력·처리·출력을 분리하며, 실행 코드는 `main()`에 모아 마지막에 호출합니다.
- `lambda`는 한 줄짜리 이름 없는 함수로, `sorted(key=...)`처럼 다른 함수에 넘길 때 유용합니다.
- 재귀 함수는 자기 자신을 호출하며, 종료 조건과 작아지는 입력이 반드시 필요합니다.

## 자기 점검 체크리스트

- [ ] 함수 정의와 호출의 차이를 설명할 수 있다.
- [ ] 매개변수와 인자를 구분할 수 있다.
- [ ] `print()`와 `return`의 차이를 설명하고 올바르게 선택할 수 있다.
- [ ] 조기 반환 패턴으로 조건 판정 함수를 만들 수 있다.
- [ ] 여러 값을 튜플로 반환하고 언패킹으로 받을 수 있다.
- [ ] 기본값 매개변수와 키워드 인자를 사용할 수 있다.
- [ ] 기본값에 리스트를 쓰면 안 되는 이유를 설명할 수 있다.
- [ ] `*args`로 가변 인자를 받을 수 있다.
- [ ] 지역 변수와 전역 변수의 범위를 설명할 수 있다.
- [ ] 리스트를 함수에 넘겼을 때 수정이 바깥에 반영되는 이유를 설명할 수 있다.
- [ ] 프로그램을 작은 함수들로 나누고 `main()`으로 조립할 수 있다.
- [ ] `sorted(key=lambda ...)`로 정렬 기준을 바꿀 수 있다.
- [ ] 재귀 함수의 종료 조건이 왜 필요한지 설명할 수 있다.

## 다음 장 예고

11장에서는 **모듈과 예외 처리 입문**을 배웁니다. 지금까지 한 파일에 모아 둔 함수들을 여러 파일(모듈)로 나누어 가져다 쓰는 방법과, `import`로 표준 라이브러리의 기능을 불러오는 방법을 다룹니다. 또 숫자가 아닌 입력이나 없는 메뉴처럼 프로그램이 오류로 멈추는 상황을 `try-except`로 부드럽게 처리하는 방법을 배웁니다. 이 장의 카페 프로그램에서 예고했던 `KeyError` 처리도 그때 완성합니다.

## 실습 정답과 해설

> 학생 배포 시 이 부분은 제외하세요.

### 문제 1

```python
def introduce(name, age):
    print(f"저는 {age}살 {name}입니다.")

introduce("김철수", 20)
introduce("이영희", 22)
```

### 문제 2

```python
def multiply(a, b):
    return a * b

result = multiply(6, 7)
print(result)
print(result + 2)
```

해설: 결과는 42와 44입니다. `return`이 있어야 변수에 담아 이어서 계산할 수 있습니다.

### 문제 3

```python
def to_fahrenheit(celsius):
    return celsius * 9 / 5 + 32

for celsius in [0, 25, 100]:
    print(f"{celsius}°C = {to_fahrenheit(celsius):.1f}°F")
```

해설: 32.0°F, 77.0°F, 212.0°F가 출력됩니다.

### 문제 4

```python
def grade_of(score):
    if score >= 90:
        return "A"
    if score >= 80:
        return "B"
    if score >= 70:
        return "C"
    if score >= 60:
        return "D"
    return "F"

for score in [95, 82, 67, 45]:
    print(f"{score}점 → {grade_of(score)}학점")
```

해설: A, B, D, F 순서로 출력됩니다. `return`이 함수를 즉시 끝내므로 `elif`가 필요 없습니다.

### 문제 5

```python
def rectangle_area(width, height=1):
    return width * height

print(rectangle_area(5, 3))
print(rectangle_area(7))
```

해설: 15와 7이 출력됩니다. 두 번째 호출은 기본값 `height=1`을 사용합니다.

### 문제 6

```python
def average_of(*numbers):
    return sum(numbers) / len(numbers)

print(average_of(80, 90, 100))
print(average_of(70, 85))
```

해설: 90.0과 77.5가 출력됩니다. `numbers`는 튜플이므로 `sum()`과 `len()`을 그대로 쓸 수 있습니다.

### 문제 7

```python
def count_vowels(text):
    count = 0
    for char in text.lower():
        if char in "aeiou":
            count += 1
    return count

print(count_vowels("Hello Python"))
```

해설: `e`, `o`, `o` 세 개이므로 3이 출력됩니다. `lower()`로 소문자로 통일하면 대소문자를 한 번에 처리할 수 있습니다.

### 문제 8

```python
def analyze(scores):
    total = sum(scores)
    avg = total / len(scores)
    return total, avg, max(scores)

total, avg, best = analyze([72, 88, 95, 60, 47])
print(f"합계: {total}, 평균: {avg:.1f}, 최고점: {best}")
```

해설: 합계 362, 평균 72.4, 최고점 95가 출력됩니다.

### 문제 9

```python
products = [("사과", 1500), ("바나나", 3000), ("포도", 8000), ("우유", 2500)]
for name, price in sorted(products, key=lambda product: product[1]):
    print(f"{name}: {price:,}원")
```

해설: 사과, 우유, 바나나, 포도 순서로 출력됩니다. `lambda`가 튜플의 두 번째 원소(가격)를 정렬 기준으로 제공합니다.

### 문제 10

```python
def final_price(price, discount_rate=0.1):
    return int(price * (1 - discount_rate))

print(f"기본 할인: {final_price(80000):,}원")
print(f"30% 할인: {final_price(80000, discount_rate=0.3):,}원")
print(f"할인 없음: {final_price(80000, discount_rate=0):,}원")
```

해설: 72,000원, 56,000원, 80,000원이 출력됩니다.

### 문제 11

```python
def fibonacci(n):
    if n == 0:
        return 0
    if n == 1:
        return 1
    return fibonacci(n - 1) + fibonacci(n - 2)

for i in range(11):
    print(fibonacci(i), end=" ")
print()
```

해설: `0 1 1 2 3 5 8 13 21 34 55`가 출력됩니다. 종료 조건이 0과 1 두 개입니다. 이 방식은 같은 값을 여러 번 다시 계산하므로 `n`이 커지면 급격히 느려집니다. 큰 입력에서는 반복문으로 이전 두 값을 들고 가는 방식이 낫습니다.

### 문제 12

문제 3개는 다음과 같습니다.

1. `average`가 `print()`만 하고 `return`이 없어 `result`에 `None`이 담기고, `result + 5`에서 `TypeError`가 발생합니다.
2. `add_student`의 기본값 `students=[]`가 호출 사이에 공유되어, 두 번째 호출 결과에 첫 번째 학생이 남아 있습니다.
3. `add_score` 안에서 `total += score`를 하면 `total`이 지역 변수로 취급되어, 값을 읽기 전에 대입하려 하므로 `UnboundLocalError`가 발생합니다. 전역 `total`도 바뀌지 않습니다.

고친 코드:

```python
def average(scores):
    return sum(scores) / len(scores)

def add_student(name, students=None):
    if students is None:
        students = []
    students.append(name)
    return students

result = average([80, 90, 100])
print(f"평균에 5점을 더하면: {result + 5}")

print(add_student("김철수"))
print(add_student("이영희"))

def add_score(current_total, score):
    return current_total + score

total = 0
total = add_score(total, 85)
print(f"합계: {total}")
```

해설: 평균에 5점을 더하면 95.0, 학생 목록은 각각 `['김철수']`와 `['이영희']`, 합계는 85가 출력됩니다. 세 문제 모두 이 장의 핵심 함정(`print`와 `return` 혼동, 가변 기본값, 지역 변수 범위)입니다.
