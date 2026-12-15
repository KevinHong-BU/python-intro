# 11장. 모듈과 예외 처리 입문

> 10장에서 프로그램은 이름 붙은 부품(함수)들의 조립이 되었습니다. 하지만 부품이 한 파일에 수백 개 쌓이면 파일을 열 때마다 길을 잃습니다. 또 사용자가 숫자가 아닌 값을 입력하거나, 없는 메뉴를 고르거나, 0으로 나누는 순간 프로그램은 오류 메시지를 쏟아 내며 멈춥니다. 이 장에서는 두 가지를 배웁니다. 첫째, **모듈**로 코드를 파일 단위로 나누고, 남이 만들어 둔 표준 라이브러리를 `import`로 가져다 쓰는 방법. 둘째, **예외 처리**로 오류가 나도 프로그램이 죽지 않고 부드럽게 이어지게 만드는 방법입니다.

- **강의 시간:** 1주 4시간 (50분 수업 + 10분 휴식 × 4교시 기준)
- **기준 버전:** Python 3.10 이상
- **준비물:** Python이 설치된 컴퓨터, 코드 편집기(VS Code 권장)
- **선수 지식:** 10장. 함수 (`def`, 반환값, `main()` 패턴), 8장. 조건문, 9장. 반복문, 7장. 딕셔너리

## 학습 목표

이 장을 마치면 다음을 할 수 있습니다.

1. 모듈이 무엇인지, 코드를 파일로 나누면 무엇이 좋은지 설명할 수 있다.
2. `import`로 표준 라이브러리 모듈을 가져와 `모듈이름.기능` 형태로 사용할 수 있다.
3. `from ... import ...`와 `as` 별칭의 쓰임과 주의점을 설명할 수 있다.
4. `math`, `random`, `datetime`, `statistics` 모듈의 대표 기능을 사용할 수 있다.
5. 내 함수를 별도 파일(모듈)로 만들고 다른 파일에서 가져다 쓸 수 있다.
6. `if __name__ == "__main__":`이 왜 필요한지 설명할 수 있다.
7. 오류 메시(traceback)를 읽고 오류 종류와 발생 위치를 찾을 수 있다.
8. `try-except`로 예외를 처리해 프로그램이 멈추지 않게 만들 수 있다.
9. 여러 예외를 구분해 처리하고, `else`와 `finally`의 역할을 설명할 수 있다.
10. 입력 검증 반복과 안전한 변환 함수를 예외 처리로 구현할 수 있다.

## 4시간 강의 흐름

| 교시 | 내용 | 핵심 활동 |
|---|---|---|
| 1교시 | 11.1 모듈이란 무엇인가, 11.2 `import` 기본, 11.3 `from`·`as`·`import *` | `math`로 계산하고 `random`으로 뽑기 |
| 2교시 | 11.4 자주 쓰는 표준 모듈, 11.5 내 모듈 만들기, 11.6 패키지와 외부 모듈 맛보기 | 함수 파일을 분리해 가져다 쓰기 |
| 3교시 | 11.7 오류의 종류와 traceback 읽기, 11.8 `try-except` 기본, 11.9 여러 예외·`else`·`finally` | 죽던 프로그램을 살려 내기 |
| 4교시 | 11.10 입력 검증에 적용, 11.11 `raise` 맛보기, 11.12 실전 패턴, 11.13 흔한 오류, 종합 예제·실습 | 카페 주문 프로그램 완성 |

> **강의 운영 팁:** 이 장은 전반부(모듈)와 후반부(예외 처리)가 성격이 다릅니다. 모듈 부분은 "남의 코드를 가져다 쓰는 법"이므로 직접 타이핑하며 결과를 눈으로 확인하는 실습 위주로 진행하세요. 특히 `random`은 실행할 때마다 결과가 달라 학생들이 "제 답이 틀렸어요"라고 오해하기 쉬우니, `random.seed()`로 결과를 고정하는 법을 먼저 보여 주세요. 예외 처리 부분에서는 일부러 오류를 내는 시연이 중요합니다. 오류 메시지를 함께 읽으며 "어디서, 왜"를 찾는 습관을 들이고, `except:`로 모든 오류를 뭉개는 습관이 왜 위험한지 꼭 짚어 주세요.

---

## 11.1 모듈이란 무엇인가

### 한 파일에 다 넣으면 생기는 문제

10장 종합 예제의 카페 프로그램은 함수 여러 개와 실행 코드가 한 파일에 있었습니다. 프로그램이 커지면 이런 문제가 생깁니다.

1. **파일이 길어져** 원하는 함수를 찾기 어렵습니다.
2. 다른 프로그램에서도 쓰고 싶은 함수(예: 학점 계산)를 **복사해 가야** 합니다. 복사본이 여러 개면 수정할 때 전부 찾아 고쳐야 합니다.
3. 여러 사람이 함께 작업하면 같은 파일을 동시에 고치다 충돌합니다.

해결책은 관련 있는 함수들을 **별도 파일로 나누고**, 필요한 파일에서 가져다 쓰는 것입니다. 이렇게 함수·변수·클래스 등을 모아 둔 파이썬 파일 하나를 **모듈(module)**이라고 합니다.

### 이미 써 온 모듈

사실 여러분은 모듈을 이미 사용해 본 적이 있습니다. 3장에서 `math` 모듈을 잠깐 만났고, 10장에서는 `sorted()` 같은 내장 함수를 썼습니다. 파이썬에는 설치할 때 함께 들어오는 **표준 라이브러리(standard library)**가 있어, 수학 계산, 무작위 뽑기, 날짜 처리, 통계 등 흔한 기능을 직접 만들지 않고 가져다 쓸 수 있습니다.

| 모듈 | 용도 | 대표 기능 |
|---|---|---|
| `math` | 수학 계산 | `sqrt()`, `floor()`, `ceil()`, `pi` |
| `random` | 무작위 값 | `randint()`, `choice()`, `shuffle()`, `sample()` |
| `datetime` | 날짜와 시간 | `date.today()`, `datetime.now()` |
| `statistics` | 통계 | `mean()`, `median()` |
| `collections` | 특수 자료구조 | `Counter` (개수 세기) |
| `os`, `pathlib` | 파일·폴더 다루기 | 경로 확인 (12장에서 본격 사용) |

### 이번 장에서 만들 것

`math`로 원의 넓이를 구하고, `random`으로 주사위와 추첨을 만들고, 내 함수 파일을 모듈로 분리해 봅니다. 후반부에서는 숫자가 아닌 입력, 없는 메뉴, 0으로 나누기처럼 지금까지 프로그램을 죽이던 상황을 `try-except`로 처리합니다. 마지막 종합 예제에서는 10장 카페 프로그램에서 예고했던 `KeyError`(없는 메뉴) 처리를 완성합니다.

## 11.2 `import` 기본: 모듈 가져오기

### 기본 형태

모듈을 쓰려면 먼저 `import`로 가져옵니다. 가져온 뒤에는 `모듈이름.기능이름` 형태로 사용합니다.

```python
import math

print(math.sqrt(16))    # 제곱근
print(math.floor(3.7))  # 내림
print(math.ceil(3.2))   # 올림
print(math.pi)          # 원주율
```

실행 결과:

```text
4.0
3
4
3.141592653589793
```

구조를 뜯어보면 이렇습니다.

```text
import 모듈이름
모듈이름.기능이름(인자)
```

- `import math`는 "math 모듈을 가져와서 `math`라는 이름으로 쓸 수 있게 해 달라"는 뜻입니다.
- 점(`.`)은 "~안에 있는"이라는 뜻입니다. `math.sqrt`는 "math 모듈 안에 있는 sqrt 함수"입니다.
- `math.pi`처럼 괄호가 없는 것은 함수가 아니라 모듈 안에 저장된 **값(상수)**입니다.

### `import`를 빼먹으면

가져오지 않은 모듈을 쓰면 `NameError`가 발생합니다. 1장에서 본 "정의되지 않은 이름" 오류와 같은 종류입니다.

```python
# 오류 예제: 실행하면 NameError 발생
print(math.sqrt(16))
```

실행 결과(마지막 줄):

```text
NameError: name 'math' is not defined
```

함수와 마찬가지로, **가져오는 코드가 사용하는 코드보다 먼저** 실행되어야 합니다. 그래서 보통 파일 맨 위에 `import`를 모아 둡니다.

### 원의 넓이와 둘레

```python
import math

radius = 5
area = math.pi * radius ** 2
circumference = 2 * math.pi * radius

print(f"반지름 {radius}인 원")
print(f"넓이: {area:.2f}")
print(f"둘레: {circumference:.2f}")
```

실행 결과:

```text
반지름 5인 원
넓이: 78.54
둘레: 31.42
```

`3.14`라고 직접 적는 대신 `math.pi`를 쓰면 정확하고, 읽는 사람도 "원주율"임을 바로 압니다.

### 여러 모듈 가져오기

모듈마다 한 줄씩 가져오는 것이 읽기 좋습니다.

```python
import math
import random

random.seed(42)  # 결과를 고정 (학습·검증용)
print(math.sqrt(2))
print(random.randint(1, 6))  # 1~6 사이 정수 하나 (주사위)
```

실행 결과:

```text
1.4142135623730951
6
```

`random.seed(42)`는 무작위 숫자의 출발점을 고정합니다. 같은 씨앗(seed)을 주면 실행할 때마다 같은 순서로 숫자가 나옵니다. 수업에서 결과를 맞춰 보거나, 버그를 재현할 때 유용합니다. 실제 추첨·게임에서는 보통 `seed()`를 호출하지 않습니다.

### 모듈 안을 들여다보기: `dir()`과 `help()`

모듈에 어떤 기능이 있는지 궁금하면 `dir()`로 목록을 볼 수 있습니다.

```python
import math

names = [name for name in dir(math) if not name.startswith("_")]
print("sqrt" in names, "pi" in names)
```

실행 결과:

```text
True True
```

`help(math.sqrt)`처럼 쓰면 사용법 설명이 출력됩니다. 길어서 이 자료에는 싣지 않지만, 직접 실행해 보세요. 모르는 기능을 만났을 때 가장 빠른 확인 방법입니다.

## 11.3 `from`·`as`·`import *`: 가져오는 다른 방법

### `from ... import ...`: 기능만 골라 가져오기

모듈 전체가 아니라 특정 기능만 가져오면, 점 없이 이름만으로 쓸 수 있습니다.

```python
from math import sqrt, pi

print(sqrt(25))
print(pi)
```

실행 결과:

```text
5.0
3.141592653589793
```

짧아지지만 단점도 있습니다. 코드를 읽는 사람이 `sqrt`가 어디서 온 함수인지 알기 어렵고, 내가 만든 함수 이름과 겹칠 수 있습니다.

```python
from math import sqrt

def sqrt(x):  # 내 함수가 가져온 sqrt를 덮어씀
    return x * x

print(sqrt(9))  # 제곱근 3.0이 아니라 81
```

실행 결과:

```text
81
```

오류 없이 조용히 다른 결과가 나오는, 찾기 어려운 버그입니다. 그래서 이 자료에서는 기본적으로 `import math`처럼 모듈 이름을 붙여 쓰는 방식을 권장합니다. `from` 방식은 `datetime`의 `date`처럼 이름이 길고 자주 쓰는 경우에 골라 쓰세요.

### `as`: 별칭 붙이기

이름이 긴 모듈은 `as`로 짧은 별칭을 붙일 수 있습니다.

```python
import random as rd

rd.seed(42)
print(rd.randint(1, 6))
print(rd.choice(["가위", "바위", "보"]))
```

실행 결과:

```text
6
가위
```

별칭은 널리 통용되는 관례가 있을 때만 쓰는 것이 좋습니다. 아무렇게나 줄이면 읽는 사람이 헷갈립니다. (예: 데이터 분석의 `import numpy as np`는 모두가 아는 관례입니다.)

### `import *`: 쓰지 마세요

```python
# 나쁜 예: 모듈 안의 모든 이름을 한꺼번에 가져옴
from math import *

print(sqrt(16))
print(floor(3.7))
```

실행 결과:

```text
4.0
3
```

동작은 하지만, 어떤 이름이 어디서 왔는지 알 수 없고 내 변수·함수와 충돌할 위험이 큽니다. 실무 코드에서는 거의 쓰지 않습니다. 이 장의 실습에서도 사용하지 마세요.

### 세 가지 방법 정리

| 방법 | 사용 형태 | 특징 |
|---|---|---|
| `import math` | `math.sqrt(16)` | 출처가 분명함. **기본 권장** |
| `from math import sqrt` | `sqrt(16)` | 짧지만 출처가 흐려지고 이름 충돌 가능 |
| `import random as rd` | `rd.randint(1, 6)` | 긴 이름 축약. 관례가 있을 때만 |
| `from math import *` | `sqrt(16)` | 모든 이름 유입. **사용 금지** |

## 11.4 자주 쓰는 표준 모듈

### `math`: 수학 계산

3장에서 맛본 `math`를 조금 더 넓혀 봅니다.

```python
import math

print(math.gcd(24, 36))       # 최대공약수
print(math.factorial(5))      # 5! = 120
print(math.hypot(3, 4))       # 빗변 길이 (3-4-5 삼각형)
print(math.isqrt(17))         # 정수 제곱근 (버림)
print(math.log(100, 10))      # 로그: 10을 몇 번 곱하면 100?
print(math.degrees(math.pi))  # 라디안 → 도
```

실행 결과:

```text
12
120
5.0
4
2.0
180.0
```

자주 쓰는 기능을 정리하면 이렇습니다.

| 기능 | 의미 | 예 |
|---|---|---|
| `math.sqrt(x)` | 제곱근 | `math.sqrt(16)` → `4.0` |
| `math.floor(x)` / `math.ceil(x)` | 내림 / 올림 | `math.floor(3.7)` → `3` |
| `math.pi` / `math.e` | 원주율 / 자연상수 | `3.14159...` |
| `math.gcd(a, b)` | 최대공약수 | `math.gcd(24, 36)` → `12` |
| `math.factorial(n)` | 팩토리얼 | `math.factorial(5)` → `120` |
| `math.isclose(a, b)` | 두 실수가 거의 같은지 | 부동소수점 비교용 |

마지막 `math.isclose()`는 2장에서 본 부동소수점 오차 문제를 해결합니다.

```python
import math

print(0.1 + 0.2 == 0.3)
print(math.isclose(0.1 + 0.2, 0.3))
```

실행 결과:

```text
False
True
```

### `random`: 무작위 뽑기

게임, 추첨, 표본 추출에 쓰는 모듈입니다. 아래 예제는 결과를 맞추기 위해 `seed()`를 고정했습니다.

```python
import random

random.seed(42)
dice = [random.randint(1, 6) for _ in range(5)]
print(dice)

random.seed(7)
students = ["김철수", "이영희", "박민수", "최지우"]
print(random.choice(students))  # 하나만 뽑기
```

실행 결과:

```text
[6, 1, 1, 6, 3]
박민수
```

| 기능 | 의미 |
|---|---|
| `random.randint(a, b)` | a 이상 b 이하 정수 하나 (양쪽 끝 포함) |
| `random.choice(목록)` | 목록에서 하나 뽑기 |
| `random.sample(목록, k)` | 중복 없이 k개 뽑기 |
| `random.shuffle(목록)` | 목록 순서를 제자리에서 섞기 |
| `random.random()` | 0.0 이상 1.0 미만 실수 |
| `random.uniform(a, b)` | a 이상 b 이하 실수 |

로또 번호 뽑기는 `sample()`이 딱 맞습니다.

```python
import random

random.seed(2026)
numbers = sorted(random.sample(range(1, 46), 6))
print(numbers)
```

실행 결과:

```text
[7, 8, 15, 21, 33, 43]
```

`shuffle()`은 원본 목록 자체를 바꿉니다. 6장에서 배운 리스트 수정과 같은 주의가 필요합니다.

```python
import random

random.seed(1)
cards = [1, 2, 3, 4, 5]
random.shuffle(cards)
print(cards)
```

실행 결과:

```text
[3, 4, 5, 1, 2]
```

### `datetime`: 날짜와 시간

날짜 계산을 직접 하면 윤년·월말 처리에서 실수하기 쉽습니다. `datetime` 모듈이 그 일을 대신합니다.

```python
from datetime import date, timedelta

today = date(2026, 12, 15)       # 특정 날짜 만들기
print(today)
print(today.year, today.month, today.day)
print(today.weekday())           # 월요일=0 ... 일요일=6

deadline = today + timedelta(days=7)   # 7일 뒤
print(deadline)
print((date(2026, 12, 25) - today).days)  # 크리스마스까지 며칠?
```

실행 결과:

```text
2026-12-15
2026 12 15
1
2026-12-22
10
```

오늘 날짜는 `date.today()`로 얻습니다. 실행하는 날에 따라 결과가 달라지므로, 이 자료에서는 고정된 날짜로 예제를 만들었습니다.

```python
from datetime import date

today = date.today()
weekday_names = ["월", "화", "수", "목", "금", "토", "일"]
print(f"오늘은 {today} ({weekday_names[today.weekday()]}요일)")
```

날짜를 원하는 모양의 문자열로 바꾸려면 `strftime()`을 씁니다.

```python
from datetime import date

d = date(2026, 12, 15)
print(d.strftime("%Y년 %m월 %d일"))
```

실행 결과:

```text
2026년 12월 15일
```

### `statistics`: 통계

평균·중간값처럼 직접 짜면 틀리기 쉬운 계산을 제공합니다.

```python
import statistics

scores = [85, 92, 78, 90]
print(statistics.mean(scores))    # 평균
print(statistics.median(scores))  # 중간값
print(statistics.pstdev(scores))  # 표준편차 (모집단)
```

실행 결과:

```text
86.25
87.5
5.402545696243577
```

평균은 `sum(scores) / len(scores)`와 같지만, 빈 목록을 넘기면 뒤에서 배울 예외가 발생한다는 점까지 포함해 동작이 정해져 있습니다.

### `collections.Counter`: 개수 세기

7장에서 딕셔너리로 단어 개수를 세는 패턴을 봤습니다. `Counter`는 그 일을 한 줄로 합니다.

```python
from collections import Counter

votes = ["사과", "바나나", "사과", "포도", "사과", "바나나"]
counter = Counter(votes)
print(counter)
print(counter["사과"])
print(counter.most_common(2))  # 가장 많은 2개
```

실행 결과:

```text
Counter({'사과': 3, '바나나': 2, '포도': 1})
3
[('사과', 3), ('바나나', 2)]
```

없는 키를 조회해도 `KeyError`가 나지 않고 `0`이 나오는 점이 일반 딕셔너리와 다릅니다.

```python
from collections import Counter

counter = Counter("banana")
print(counter)
print(counter["z"])
```

실행 결과:

```text
Counter({'a': 3, 'n': 2, 'b': 1})
0
```

## 11.5 내 모듈 만들기: 파일 나누기

### 함수 파일과 실행 파일 분리하기

표준 라이브러리만 모듈이 아닙니다. 내가 만든 `.py` 파일도 모듈이 됩니다. 같은 폴더에 두 파일을 만듭니다.

파일 1: `mymath.py` (함수만 모아 둔 모듈)

```python
# 파일: mymath.py
"""수학 도우미 함수 모음."""

def average(numbers):
    """숫자 목록의 평균을 반환한다."""
    return sum(numbers) / len(numbers)

def grade_of(score):
    """점수를 학점 문자로 변환한다."""
    if score >= 90:
        return "A"
    if score >= 80:
        return "B"
    if score >= 70:
        return "C"
    if score >= 60:
        return "D"
    return "F"
```

파일 2: `main.py` (가져다 쓰는 실행 파일)

```python
# 파일: main.py
import mymath

scores = [85, 92, 78]
print(f"평균: {mymath.average(scores):.1f}")
print(f"학점: {mymath.grade_of(85)}")
```

`main.py`를 실행한 결과:

```text
평균: 85.0
학점: B
```

핵심은 세 가지입니다.

1. 모듈 이름은 **파일 이름에서 `.py`를 뺀 것**입니다. `mymath.py` → `import mymath`.
2. 두 파일이 **같은 폴더**에 있어야 합니다. (정확히는 파이썬이 찾는 경로 안에 있어야 합니다.)
3. 가져온 뒤에는 표준 모듈과 똑같이 `mymath.average(...)` 형태로 씁니다.

`from` 방식도 그대로 됩니다.

```python
# 파일: main2.py
from mymath import average, grade_of

print(average([80, 90, 100]))
print(grade_of(95))
```

실행 결과:

```text
90.0
A
```

### 모듈을 가져오면 파일 전체가 한 번 실행된다

`import`는 모듈 파일의 코드를 **위에서 아래로 한 번 실행**합니다. 함수 정의는 등록만 되고 끝나지만, `print()` 같은 실행 코드가 있으면 가져오는 순간 실행됩니다.

```python
# 파일: greet.py
print("greet 모듈을 가져왔습니다.")

def hello(name):
    return f"안녕하세요, {name}님!"
```

```python
# 파일: main3.py
import greet

print(greet.hello("김철수"))
```

실행 결과:

```text
greet 모듈을 가져왔습니다.
안녕하세요, 김철수님!
```

같은 모듈을 여러 번 `import`해도 파일은 처음 한 번만 실행됩니다. 파이썬이 가져온 모듈을 기억해 두기 때문입니다.

### `if __name__ == "__main__":`의 의미

그래서 모듈 파일에 테스트 코드를 넣고 싶을 때는 이렇게 감쌉니다.

```python
# 파일: mymath.py (아래쪽에 추가)
if __name__ == "__main__":
    # 이 파일을 직접 실행할 때만 도는 테스트 코드
    print(average([80, 90, 100]))
    print(grade_of(95))
```

동작 원리는 이렇습니다.

- 파일을 **직접 실행**하면 그 파일의 `__name__` 값은 `"__main__"`이 됩니다. → 테스트 코드 실행.
- 다른 파일에서 **`import`**하면 `__name__`은 모듈 이름(`"mymath"`)이 됩니다. → 테스트 코드 건너뜀.

10장에서 배운 `main()` 패턴과 합치면 프로그램 파일의 표준 모양이 됩니다.

```python
# 파일: program.py
def main():
    print("프로그램 실행")

if __name__ == "__main__":
    main()
```

이렇게 두면, 다른 파일에서 이 파일을 가져와 함수만 재사용할 때 실행 코드가 멋대로 돌지 않습니다.

### 모듈로 나눌 때의 기준

- **주제별로** 나눕니다. 예: `grades.py`(성적 계산), `menu.py`(메뉴 데이터), `main.py`(실행).
- 모듈 파일에는 주로 **함수와 상수**를 두고, 입력·출력 같은 실행 흐름은 `main.py`에 둡니다.
- 파일 이름은 소문자와 밑줄로 짓습니다. 예: `score_utils.py`. 한글 파일 이름이나 공백이 든 이름은 `import`가 어렵습니다.
- 표준 모듈과 **같은 이름**으로 파일을 만들지 마세요. `random.py`를 만들면 내 파일이 표준 `random`을 가려 버립니다. (흔한 오류에서 다시 다룹니다.)

## 11.6 패키지와 외부 모듈 맛보기

### 패키지: 모듈을 담은 폴더

모듈이 많아지면 폴더로 묶습니다. `__init__.py` 파일이 들어 있는 폴더를 **패키지(package)**라고 하며, 점으로 경로를 이어 가져옵니다.

```text
myproject/
├── main.py
└── school/
    ├── __init__.py
    ├── grades.py
    └── students.py
```

```python
# 파일: main.py (개념 예제)
from school.grades import average
```

지금 단계에서는 "폴더로도 묶을 수 있다" 정도만 알면 됩니다. 직접 만드는 실습은 하지 않습니다.

### 외부 모듈과 `pip` (맛보기)

표준 라이브러리에 없는 기능은 다른 사람이 만든 **외부 패키지**를 설치해 쓸 수 있습니다. 설치 도구가 `pip`입니다.

```text
pip install 패키지이름
```

설치가 끝나면 표준 모듈과 똑같이 `import`해서 씁니다. 다만 이 수업에서는 외부 패키지 없이 표준 라이브러리만으로 진행합니다. 설치가 안 되는 환경에서도 실습이 가능해야 하기 때문입니다. 나중에 데이터 분석(`pandas`), 웹 요청(`requests`) 등을 배울 때 다시 만납니다.

### 어떤 모듈이 있는지 찾는 법

1. 먼저 표준 라이브러리 문서에서 찾습니다. "파이썬 표준 라이브러리"로 검색하면 모듈 목록이 나옵니다.
2. 모듈을 가져온 뒤 `dir(모듈)`로 기능 목록을, `help(모듈.기능)`으로 사용법을 확인합니다.
3. 기능을 직접 만들기 전에 "이미 있는가?"를 먼저 묻는 습관이 중요합니다. 날짜·통계·무작위처럼 틀리기 쉬운 일은 검증된 모듈이 안전합니다.

---

## 11.7 오류의 종류와 traceback 읽기

후반부는 예외 처리입니다. 먼저 오류가 무엇인지 정확히 구분합시다.

### 문법 오류와 예외

오류는 크게 두 종류입니다.

| 종류 | 언제 | 예 |
|---|---|---|
| 문법 오류 (`SyntaxError`) | 실행 **전에** 코드 모양이 틀림 | 콜론 누락, 괄호 짝 안 맞음 |
| 예외 (exception) | 실행 **중에** 문제가 발생 | 0으로 나누기, 없는 키 조회, 숫자 변환 실패 |

문법 오류는 프로그램이 시작조차 못 합니다. 반면 예외는 실행 도중 발생하며, 처리하지 않으면 그 자리에서 프로그램이 멈춥니다. 이 장에서 다루는 것은 **예외**입니다.

```python
# 오류 예제: 실행하면 ZeroDivisionError 발생
print("계산 시작")
print(10 / 0)
print("계산 끝")  # 실행되지 않음
```

실행 결과:

```text
계산 시작
Traceback (most recent call last):
  File "example.py", line 3, in <module>
    print(10 / 0)
ZeroDivisionError: division by zero
```

### traceback 읽는 법

오류가 나면 파이썬은 **traceback**(추적 기록)을 출력합니다. 읽는 순서는 **아래에서 위로**입니다.

1. **맨 아래 줄**: 오류 종류와 설명. `ZeroDivisionError: division by zero` → 0으로 나눴다.
2. **그 위 줄들**: 오류가 발생한 파일과 줄 번호, 해당 코드. `line 3`의 `print(10 / 0)`.
3. 함수 안에서 오류가 났다면, 호출 경로가 여러 단계로 쌓여 표시됩니다. 가장 아래쪽이 실제 발생 지점입니다.

1장에서 "오류 메시지 읽기"를 배웠던 것을 기억하세요. 이제는 읽는 데서 그치지 않고, 오류가 나도 프로그램이 이어지게 만들 차례입니다.

### 자주 만나는 예외들

지금까지 각 장에서 만난 예외를 한곳에 모았습니다.

| 예외 | 의미 | 대표 상황 |
|---|---|---|
| `ValueError` | 값의 모양이 부적절 | `int("스무살")` |
| `TypeError` | 자료형이 맞지 않음 | `"3" + 4`, 인자 개수 실수 |
| `ZeroDivisionError` | 0으로 나눔 | `10 / 0`, 빈 목록 평균 |
| `IndexError` | 인덱스 범위 초과 | `[1, 2, 3][5]` |
| `KeyError` | 없는 키 조회 | `menu["짜장면"]` |
| `NameError` | 정의되지 않은 이름 | `import` 없이 모듈 사용 |
| `ModuleNotFoundError` | 없는 모듈 가져오기 | `import maths` (오타) |
| `FileNotFoundError` | 없는 파일 열기 | 12장에서 본격 등장 |

각 예외를 직접 확인해 봅시다. 아래 코드는 일부러 오류를 내는 예제이므로, 한 줄씩 따로 실행해 보세요.

```python
# 오류 예제 모음: 한 줄씩 따로 실행하세요
# int("스무살")        → ValueError
# "3" + 4              → TypeError
# [1, 2, 3][5]         → IndexError
# {"사과": 1500}["배"] → KeyError
```

### 예외는 "예상 가능한 실패"를 위한 장치

사용자가 숫자가 아닌 값을 입력하는 것, 없는 메뉴를 고르는 것은 프로그램 잘못이 아니라 **일어날 수 있는 일**입니다. 이런 상황을 미리 예상하고 대비하는 것이 예외 처리입니다. 반대로 코드 자체의 버그(오타, 잘못된 계산식)는 예외 처리로 감출 것이 아니라 고쳐야 합니다. 이 구분이 후반부 전체를 관통합니다.

## 11.8 `try-except` 기본

### 기본 형태

오류가 날 수 있는 코드를 `try` 블록에 넣고, 오류가 났을 때 할 일을 `except` 블록에 적습니다.

```python
try:
    age = int(input("나이를 입력하세요: "))
    print(f"내년이면 {age + 1}살입니다.")
except ValueError:
    print("숫자로 입력해 주세요.")
```

실행 예 1 (정상 입력):

```text
나이를 입력하세요: 20
내년이면 21살입니다.
```

실행 예 2 (문자 입력):

```text
나이를 입력하세요: 스무살
숫자로 입력해 주세요.
```

동작 순서는 이렇습니다.

1. `try` 블록을 위에서부터 실행합니다.
2. 오류 없이 끝나면 `except` 블록은 건너뜁니다.
3. 실행 중 예외가 발생하면, 그 즉시 `try` 블록의 남은 줄을 건너뛰고 맞는 `except` 블록으로 이동합니다.
4. `except` 블록이 끝나면 프로그램은 그 아래 줄부터 정상적으로 이어집니다.

3번이 중요합니다. `try` 블록 중간에서 오류가 나면 그 아래 줄은 실행되지 않습니다.

```python
try:
    number = int("열")
    print("변환 성공")   # 실행되지 않음
except ValueError:
    print("변환 실패")

print("프로그램 계속 실행")
```

실행 결과:

```text
변환 실패
프로그램 계속 실행
```

### 0으로 나누기 처리

```python
def safe_divide(a, b):
    try:
        return a / b
    except ZeroDivisionError:
        return None

print(safe_divide(10, 2))
print(safe_divide(10, 0))
```

실행 결과:

```text
5.0
None
```

`except` 블록 안에서도 `return`을 쓸 수 있습니다. 실패를 `None`으로 알리는 것은 10장에서 본 패턴입니다.

### 없는 메뉴 처리: `KeyError`

10장 카페 프로그램에서 예고했던 문제입니다. 없는 메뉴를 조회하면 `KeyError`가 발생합니다.

```python
menu = {"아메리카노": 4000, "카페라떼": 4500, "녹차": 3500}

order = "짜장면"
try:
    price = menu[order]
    print(f"{order}: {price:,}원")
except KeyError:
    print(f"'{order}'은(는) 메뉴에 없습니다.")
```

실행 결과:

```text
'짜장면'은(는) 메뉴에 없습니다.
```

참고로 이 경우는 7장에서 배운 `get()`으로도 처리할 수 있습니다. 어느 쪽이 나은지는 뒤의 실전 패턴에서 비교합니다.

### `try` 블록은 짧게

`try` 블록에 코드를 많이 넣으면, 어느 줄에서 오류가 났는지 알기 어렵고 엉뚱한 오류까지 잡아 버립니다.

```python
# 나쁜 예: 무엇이 실패했는지 알 수 없음
try:
    text = input("숫자 입력: ")
    number = int(text)
    result = 100 / number
    print(result)
except ValueError:
    print("오류 발생")
```

위 코드에서 `0`을 입력하면 `ZeroDivisionError`가 나는데, `except ValueError`는 이를 잡지 못해 프로그램이 죽습니다. 반대로 모든 예외를 잡는 `except:`로 바꾸면, 변환 실패인지 0으로 나누기인지 구분할 수 없습니다.

원칙은 두 가지입니다.

1. `try` 블록에는 **실패할 수 있는 줄만** 넣습니다.
2. `except`에는 **예상한 예외 종류를 명시**합니다.

```python
# 좋은 예
text = input("숫자 입력: ")
try:
    number = int(text)
except ValueError:
    print("숫자가 아닙니다.")
else:
    print(f"입력한 숫자는 {number}입니다.")
```

`else` 블록은 다음 절에서 설명합니다.

## 11.9 여러 예외, `else`, `finally`

### 여러 예외를 따로 처리하기

`except`를 여러 개 두면 예외 종류별로 다르게 대응할 수 있습니다.

```python
def divide_text(a_text, b_text):
    try:
        a = int(a_text)
        b = int(b_text)
        return a / b
    except ValueError:
        return "숫자로 입력해 주세요."
    except ZeroDivisionError:
        return "0으로 나눌 수 없습니다."

print(divide_text("10", "2"))
print(divide_text("열", "2"))
print(divide_text("10", "0"))
```

실행 결과:

```text
5.0
숫자로 입력해 주세요.
0으로 나눌 수 없습니다.
```

여러 예외를 같은 방식으로 처리하려면 괄호로 묶습니다.

```python
values = ["10", "0", "열"]
for text in values:
    try:
        print(100 / int(text))
    except (ValueError, ZeroDivisionError):
        print(f"'{text}'은(는) 나눗셈에 쓸 수 없습니다.")
```

실행 결과:

```text
10.0
'0'은(는) 나눗셈에 쓸 수 없습니다.
'열'은(는) 나눗셈에 쓸 수 없습니다.
```

### 오류 내용 확인하기: `except ... as e`

예외 객체를 변수에 담으면 파이썬이 알려 주는 상세 메시지를 볼 수 있습니다.

```python
try:
    number = int("스무살")
except ValueError as e:
    print(f"변환 실패: {e}")
```

실행 결과:

```text
변환 실패: invalid literal for int() with base 10: '스무살'
```

사용자에게는 친절한 안내를, 개발 중에는 `e`의 내용을 확인하는 식으로 나눠 쓰면 좋습니다. 영어 메시지를 그대로 사용자에게 보여 주는 것은 피하세요.

### `else`: 오류가 없을 때만 실행

`try-except-else`에서 `else` 블록은 `try`가 오류 없이 끝났을 때만 실행됩니다.

```python
def parse_score(text):
    try:
        score = int(text)
    except ValueError:
        print("숫자가 아닙니다.")
        return None
    else:
        print("변환 성공")
        return score

print(parse_score("85"))
print(parse_score("팔십오"))
```

실행 결과:

```text
변환 성공
85
숫자가 아닙니다.
None
```

`else`를 쓰면 "실패할 수 있는 줄"과 "성공했을 때 할 일"이 분리되어, 성공 처리 코드에서 난 오류를 변환 실패로 오인하지 않습니다.

### `finally`: 항상 실행되는 마무리

`finally` 블록은 오류 발생 여부와 관계없이 **항상** 실행됩니다.

```python
try:
    print(10 / 0)
except ZeroDivisionError:
    print("0으로 나눌 수 없습니다.")
finally:
    print("계산을 마칩니다.")
```

실행 결과:

```text
0으로 나눌 수 없습니다.
계산을 마칩니다.
```

`return`으로 함수를 빠져나가는 경우에도 `finally`는 실행됩니다.

```python
def test():
    try:
        return "결과 반환"
    finally:
        print("finally 실행")

print(test())
```

실행 결과:

```text
finally 실행
결과 반환
```

파일 닫기처럼 "무슨 일이 있어도 해야 하는 마무리"에 씁니다. 12장에서 파일 입출력을 배울 때 `with` 문이 이 일을 더 깔끔하게 대신해 줍니다.

### 전체 구조 정리

```text
try:
    실패할 수 있는 코드
except 예외종류:
    그 예외가 났을 때 할 일
else:
    오류 없이 끝났을 때 할 일 (선택)
finally:
    항상 할 마무리 (선택)
```

`else`와 `finally`는 필요할 때만 붙입니다. 대부분의 코드는 `try-except`만으로 충분합니다.

## 11.10 입력 검증에 적용하기

### 올바른 입력을 받을 때까지 반복하기

9장에서 조건 검사로 입력 검증을 했습니다. 예외 처리를 합치면 "숫자가 아닌 입력"까지 막을 수 있습니다.

```python
while True:
    text = input("점수를 입력하세요 (0~100): ")
    try:
        score = int(text)
    except ValueError:
        print("숫자로 입력해 주세요.")
        continue
    if 0 <= score <= 100:
        break
    print("0부터 100 사이로 입력해 주세요.")

print(f"입력한 점수: {score}점")
```

실행 예:

```text
점수를 입력하세요 (0~100): 팔십
숫자로 입력해 주세요.
점수를 입력하세요 (0~100): 150
0부터 100 사이로 입력해 주세요.
점수를 입력하세요 (0~100): 85
입력한 점수: 85점
```

역할 분담이 핵심입니다. **모양이 틀린 입력**(숫자가 아님)은 예외로, **범위가 틀린 입력**(150점)은 조건문으로 검사합니다.

### 안전한 변환 함수 만들기

이 패턴을 함수로 만들면 프로그램 곳곳에서 재사용할 수 있습니다. 10장에서 배운 함수 설계와 결합되는 지점입니다.

```python
def to_int(text, default=None):
    """문자열을 정수로 바꾸고, 실패하면 default를 반환한다."""
    try:
        return int(text)
    except (ValueError, TypeError):
        return default

print(to_int("42"))
print(to_int("사십이"))
print(to_int("사십이", 0))
print(to_int(None, -1))
```

실행 결과:

```text
42
None
0
-1
```

`TypeError`까지 함께 잡은 이유는 `int(None)`처럼 문자열이 아닌 값이 들어올 수도 있기 때문입니다.

### 목록 전체를 안전하게 변환하기

사용자가 쉼표로 구분해 입력한 점수 목록에서, 잘못된 항목만 골라내는 예제입니다.

```python
text = "85, 92, 결석, 78, 만점"
scores = []
for part in text.split(","):
    part = part.strip()
    try:
        scores.append(int(part))
    except ValueError:
        print(f"'{part}'은(는) 숫자가 아니어서 제외합니다.")

print(scores)
print(f"평균: {sum(scores) / len(scores):.1f}")
```

실행 결과:

```text
'결석'은(는) 숫자가 아니어서 제외합니다.
'만점'은(는) 숫자가 아니어서 제외합니다.
[85, 92, 78]
평균: 85.0
```

단, 모든 항목이 잘못되어 `scores`가 비면 평균 계산에서 `ZeroDivisionError`가 납니다. 빈 목록 검사를 앞에 두는 습관이 필요합니다.

```python
scores = []
if scores:
    print(f"평균: {sum(scores) / len(scores):.1f}")
else:
    print("계산할 점수가 없습니다.")
```

실행 결과:

```text
계산할 점수가 없습니다.
```

예외 처리와 조건 검사는 경쟁 관계가 아닙니다. **예상할 수 있는 상황은 조건으로 먼저 막고, 그래도 일어나는 실패는 예외로 받는 것**이 기본 자세입니다.

## 11.11 `raise` 맛보기: 예외를 직접 일으키기

### 잘못된 인자를 함수 입구에서 막기

지금까지는 남이 일으킨 예외를 받기만 했습니다. `raise`를 쓰면 내 함수에서도 예외를 일으킬 수 있습니다. 인자가 규칙을 어겼을 때 조용히 틀린 결과를 내는 대신, 분명히 알려 주는 용도입니다.

```python
def set_age(age):
    if age < 0:
        raise ValueError("나이는 음수가 될 수 없습니다.")
    return age

print(set_age(20))
try:
    print(set_age(-5))
except ValueError as e:
    print(f"오류: {e}")
```

실행 결과:

```text
20
오류: 나이는 음수가 될 수 없습니다.
```

`raise ValueError("메시지")` 형태입니다. 받는 쪽에서는 지금까지처럼 `except ValueError`로 처리합니다.

### 언제 `raise`하고, 언제 `None`을 반환할까

| 상황 | 권장 |
|---|---|
| 호출하는 쪽의 명백한 실수 (음수 나이, 빈 목록 평균) | `raise`로 분명히 알리기 |
| 사용자 입력처럼 실패가 일상적인 경우 | `None` 반환 또는 안내 후 재입력 |
| 아직 정하지 못한 경우 | 일단 `raise` (조용한 실패보다 시끄러운 실패가 낫다) |

이 장에서는 맛보기까지만 다룹니다. 나만의 예외 종류를 만드는 것은 13장 클래스 이후의 이야기입니다.

## 11.12 실전 패턴

### 패턴 1: 숫자 입력받기 (변환 + 범위 검사)

```python
def input_score():
    while True:
        text = input("점수 입력 (0~100): ")
        try:
            score = int(text)
        except ValueError:
            print("숫자로 입력해 주세요.")
            continue
        if 0 <= score <= 100:
            return score
        print("범위를 벗어났습니다.")
```

### 패턴 2: 안전한 평균 (빈 목록 대비)

```python
def safe_average(numbers):
    if not numbers:
        return None
    return sum(numbers) / len(numbers)

print(safe_average([80, 90, 100]))
print(safe_average([]))
```

실행 결과:

```text
90.0
None
```

조건 검사로 막을 수 있는 실패는 예외보다 조건이 읽기 쉽습니다.

### 패턴 3: 딕셔너리 조회, `get()`과 `try` 중 고르기

```python
menu = {"아메리카노": 4000, "카페라떼": 4500}

# 방법 A: get()으로 기본값 지정
print(menu.get("녹차", 0))

# 방법 B: try-except로 안내 메시지 출력
try:
    print(menu["녹차"])
except KeyError:
    print("메뉴에 없습니다.")
```

실행 결과:

```text
0
메뉴에 없습니다.
```

기본값으로 충분하면 `get()`, 사용자에게 알려야 하면 `try-except`가 어울립니다.

### 패턴 4: 추첨과 섞기 (`random`)

```python
import random

random.seed(3)
students = ["김철수", "이영희", "박민수", "최지우", "정다은"]
presenters = random.sample(students, 2)
print(f"발표자: {presenters}")

order = students.copy()
random.shuffle(order)
print(f"발표 순서: {order}")
```

실행 결과:

```text
발표자: ['이영희', '정다은']
발표 순서: ['이영희', '김철수', '정다은', '최지우', '박민수']
```

원본 순서를 지키려면 `copy()`한 뒤 섞습니다. 6장에서 배운 복사 패턴의 응용입니다.

### 패턴 5: 날짜 차이와 마감일 (`datetime`)

```python
from datetime import date, timedelta

start = date(2026, 12, 15)
due = start + timedelta(weeks=2)
print(f"시작일: {start}")
print(f"마감일: {due}")
print(f"남은 기간: {(due - start).days}일")
```

실행 결과:

```text
시작일: 2026-12-15
마감일: 2026-12-29
남은 기간: 14일
```

### 패턴 6: 개수 세기와 순위 (`Counter`)

```python
from collections import Counter

words = "파이썬 파이썬 자바 파이썬 자바 씨".split()
counter = Counter(words)
for word, count in counter.most_common():
    print(f"{word}: {count}회")
```

실행 결과:

```text
파이썬: 3회
자바: 2회
씨: 1회
```

### 패턴 7: 모듈로 나눈 프로그램 구조

```text
cafe/
├── main.py      # 실행 흐름: 입력, 출력, 예외 처리
├── menu.py      # 메뉴 데이터와 가격 조회 함수
└── calc.py      # 할인, 배송비 등 계산 함수
```

```python
# 파일: menu.py
MENU = {"아메리카노": 4000, "카페라떼": 4500, "녹차": 3500}

def price_of(name):
    """메뉴 가격을 반환하고, 없으면 None을 반환한다."""
    return MENU.get(name)
```

```python
# 파일: main.py
import menu

name = "녹차"
price = menu.price_of(name)
if price is None:
    print(f"'{name}'은(는) 메뉴에 없습니다.")
else:
    print(f"{name}: {price:,}원")
```

실행 결과:

```text
녹차: 3,500원
```

데이터와 계산은 모듈에, 사용자와의 대화(입력·출력·예외 안내)는 `main.py`에 두는 것이 기본 구조입니다.

## 11.13 흔한 오류 모음

### 오류 1: `import` 없이 모듈 사용 (`NameError`)

```python
# 오류 예제: 실행하면 NameError 발생
print(random.randint(1, 6))
```

`import random`을 파일 위쪽에 추가하세요. 함수와 마찬가지로 가져오는 코드가 먼저 실행되어야 합니다.

### 오류 2: 모듈 이름 오타 (`ModuleNotFoundError`)

```python
# 오류 예제: 실행하면 ModuleNotFoundError 발생
import maths
```

실행 결과(마지막 줄):

```text
ModuleNotFoundError: No module named 'maths'
```

표준 모듈 이름의 철자를 확인하세요. 외부 패키지라면 설치(`pip install`)가 먼저입니다.

### 오류 3: 내 파일이 표준 모듈을 가림 (오류 없이 틀림)

같은 폴더에 `random.py`라는 파일을 만들면, `import random`이 표준 모듈이 아닌 내 파일을 가져옵니다. `random.randint`가 없다는 `AttributeError`가 나거나, 더 나쁘게는 조용히 다른 동작을 합니다.

- 내 파일 이름은 `random.py`, `math.py`, `test.py`처럼 기존 이름과 겹치지 않게 짓습니다.
- 이상하게 모듈 기능이 없다고 나오면, 같은 폴더에 같은 이름 파일이 있는지 먼저 확인하세요.

### 오류 4: 모든 예외를 뭉개는 `except:` (오류 없이 틀림)

```python
# 나쁜 예: 버그까지 숨겨 버림
try:
    result = total / count   # total, count 오타가 있어도
except:
    result = 0               # 조용히 0이 됨
```

`except:`는 `NameError` 같은 코드 버그까지 잡아 숨깁니다. 예상한 예외 종류를 명시하세요.

```python
# 좋은 예
total, count = 100, 0
try:
    result = total / count
except ZeroDivisionError:
    result = 0
```

### 오류 5: 예외 종류를 잘못 지정 (처리되지 않음)

```python
# 오류 예제: ValueError가 나는데 ZeroDivisionError만 잡고 있음
try:
    number = int("열")
except ZeroDivisionError:
    print("0으로 나눌 수 없습니다.")
```

`int("열")`은 `ValueError`를 일으키므로 위 `except`는 동작하지 않고 프로그램이 멈춥니다. traceback 맨 아래 줄에서 실제 예외 종류를 확인하고 맞추세요.

### 오류 6: `try` 블록이 너무 넓음 (오류 없이 틀림)

```python
# 나쁜 예: 출력 코드의 오류까지 변환 실패로 오인
def grade_of(score):
    if not 0 <= score <= 100:
        raise ValueError("점수 범위 초과")
    return "A" if score >= 90 else "B"

text = "150"
try:
    score = int(text)
    print(f"학점: {grade_of(score)}")  # 여기서 난 ValueError도 아래로 감
except ValueError:
    print("숫자가 아닙니다.")  # 실제로는 숫자는 맞고 범위만 틀림
```

실패할 수 있는 줄만 `try`에 넣고, 성공 후 처리는 `else`나 블록 밖으로 빼세요.

### 오류 7: 모듈 테스트 코드가 import할 때마다 실행됨 (오류 없이 틀림)

```python
# 파일: mymath.py (나쁜 예)
def average(numbers):
    return sum(numbers) / len(numbers)

print(average([80, 90, 100]))  # 가져올 때마다 출력됨
```

테스트 코드는 `if __name__ == "__main__":` 아래로 옮기세요.

### 오류를 고치는 순서

1. traceback **맨 아래 줄**에서 예외 종류와 메시지를 읽습니다.
2. 그 위에서 **파일과 줄 번호**를 확인합니다.
3. 그 줄의 값들을 `print()`로 찍어, 예상과 무엇이 다른지 봅니다.
4. 사용자 입력·외부 데이터 때문이면 예외 처리나 조건 검사를 추가하고, 코드 버그이면 코드를 고칩니다.

## 종합 예제: 모듈과 예외 처리로 완성하는 프로그램

### 종합 예제 1. 안전한 성적 입력과 통계 분석

숫자가 아닌 입력과 범위를 벗어난 입력을 모두 막으면서 점수를 모으고, `statistics` 모듈로 분석합니다. 9장의 성적 분석, 10장의 함수 나누기에 이 장의 내용이 얹힌 형태입니다.

```python
import statistics

def input_score(index):
    """올바른 점수를 입력받을 때까지 반복한다."""
    while True:
        text = input(f"{index}번 학생 점수 (0~100, 종료는 q): ")
        if text.strip().lower() == "q":
            return None
        try:
            score = int(text)
        except ValueError:
            print("  숫자로 입력해 주세요.")
            continue
        if 0 <= score <= 100:
            return score
        print("  0부터 100 사이로 입력해 주세요.")

def analyze(scores):
    """점수 목록의 통계를 딕셔너리로 반환한다."""
    return {
        "인원": len(scores),
        "평균": statistics.mean(scores),
        "중간값": statistics.median(scores),
        "최고점": max(scores),
        "최저점": min(scores),
    }

def main():
    scores = []
    while True:
        score = input_score(len(scores) + 1)
        if score is None:
            break
        scores.append(score)

    if not scores:
        print("입력된 점수가 없습니다.")
        return

    result = analyze(scores)
    print("\n=== 성적 분석 ===")
    print(f"인원: {result['인원']}명")
    print(f"평균: {result['평균']:.1f}점")
    print(f"중간값: {result['중간값']:.1f}점")
    print(f"최고점: {result['최고점']}점, 최저점: {result['최저점']}점")

if __name__ == "__main__":
    main()
```

실행 예:

```text
1번 학생 점수 (0~100, 종료는 q): 85
2번 학생 점수 (0~100, 종료는 q): 구십
  숫자로 입력해 주세요.
2번 학생 점수 (0~100, 종료는 q): 150
  0부터 100 사이로 입력해 주세요.
2번 학생 점수 (0~100, 종료는 q): 92
3번 학생 점수 (0~100, 종료는 q): 78
4번 학생 점수 (0~100, 종료는 q): q

=== 성적 분석 ===
인원: 3명
평균: 85.0점
중간값: 85.0점
최고점: 92점, 최저점: 78점
```

읽어 볼 지점:

- 변환 실패(`ValueError`)와 범위 초과를 따로 안내합니다.
- 빈 목록이면 통계를 계산하지 않고 먼저 돌아갑니다. `statistics.mean([])`의 예외를 조건 검사로 예방한 것입니다.
- 입력(`input_score`), 계산(`analyze`), 조립(`main`)이 나뉘어 있습니다. `analyze`는 다른 파일로 옮겨 모듈로 만들기도 쉽습니다.

### 종합 예제 2. 카페 주문 프로그램 (없는 메뉴 처리 완성)

10장 카페 프로그램에서 예고했던 `KeyError` 처리를 완성하고, 영수증에 `datetime`으로 날짜를 찍습니다.

```python
from datetime import date

MENU = {
    "아메리카노": 4000,
    "카페라떼": 4500,
    "녹차": 3500,
    "케이크": 6000,
}

def take_order():
    """주문을 받아 {메뉴: 수량} 딕셔너리를 반환한다."""
    order = {}
    print("메뉴:", ", ".join(MENU))
    print("주문을 마치려면 빈 줄을 입력하세요.")
    while True:
        name = input("메뉴 이름: ").strip()
        if name == "":
            break
        try:
            price = MENU[name]
        except KeyError:
            print(f"  '{name}'은(는) 메뉴에 없습니다.")
            continue
        text = input(f"  {name} 수량: ")
        try:
            quantity = int(text)
        except ValueError:
            print("  수량은 숫자로 입력해 주세요.")
            continue
        if quantity <= 0:
            print("  수량은 1개 이상이어야 합니다.")
            continue
        order[name] = order.get(name, 0) + quantity
        print(f"  {name} {quantity}개 추가 ({price:,}원 × {quantity})")
    return order

def print_receipt(order):
    """주문 내역과 합계를 영수증 모양으로 출력한다."""
    today = date.today()
    print(f"\n=== 영수증 ({today}) ===")
    total = 0
    for name, quantity in order.items():
        amount = MENU[name] * quantity
        total += amount
        print(f"{name} × {quantity} = {amount:,}원")
    print(f"합계: {total:,}원")

def main():
    order = take_order()
    if order:
        print_receipt(order)
    else:
        print("주문이 없습니다.")

if __name__ == "__main__":
    main()
```

실행 예 (날짜는 실행한 날에 따라 달라집니다):

```text
메뉴: 아메리카노, 카페라떼, 녹차, 케이크
주문을 마치려면 빈 줄을 입력하세요.
메뉴 이름: 아메리카노
  아메리카노 수량: 2
  아메리카노 2개 추가 (4,000원 × 2)
메뉴 이름: 짜장면
  '짜장면'은(는) 메뉴에 없습니다.
메뉴 이름: 케이크
  케이크 수량: 한개
  수량은 숫자로 입력해 주세요.
메뉴 이름: 케이크
  케이크 수량: 1
  케이크 1개 추가 (6,000원 × 1)
메뉴 이름: 

=== 영수증 (2026-12-15) ===
아메리카노 × 2 = 8,000원
케이크 × 1 = 6,000원
합계: 14,000원
```

읽어 볼 지점:

- 없는 메뉴(`KeyError`), 숫자가 아닌 수량(`ValueError`), 0 이하 수량(조건 검사)을 각각 다르게 안내하고, 어느 경우에도 프로그램이 죽지 않습니다.
- 같은 메뉴를 두 번 주문하면 `order.get(name, 0)`으로 수량이 합쳐집니다.
- 메뉴 데이터(`MENU`)와 주문·출력 함수가 나뉘어 있어, `MENU`와 가격 계산을 `menu.py` 모듈로 분리하기 쉬운 구조입니다. 직접 분리해 보는 것이 좋은 복습 과제입니다.

## 실습 문제

### 기본 실습

**문제 1.** `math` 모듈을 가져와 `math.sqrt(144)`, `math.floor(7.9)`, `math.ceil(7.1)`, `math.gcd(18, 24)`의 결과를 각각 출력하세요.

**문제 2.** `random` 모듈로 주사위를 5번 굴린 결과를 리스트로 만들어 출력하세요. `random.seed(42)`로 결과를 고정해, 본문의 주사위 예제와 같은 값이 나오는지 확인하세요.

**문제 3.** `datetime` 모듈을 사용해 2026년 12월 15일로부터 30일 뒤의 날짜와, 그날이 무슨 요일인지(월요일=0) 출력하세요.

**문제 4.** 점수 목록 `[72, 88, 95, 60, 47]`의 평균과 중간값을 `statistics` 모듈로 구해 출력하세요.

**문제 5.** 같은 폴더에 두 파일을 만드세요. `converter.py`에는 섭씨를 화씨로 바꾸는 `to_fahrenheit(celsius)` 함수를 두고, `main.py`에서는 이 모듈을 가져와 0, 25, 100도를 변환해 출력하세요. `converter.py`에는 `if __name__ == "__main__":` 아래에 테스트 코드도 넣어, 직접 실행할 때와 가져올 때의 차이를 확인하세요.

**문제 6.** 사용자에게 나이를 입력받아 내년 나이를 출력하는 프로그램을 만드세요. 숫자가 아닌 값을 입력하면 "숫자로 입력해 주세요."라고 안내하고 프로그램이 멈추지 않아야 합니다.

**문제 7.** 두 숫자 `a`, `b`를 받아 `a / b`를 반환하는 `safe_divide(a, b)` 함수를 만드세요. `b`가 0이면 `None`을 반환해야 합니다. `safe_divide(20, 4)`와 `safe_divide(20, 0)`의 결과를 출력하세요.

### 응용 실습

**문제 8.** `random.sample()`을 사용해 1부터 45까지의 숫자 중 중복 없이 6개를 뽑아 오름차순으로 정렬해 출력하세요. (힌트: `random.sample(range(1, 46), 6)`)

**문제 9.** 올바른 나이를 입력받을 때까지 반복하는 `input_age()` 함수를 만드세요. 숫자가 아닌 입력과 음수 입력을 각각 다르게 안내해야 합니다. 입력이 끝나면 "입력한 나이: ○○세"를 출력하세요.

**문제 10.** 문자열 `"apple banana apple orange banana apple"`에서 단어별 등장 횟수를 `Counter`로 세고, 많이 나온 순서대로 `단어: 횟수` 형태로 출력하세요.

### 도전 실습

**문제 11.** 잔액에서 금액을 출금하는 `withdraw(balance, amount)` 함수를 만드세요. 금액이 잔액보다 크면 `raise ValueError("잔액이 부족합니다.")`로 예외를 일으키고, 남은 잔액을 반환하세요. 호출하는 쪽에서 `try-except`로 처리해, 잔액 10,000원에서 3,000원 출금과 20,000원 출금을 각각 시도한 결과를 출력하세요.

**문제 12.** 아래 코드에서 문제 3개를 찾고, 올바르게 고치세요.

```python
# 오류 예제: 아래 코드에서 문제 3개를 찾으세요
from math import *

def average(scores):
    try:
        return sum(scores) / len(scores)
    except:
        return 0

print(sqrt(81))
print(average([]))

try:
    number = int("열")
except ZeroDivisionError:
    print("변환에 실패했습니다.")
```

## 장 정리

- 모듈은 함수·변수 등을 모아 둔 파이썬 파일입니다. 코드를 주제별 파일로 나누면 재사용과 수정이 쉬워집니다.
- `import 모듈이름`으로 가져와 `모듈이름.기능` 형태로 쓰는 것이 기본입니다. 출처가 분명하고 이름 충돌이 없습니다.
- `from 모듈 import 기능`은 짧지만 출처가 흐려지고 내 이름과 충돌할 수 있습니다. `as` 별칭은 관례가 있을 때만 쓰고, `import *`는 사용하지 않습니다.
- 표준 라이브러리에는 `math`(수학), `random`(무작위), `datetime`(날짜), `statistics`(통계), `collections.Counter`(개수 세기) 등이 들어 있습니다. 직접 만들기 전에 "이미 있는가?"를 먼저 확인하세요.
- `random` 예제는 `random.seed()`로 결과를 고정하면 검증과 재현이 쉽습니다. `shuffle()`은 원본 목록을 직접 바꿉니다.
- 내 `.py` 파일도 모듈입니다. 파일 이름에서 `.py`를 뺀 이름으로 `import`하며, 같은 폴더에 있어야 합니다. 표준 모듈과 같은 파일 이름은 피하세요.
- 모듈을 가져오면 파일 코드가 한 번 실행됩니다. 테스트·실행 코드는 `if __name__ == "__main__":` 아래에 두어, 직접 실행할 때만 돌게 하세요.
- 문법 오류는 실행 전에, 예외는 실행 중에 발생합니다. traceback은 맨 아래 줄(예외 종류와 메시지)부터 읽습니다.
- `try` 블록에는 실패할 수 있는 줄만 넣고, `except`에는 예상한 예외 종류를 명시합니다. 모든 예외를 잡는 `except:`는 버그까지 숨깁니다.
- 여러 예외는 `except`를 나누거나 괄호로 묶어 처리합니다. `except ... as e`로 상세 메시지를 확인할 수 있습니다.
- `else`는 오류 없이 끝났을 때, `finally`는 항상 실행됩니다.
- 모양이 틀린 입력은 예외로, 범위가 틀린 입력은 조건문으로 검사합니다. 예상 가능한 상황은 조건으로 먼저 막고, 그래도 일어나는 실패는 예외로 받습니다.
- `raise`로 내 함수에서도 예외를 일으켜, 잘못된 인자를 조용히 넘기지 않고 분명히 알릴 수 있습니다.

## 자기 점검 체크리스트

- [ ] 모듈이 무엇인지, 파일로 나누면 무엇이 좋은지 설명할 수 있다.
- [ ] `import` 후 `모듈이름.기능` 형태로 표준 모듈을 사용할 수 있다.
- [ ] `from ... import ...`와 `import *`의 주의점을 설명할 수 있다.
- [ ] `math`, `random`, `datetime`, `statistics`의 대표 기능을 사용할 수 있다.
- [ ] `random.seed()`로 결과를 고정하는 이유를 설명할 수 있다.
- [ ] 내 함수를 별도 파일로 만들고 다른 파일에서 가져다 쓸 수 있다.
- [ ] `if __name__ == "__main__":`이 필요한 이유를 설명할 수 있다.
- [ ] traceback에서 예외 종류와 발생 위치를 찾을 수 있다.
- [ ] `try-except`로 입력 변환 실패와 0으로 나누기를 처리할 수 있다.
- [ ] 여러 예외를 구분해 처리하고 `else`·`finally`의 역할을 설명할 수 있다.
- [ ] 올바른 입력을 받을 때까지 반복하는 검증 함수를 만들 수 있다.
- [ ] `raise`로 잘못된 인자를 알리는 함수를 만들 수 있다.

## 다음 장 예고

12장에서는 **파일 입출력**을 배웁니다. 지금까지 만든 프로그램은 종료되면 변수에 담긴 값이 모두 사라졌습니다. `open()`과 `with` 문으로 텍스트 파일을 쓰고 읽으면, 성적표나 주문 내역을 저장해 두었다가 다음 실행 때 다시 불러올 수 있습니다. 이 장에서 예고한 `FileNotFoundError` 처리와, `finally` 대신 파일을 안전하게 닫아 주는 `with` 문의 역할도 그때 완성합니다.

## 실습 정답과 해설

> 학생 배포 시 이 부분은 제외하세요.

### 문제 1

```python
import math

print(math.sqrt(144))
print(math.floor(7.9))
print(math.ceil(7.1))
print(math.gcd(18, 24))
```

해설: 12.0, 7, 8, 6이 출력됩니다.

### 문제 2

```python
import random

random.seed(42)
dice = [random.randint(1, 6) for _ in range(5)]
print(dice)
```

해설: `[6, 1, 1, 6, 3]`이 출력됩니다. 같은 씨앗을 주면 같은 순서로 숫자가 나옵니다.

### 문제 3

```python
from datetime import date, timedelta

start = date(2026, 12, 15)
later = start + timedelta(days=30)
print(later)
print(later.weekday())
```

해설: 2027-01-14와 3(목요일)이 출력됩니다. 월말·연말을 넘는 계산도 `timedelta`가 알아서 처리합니다.

### 문제 4

```python
import statistics

scores = [72, 88, 95, 60, 47]
print(statistics.mean(scores))
print(statistics.median(scores))
```

해설: 평균 72.4, 중간값 72가 출력됩니다.

### 문제 5

파일 1: `converter.py`

```python
# 파일: converter.py
"""온도 변환 함수 모음."""

def to_fahrenheit(celsius):
    """섭씨를 화씨로 변환한다."""
    return celsius * 9 / 5 + 32

if __name__ == "__main__":
    print(to_fahrenheit(100))
```

파일 2: `main.py`

```python
# 파일: main.py
import converter

for celsius in [0, 25, 100]:
    print(f"{celsius}°C = {converter.to_fahrenheit(celsius):.1f}°F")
```

해설: `main.py`를 실행하면 32.0°F, 77.0°F, 212.0°F가 출력되고, `converter.py`의 테스트 출력(212.0)은 나오지 않습니다. `converter.py`를 직접 실행하면 테스트 코드가 돌아 212.0만 출력됩니다.

### 문제 6

```python
try:
    age = int(input("나이를 입력하세요: "))
    print(f"내년이면 {age + 1}살입니다.")
except ValueError:
    print("숫자로 입력해 주세요.")
```

해설: 숫자가 아닌 값을 입력하면 `ValueError`가 발생해 안내 문구가 출력되고, 프로그램은 정상 종료됩니다.

### 문제 7

```python
def safe_divide(a, b):
    try:
        return a / b
    except ZeroDivisionError:
        return None

print(safe_divide(20, 4))
print(safe_divide(20, 0))
```

해설: 5.0과 `None`이 출력됩니다.

### 문제 8

```python
import random

numbers = sorted(random.sample(range(1, 46), 6))
print(numbers)
```

해설: 실행할 때마다 다른 6개 숫자가 오름차순으로 출력됩니다. `sample()`은 중복 없이 뽑으므로 같은 숫자가 두 번 나오지 않습니다. 결과를 고정하고 싶으면 앞에 `random.seed(원하는 숫자)`를 추가하세요.

### 문제 9

```python
def input_age():
    while True:
        text = input("나이를 입력하세요: ")
        try:
            age = int(text)
        except ValueError:
            print("숫자로 입력해 주세요.")
            continue
        if age < 0:
            print("나이는 음수가 될 수 없습니다.")
            continue
        return age

age = input_age()
print(f"입력한 나이: {age}세")
```

해설: 모양이 틀린 입력은 예외로, 범위가 틀린 입력은 조건문으로 검사하는 11.10의 패턴 그대로입니다.

### 문제 10

```python
from collections import Counter

words = "apple banana apple orange banana apple".split()
counter = Counter(words)
for word, count in counter.most_common():
    print(f"{word}: {count}")
```

해설: `apple: 3`, `banana: 2`, `orange: 1` 순서로 출력됩니다.

### 문제 11

```python
def withdraw(balance, amount):
    if amount > balance:
        raise ValueError("잔액이 부족합니다.")
    return balance - amount

balance = 10000
for amount in [3000, 20000]:
    try:
        balance = withdraw(balance, amount)
        print(f"{amount:,}원 출금 완료. 남은 잔액: {balance:,}원")
    except ValueError as e:
        print(f"{amount:,}원 출금 실패: {e}")
```

해설: 3,000원 출금 후 잔액 7,000원이 출력되고, 20,000원 출금은 잔액 부족으로 실패해 안내가 출력됩니다. 실패한 경우 `balance`는 바뀌지 않습니다.

### 문제 12

문제 3개는 다음과 같습니다.

1. `from math import *`는 모듈의 모든 이름을 가져와 출처가 흐려지고 이름 충돌 위험이 있습니다. `import math`로 바꾸고 `math.sqrt`처럼 써야 합니다.
2. `average`의 `except:`가 모든 예외를 잡아, 빈 목록의 `ZeroDivisionError`뿐 아니라 코드 버그까지 숨깁니다. 예상한 예외만 명시하거나, 빈 목록을 조건으로 먼저 검사해야 합니다.
3. `int("열")`은 `ValueError`를 일으키는데 `except ZeroDivisionError`로 받고 있어 처리되지 않고 프로그램이 멈춥니다. 예외 종류를 `ValueError`로 맞춰야 합니다.

고친 코드:

```python
import math

def average(scores):
    if not scores:
        return 0
    return sum(scores) / len(scores)

print(math.sqrt(81))
print(average([]))

try:
    number = int("열")
except ValueError:
    print("변환에 실패했습니다.")
```

해설: 9.0, 0, "변환에 실패했습니다."가 출력됩니다. 세 문제 모두 이 장의 핵심 함정(`import *`, 뭉개는 `except:`, 잘못된 예외 종류)입니다.
