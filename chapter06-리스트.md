# 6장. 리스트

> 지금까지는 변수 하나에 값 하나를 저장했습니다. 그런데 학생 30명의 점수, 장바구니에 담긴 상품, 일주일간의 기온처럼 **여러 값을 한꺼번에** 다뤄야 할 때가 훨씬 많습니다. 이때 쓰는 자료형이 **리스트(list)**입니다. 리스트는 값을 순서대로 줄 세워 담는 상자이며, 값을 추가·삭제·수정·정렬할 수 있어 앞으로 배울 반복문(9장)과 함께 파이썬 프로그램의 중심이 됩니다. 4장에서 문자열을 다루며 익힌 인덱싱과 슬라이싱이 그대로 통하니, 문자열과 비교하면서 배우면 훨씬 쉽습니다.

- **강의 시간:** 1주 4시간 (50분 수업 + 10분 휴식 × 4교시 기준)
- **기준 버전:** Python 3.10 이상
- **준비물:** Python이 설치된 컴퓨터, 코드 편집기(VS Code 권장)
- **선수 지식:** 2장. 변수와 자료형, 4장. 문자열 다루기 (인덱싱·슬라이싱·`split()`·`join()`), 5장. 입력, 형 변환, f-string (`map()`으로 여러 값 입력받기)

## 학습 목표

이 장을 마치면 다음을 할 수 있습니다.

1. 리스트를 만들고, 빈 리스트와 여러 자료형이 섞인 리스트를 구분할 수 있다.
2. 인덱싱과 슬라이싱으로 원하는 요소를 꺼내고, `len()`으로 길이를 구할 수 있다.
3. 리스트의 요소를 바꾸고, 문자열과의 차이(변경 가능 여부)를 설명할 수 있다.
4. `append()`, `extend()`, `insert()`로 요소를 추가하고, `remove()`, `pop()`, `del`, `clear()`로 삭제할 수 있다.
5. `in`, `index()`, `count()`로 요소를 찾고, `sum()`, `min()`, `max()`로 통계값을 구할 수 있다.
6. `sort()`와 `sorted()`의 차이를 알고, 오름차순·내림차순으로 정렬할 수 있다.
7. 리스트 연결·반복과, 대입(별칭)과 복사(`copy()`)의 차이를 설명할 수 있다.
8. `split()`·`join()`·입력값으로 리스트를 만들고, 성적 분석·장바구니 같은 실전 프로그램을 작성할 수 있다.

## 4시간 강의 흐름

| 교시 | 내용 | 핵심 활동 |
|---|---|---|
| 1교시 | 6.1 리스트란 무엇인가, 6.2 인덱싱과 슬라이싱, 6.3 요소 바꾸기 | 점수 목록에서 값 꺼내고 바꾸기 |
| 2교시 | 6.4 요소 추가와 삭제, 6.5 찾기와 통계 | 장바구니에 담고 빼기 |
| 3교시 | 6.6 정렬하기, 6.7 연결·반복·복사 | 순위표 정렬, 복사 함정 체험 |
| 4교시 | 6.8 문자열·입력과 리스트, 6.9 실전 패턴, 6.10 흔한 오류, 종합 예제·실습 | 성적 분석 프로그램 완성 |

> **강의 운영 팁:** 리스트는 "칸이 나뉜 긴 상자" 그림을 칠판에 그려 두고, 인덱스 번호를 칸 아래에 적어 가며 설명하면 이해가 빠릅니다. 특히 3교시의 복사 함정(`b = a` 후 `b`를 바꿨는데 `a`도 바뀌는 장면)은 학생이 직접 실행해 놀라는 경험이 중요하니, 결과를 먼저 예측하게 한 뒤 실행하세요.

---

## 6.1 리스트란 무엇인가

### 변수 30개 대신 리스트 하나

학생 5명의 점수를 변수로 저장하면 이렇게 됩니다.

```python
score1 = 85
score2 = 92
score3 = 78
score4 = 96
score5 = 88
print(score1, score2, score3, score4, score5)
```

실행 결과:

```text
85 92 78 96 88
```

학생이 30명이면 변수도 30개가 필요하고, 합계나 평균을 구하기도 번거롭습니다. 리스트를 쓰면 값들을 **하나의 변수**에 순서대로 담을 수 있습니다.

```python
scores = [85, 92, 78, 96, 88]
print(scores)
print(type(scores))
```

실행 결과:

```text
[85, 92, 78, 96, 88]
<class 'list'>
```

리스트는 **대괄호 `[]`** 안에 값들을 쉼표로 구분해 적습니다. 안에 들어 있는 값 하나하나를 **요소(element)** 또는 **항목(item)**이라고 부릅니다. 출력하면 대괄호와 쉼표까지 그대로 보입니다.

### 여러 가지 리스트

요소의 자료형은 무엇이든 될 수 있습니다.

```python
names = ["김철수", "이영희", "박민준"]
prices = [1500, 2800, 900]
temps = [23.5, 24.1, 22.8, 25.0]
print(names)
print(prices)
print(temps)
```

실행 결과:

```text
['김철수', '이영희', '박민준']
[1500, 2800, 900]
[23.5, 24.1, 22.8, 25.0]
```

문자열 요소는 출력될 때 따옴표가 붙어 보입니다. 리스트 안에 문자열이 들어 있다는 표시입니다.

서로 다른 자료형을 섞어 담을 수도 있습니다.

```python
student = ["김철수", 20, 175.5, True]
print(student)
```

실행 결과:

```text
['김철수', 20, 175.5, True]
```

다만 실전에서는 보통 **같은 종류의 값**을 모아 담습니다. 점수 목록, 이름 목록처럼 성격이 같아야 합계·정렬 같은 처리가 자연스럽기 때문입니다.

### 빈 리스트

아직 담을 값이 없을 때는 빈 리스트로 시작합니다.

```python
cart = []
print(cart)
print(len(cart))
```

실행 결과:

```text
[]
0
```

장바구니, 할 일 목록처럼 "처음에는 비어 있다가 하나씩 채우는" 프로그램에서 자주 쓰는 출발점입니다. 요소를 추가하는 방법은 6.4에서 배웁니다.

### `list()`로 만들기

`list()` 함수를 쓰면 다른 값을 리스트로 바꿀 수 있습니다.

```python
print(list("abc"))
print(list((1, 2, 3)))
```

실행 결과:

```text
['a', 'b', 'c']
[1, 2, 3]
```

문자열을 넣으면 글자 하나하나가 요소가 됩니다. `(1, 2, 3)`은 7장에서 배울 튜플인데, 지금은 "리스트로 바꿀 수 있다" 정도만 알아 두세요.

연속된 숫자 목록은 `range()`와 함께 만들 수 있습니다. `range(1, 6)`은 1부터 5까지의 숫자를 뜻합니다(끝 숫자는 포함되지 않습니다).

```python
numbers = list(range(1, 6))
print(numbers)
print(list(range(0, 10, 2)))
```

실행 결과:

```text
[1, 2, 3, 4, 5]
[0, 2, 4, 6, 8]
```

`range()`는 9장 반복문에서 본격적으로 다룹니다. 여기서는 숫자 목록을 빠르게 만드는 도구로만 맛보세요.

### 리스트 이름 짓기

리스트 변수 이름은 보통 **복수형**으로 짓습니다. `score` 하나가 아니라 `scores`처럼요.

```python
scores = [85, 92, 78]      # 점수들
names = ["김철수", "이영희"]  # 이름들
score = 85                 # 점수 하나
```

이름만 봐도 "여러 개가 들어 있다"는 것을 알 수 있어 코드를 읽기 쉬워집니다.

## 6.2 인덱싱과 슬라이싱: 요소 꺼내기

### 인덱스는 0부터

리스트의 각 요소에는 **인덱스(index)**라는 번호가 붙습니다. 문자열과 마찬가지로 **0부터** 시작합니다.

```python
scores = [85, 92, 78, 96, 88]
print(scores[0])
print(scores[1])
print(scores[4])
```

실행 결과:

```text
85
92
88
```

| 인덱스 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 값 | 85 | 92 | 78 | 96 | 88 |

꺼낸 요소는 보통 값처럼 계산에 쓸 수 있습니다.

```python
scores = [85, 92, 78, 96, 88]
total = scores[0] + scores[1]
print(total)
print(f"첫 번째 점수: {scores[0]}점")
```

실행 결과:

```text
177
첫 번째 점수: 85점
```

### 음수 인덱스: 뒤에서 세기

음수 인덱스는 뒤에서부터 셉니다. `-1`이 마지막 요소입니다.

```python
names = ["김철수", "이영희", "박민준", "최지우"]
print(names[-1])
print(names[-2])
```

실행 결과:

```text
최지우
박민준
```

길이를 몰라도 마지막 요소를 꺼낼 수 있어 편리합니다.

### 길이 구하기: `len()`

```python
scores = [85, 92, 78, 96, 88]
print(len(scores))
print(scores[len(scores) - 1])
```

실행 결과:

```text
5
88
```

마지막 인덱스는 항상 `len(리스트) - 1`입니다. 다만 실제로는 `scores[-1]`이 더 짧고 읽기 쉽습니다.

### 범위 밖 인덱스: `IndexError`

존재하지 않는 인덱스를 꺼내면 오류가 발생합니다.

```python
# 오류 예제: 실행하면 IndexError 발생
scores = [85, 92, 78]
print(scores[3])
```

```text
IndexError: list index out of range
```

요소가 3개면 인덱스는 0, 1, 2까지만 있습니다. "개수"와 "마지막 인덱스"를 혼동하는 것이 초보자가 가장 자주 하는 실수입니다.

### 슬라이싱: 부분 잘라 내기

문자열 슬라이싱과 규칙이 같습니다. `리스트[시작:끝]`은 시작부터 **끝 바로 앞까지** 잘라 새 리스트를 만듭니다.

```python
scores = [85, 92, 78, 96, 88, 70]
print(scores[0:3])
print(scores[2:5])
print(scores[:2])
print(scores[4:])
print(scores[:])
```

실행 결과:

```text
[85, 92, 78]
[78, 96, 88]
[85, 92]
[88, 70]
[85, 92, 78, 96, 88, 70]
```

- 시작을 생략하면 처음부터, 끝을 생략하면 마지막까지입니다.
- `scores[:]`는 전체를 잘라 낸 **새 리스트**입니다. 6.7 복사 이야기에서 다시 등장합니다.

간격(세 번째 숫자)도 지정할 수 있습니다.

```python
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
print(numbers[::2])
print(numbers[1::2])
print(numbers[::-1])
```

실행 결과:

```text
[0, 2, 4, 6, 8]
[1, 3, 5, 7, 9]
[9, 8, 7, 6, 5, 4, 3, 2, 1, 0]
```

`[::-1]`은 문자열에서와 마찬가지로 순서를 뒤집습니다. 단, 원본은 바뀌지 않고 뒤집힌 새 리스트가 만들어집니다.

### 슬라이싱은 범위를 벗어나도 오류가 아니다

인덱싱과 달리 슬라이싱은 범위를 크게 잡아도 오류 없이 있는 만큼만 돌려줍니다.

```python
scores = [85, 92, 78]
print(scores[0:100])
print(scores[10:20])
```

실행 결과:

```text
[85, 92, 78]
[]
```

이 성질 덕분에 "앞에서 최대 3개" 같은 처리를 안전하게 할 수 있습니다.

## 6.3 요소 바꾸기: 리스트는 변경 가능하다

### 인덱스로 대입하기

리스트는 요소를 직접 바꿀 수 있습니다. 바꿀 위치의 인덱스에 새 값을 대입하면 됩니다.

```python
scores = [85, 92, 78, 96, 88]
scores[2] = 80
print(scores)
scores[-1] = 90
print(scores)
```

실행 결과:

```text
[85, 92, 80, 96, 88]
[85, 92, 80, 96, 90]
```

기존 값을 이용해 고치는 것도 됩니다.

```python
scores = [85, 92, 78]
scores[0] = scores[0] + 5
scores[1] += 3
print(scores)
```

실행 결과:

```text
[90, 95, 78]
```

`scores[1] += 3`은 3장에서 배운 복합 대입을 요소에 적용한 것입니다.

### 문자열과의 결정적인 차이

4장에서 문자열은 **불변(immutable)**이라고 배웠습니다. 글자 하나를 직접 바꿀 수 없어 새 문자열을 만들어야 했죠.

```python
# 오류 예제: 실행하면 TypeError 발생
word = "python"
word[0] = "P"
```

```text
TypeError: 'str' object does not support item assignment
```

반면 리스트는 **변경 가능(mutable)**합니다. 이 차이가 리스트를 "살아 있는 목록"으로 만드는 핵심입니다. 장바구니에 담고 빼고, 점수를 고치고, 순서를 바꾸는 일이 모두 이 성질 덕분에 가능합니다.

| 구분 | 문자열 `str` | 리스트 `list` |
|---|---|---|
| 인덱싱·슬라이싱 | 가능 | 가능 |
| `len()` | 가능 | 가능 |
| 요소 직접 변경 | 불가능 | 가능 |
| 추가·삭제 메서드 | 없음 | 있음 |

### 슬라이싱으로 여러 개 한 번에 바꾸기

슬라이스 구간에 리스트를 대입하면 그 구간이 통째로 교체됩니다. 개수가 달라도 됩니다.

```python
numbers = [1, 2, 3, 4, 5]
numbers[1:3] = [20, 30, 40]
print(numbers)
numbers[0:2] = [100]
print(numbers)
```

실행 결과:

```text
[1, 20, 30, 40, 5]
[100, 30, 40, 5]
```

자주 쓰지는 않지만, "리스트는 길이가 변할 수 있다"는 감각을 익히는 데 좋은 예입니다.

### 두 요소 맞바꾸기

2장에서 배운 동시 대입은 리스트 요소에도 그대로 통합니다.

```python
names = ["김철수", "이영희", "박민준"]
names[0], names[2] = names[2], names[0]
print(names)
```

실행 결과:

```text
['박민준', '이영희', '김철수']
```

정렬 알고리즘의 기본 동작이 바로 이 맞바꾸기입니다.

## 6.4 요소 추가와 삭제

리스트를 다루는 메서드는 대부분 **원본 리스트 자체를 바꾸고**, 돌려주는 값은 없습니다(`None`). 문자열 메서드와 정반대이니 주의하세요.

### 끝에 추가: `append()`

```python
cart = []
cart.append("사과")
cart.append("우유")
cart.append("빵")
print(cart)
print(len(cart))
```

실행 결과:

```text
['사과', '우유', '빵']
3
```

빈 리스트에서 시작해 하나씩 채우는 가장 기본적인 패턴입니다.

### 여러 개 이어 붙이기: `extend()`

`extend()`는 다른 리스트의 요소들을 하나씩 풀어 끝에 이어 붙입니다.

```python
cart = ["사과", "우유"]
cart.extend(["빵", "달걀"])
print(cart)
```

실행 결과:

```text
['사과', '우유', '빵', '달걀']
```

`append()`에 리스트를 넣으면 리스트가 통째로 한 요소가 됩니다. 둘의 차이를 꼭 구분하세요.

```python
a = [1, 2]
a.append([3, 4])
print(a)

b = [1, 2]
b.extend([3, 4])
print(b)
```

실행 결과:

```text
[1, 2, [3, 4]]
[1, 2, 3, 4]
```

### 원하는 위치에 끼워 넣기: `insert()`

`insert(인덱스, 값)`은 그 위치에 값을 끼워 넣고, 뒤 요소들을 한 칸씩 밀어냅니다.

```python
names = ["김철수", "박민준", "최지우"]
names.insert(1, "이영희")
print(names)
names.insert(0, "정수아")
print(names)
```

실행 결과:

```text
['김철수', '이영희', '박민준', '최지우']
['정수아', '김철수', '이영희', '박민준', '최지우']
```

인덱스가 길이보다 크면 맨 끝에 붙고, 음수 인덱스도 쓸 수 있습니다.

```python
numbers = [1, 2, 3]
numbers.insert(100, 4)
print(numbers)
numbers.insert(-1, 99)
print(numbers)
```

실행 결과:

```text
[1, 2, 3, 4]
[1, 2, 3, 99, 4]
```

`insert(-1, ...)`은 마지막 요소 **앞**에 끼워 넣는다는 점에 주의하세요.

### 값으로 삭제: `remove()`

`remove(값)`은 그 값을 가진 **첫 번째** 요소를 지웁니다.

```python
fruits = ["사과", "바나나", "사과", "포도"]
fruits.remove("사과")
print(fruits)
```

실행 결과:

```text
['바나나', '사과', '포도']
```

없는 값을 지우려고 하면 `ValueError`가 발생합니다.

```python
# 오류 예제: 실행하면 ValueError 발생
fruits = ["사과", "바나나"]
fruits.remove("수박")
```

```text
ValueError: list.remove(x): x not in list
```

그래서 지우기 전에 `in`으로 있는지 확인하는 습관이 좋습니다(6.5).

### 위치로 삭제하고 값 받기: `pop()`

`pop()`은 요소를 지우면서 그 값을 돌려줍니다. 괄호가 비면 마지막 요소를 꺼냅니다.

```python
stack = [10, 20, 30]
last = stack.pop()
print(last)
print(stack)
first = stack.pop(0)
print(first)
print(stack)
```

실행 결과:

```text
30
[10, 20]
10
[20]
```

"꺼내서 사용한다"는 느낌이라, 할 일 목록에서 완료한 일을 하나씩 처리하는 패턴에 잘 맞습니다. 빈 리스트에서 `pop()`하면 `IndexError`가 발생합니다.

### 위치로 삭제만 하기: `del`

값이 필요 없으면 `del`로 지웁니다. 슬라이싱 구간도 지울 수 있습니다.

```python
numbers = [1, 2, 3, 4, 5]
del numbers[0]
print(numbers)
del numbers[1:3]
print(numbers)
```

실행 결과:

```text
[2, 3, 4, 5]
[2, 5]
```

### 전부 비우기: `clear()`

```python
cart = ["사과", "우유"]
cart.clear()
print(cart)
print(len(cart))
```

실행 결과:

```text
[]
0
```

### 추가·삭제 메서드 정리

| 메서드 | 하는 일 | 돌려주는 값 |
|---|---|---|
| `append(값)` | 끝에 하나 추가 | 없음 |
| `extend(리스트)` | 끝에 여러 개 이어 붙이기 | 없음 |
| `insert(인덱스, 값)` | 위치에 끼워 넣기 | 없음 |
| `remove(값)` | 값으로 첫 번째 삭제 | 없음 |
| `pop()` / `pop(인덱스)` | 위치로 삭제 | 지운 값 |
| `del 리스트[인덱스]` | 위치·구간 삭제 | 없음 |
| `clear()` | 전부 삭제 | 없음 |

> **주의:** `cart = cart.append("사과")`라고 쓰면 안 됩니다. `append()`는 돌려주는 값이 없어서 `cart`가 `None`이 되어 버립니다. 6.10 흔한 오류에서 다시 다룹니다.

## 6.5 찾기와 통계

### 들어 있는지 확인: `in`과 `not in`

```python
fruits = ["사과", "바나나", "포도"]
print("사과" in fruits)
print("수박" in fruits)
print("수박" not in fruits)
```

실행 결과:

```text
True
False
True
```

문자열의 `in`이 "부분 문자열"을 찾았다면, 리스트의 `in`은 **요소와 정확히 같은 값**이 있는지를 찾습니다.

```python
names = ["김철수", "이영희"]
print("김" in names)
print("김철수" in names)
```

실행 결과:

```text
False
True
```

### 위치 찾기: `index()`

```python
fruits = ["사과", "바나나", "포도", "바나나"]
print(fruits.index("바나나"))
print(fruits.index("포도"))
```

실행 결과:

```text
1
2
```

`remove()`처럼 첫 번째로 찾은 위치를 돌려줍니다. 없는 값을 찾으면 `ValueError`가 발생하므로, `in`으로 먼저 확인하는 패턴을 익혀 두세요. 조건문(8장)을 배우면 이 확인을 자연스럽게 쓸 수 있습니다.

### 개수 세기: `count()`

```python
grades = ["A", "B", "A", "C", "A", "B"]
print(grades.count("A"))
print(grades.count("B"))
print(grades.count("D"))
```

실행 결과:

```text
3
2
0
```

없는 값은 오류가 아니라 `0`을 돌려줍니다.

### 합계·최소·최대: `sum()`, `min()`, `max()`

숫자 리스트에서는 통계값을 한 번에 구할 수 있습니다.

```python
scores = [85, 92, 78, 96, 88]
print(sum(scores))
print(min(scores))
print(max(scores))
print(sum(scores) / len(scores))
```

실행 결과:

```text
439
78
96
87.8
```

평균은 `합계 / 개수`로 직접 계산합니다. 빈 리스트에 `min()`·`max()`를 쓰면 `ValueError`가 발생하고, `sum([])`은 `0`입니다.

```python
print(sum([]))
print(len([]))
```

실행 결과:

```text
0
0
```

문자열 리스트의 `min()`·`max()`는 사전 순서(유니코드 순서)로 비교합니다.

```python
names = ["김철수", "이영희", "박민준"]
print(min(names))
print(max(names))
```

실행 결과:

```text
김철수
이영희
```

### 최댓값의 위치 찾기

`max()`와 `index()`를 조합하면 1등이 몇 번째인지 알 수 있습니다.

```python
scores = [85, 92, 78, 96, 88]
best = max(scores)
print(best)
print(scores.index(best))
```

실행 결과:

```text
96
3
```

인덱스 3은 네 번째 학생이라는 뜻입니다. 사람에게 보여 줄 때는 `+ 1`을 하는 경우가 많습니다.

```python
scores = [85, 92, 78, 96, 88]
print(f"최고 점수 {max(scores)}점은 {scores.index(max(scores)) + 1}번째 학생입니다.")
```

실행 결과:

```text
최고 점수 96점은 4번째 학생입니다.
```

## 6.6 정렬하기

### 원본을 정렬: `sort()`

`sort()`는 리스트 자체를 오름차순으로 바꿉니다.

```python
scores = [85, 92, 78, 96, 88]
scores.sort()
print(scores)
```

실행 결과:

```text
[78, 85, 88, 92, 96]
```

내림차순은 `reverse=True`를 붙입니다.

```python
scores = [85, 92, 78, 96, 88]
scores.sort(reverse=True)
print(scores)
```

실행 결과:

```text
[96, 92, 88, 85, 78]
```

문자열 리스트도 사전 순서로 정렬됩니다.

```python
names = ["이영희", "김철수", "박민준"]
names.sort()
print(names)
```

실행 결과:

```text
['김철수', '박민준', '이영희']
```

### 정렬된 새 리스트: `sorted()`

원본을 그대로 두고 정렬된 복사본이 필요하면 `sorted()` 함수를 씁니다.

```python
scores = [85, 92, 78, 96, 88]
ranked = sorted(scores, reverse=True)
print(ranked)
print(scores)
```

실행 결과:

```text
[96, 92, 88, 85, 78]
[85, 92, 78, 96, 88]
```

| 구분 | `리스트.sort()` | `sorted(리스트)` |
|---|---|---|
| 원본 | 바뀜 | 그대로 |
| 돌려주는 값 | 없음(`None`) | 정렬된 새 리스트 |
| 쓰는 때 | 원본 순서가 더 필요 없을 때 | 원본을 보존해야 할 때 |

`scores = scores.sort()`라고 쓰면 `scores`가 `None`이 됩니다. `append()`와 같은 함정입니다.

### 순서만 뒤집기: `reverse()`

`reverse()`는 정렬이 아니라 현재 순서를 거꾸로 뒤집습니다.

```python
numbers = [1, 3, 2]
numbers.reverse()
print(numbers)
```

실행 결과:

```text
[2, 3, 1]
```

내림차순 정렬(`sort(reverse=True)`)과 단순 뒤집기(`reverse()`)는 다릅니다. 위 예에서 내림차순이었다면 `[3, 2, 1]`이 되었을 것입니다.

원본을 건드리지 않고 뒤집으려면 슬라이싱 `[::-1]`을 씁니다.

```python
numbers = [1, 3, 2]
print(numbers[::-1])
print(numbers)
```

실행 결과:

```text
[2, 3, 1]
[1, 3, 2]
```

### 길이 순으로 정렬하기: `key` 맛보기

`key`에 기준을 정하는 함수를 넘기면 그 기준으로 정렬합니다. `len`을 넘기면 글자 수 순입니다.

```python
words = ["banana", "kiwi", "apple", "fig"]
words.sort(key=len)
print(words)
print(sorted(words, key=len, reverse=True))
```

실행 결과:

```text
['fig', 'kiwi', 'apple', 'banana']
['banana', 'apple', 'kiwi', 'fig']
```

`key`는 10장 함수에서 다시 다룹니다. 지금은 "정렬 기준을 바꿀 수 있다"는 것만 기억하세요.

### 정렬 후 상위 몇 개 뽑기

정렬과 슬라이싱을 조합하면 순위표 처리가 쉬워집니다.

```python
scores = [85, 92, 78, 96, 88, 70, 99]
ranked = sorted(scores, reverse=True)
print(ranked[:3])
print(ranked[-3:])
```

실행 결과:

```text
[99, 96, 92]
[85, 78, 70]
```

마지막 줄은 하위 3개이지만 오름차순이 아닙니다. 하위 3개를 낮은 순으로 보려면 오름차순 정렬 후 앞에서 자르는 편이 낫습니다.

```python
scores = [85, 92, 78, 96, 88, 70, 99]
print(sorted(scores)[:3])
```

실행 결과:

```text
[70, 78, 85]
```

### 섞인 자료형은 정렬할 수 없다

숫자와 문자열이 섞인 리스트를 정렬하면 비교할 수 없어 오류가 발생합니다.

```python
# 오류 예제: 실행하면 TypeError 발생
mixed = [3, "사과", 1]
mixed.sort()
```

```text
TypeError: '<' not supported between instances of 'str' and 'int'
```

리스트에는 같은 종류의 값을 담는 것이 좋다고 한 이유 중 하나입니다.

## 6.7 연결, 반복, 그리고 복사

### 리스트 연결: `+`

```python
a = [1, 2, 3]
b = [4, 5]
c = a + b
print(c)
print(a)
print(b)
```

실행 결과:

```text
[1, 2, 3, 4, 5]
[1, 2, 3]
[4, 5]
```

`+`는 새 리스트를 만들고 원본은 그대로 둡니다. `extend()`가 원본을 바꾼다는 점과 대비됩니다.

복합 대입 `+=`는 원본에 이어 붙입니다.

```python
cart = ["사과"]
cart += ["우유", "빵"]
print(cart)
```

실행 결과:

```text
['사과', '우유', '빵']
```

### 리스트 반복: `*`

```python
zeros = [0] * 5
print(zeros)
print(["준비"] * 3)
```

실행 결과:

```text
[0, 0, 0, 0, 0]
['준비', '준비', '준비']
```

초기값으로 채운 목록을 만들 때 유용합니다.

### 대입은 복사가 아니다: 별칭

여기서 이 장에서 가장 중요한 함정이 나옵니다. 다음 코드의 결과를 예측해 보세요.

```python
a = [1, 2, 3]
b = a
b.append(4)
print(a)
print(b)
```

실행 결과:

```text
[1, 2, 3, 4]
[1, 2, 3, 4]
```

`b`에만 추가했는데 `a`까지 바뀌었습니다. `b = a`는 리스트를 복사한 것이 아니라, **같은 리스트에 이름표 하나를 더 붙인 것**이기 때문입니다. 이를 **별칭(aliasing)**이라고 합니다.

```text
a ──┐
    ├──▶ [1, 2, 3, 4]
b ──┘
```

숫자나 문자열에서는 이런 일이 없었습니다. 불변 자료형은 바꿀 수 없어 새 값이 만들어지기 때문입니다. 변경 가능한 리스트에서만 드러나는 성질입니다.

### 진짜 복사: `copy()`와 슬라이싱

독립된 복사본이 필요하면 `copy()`를 쓰거나 전체 슬라이싱 `[:]`을 씁니다.

```python
a = [1, 2, 3]
b = a.copy()
b.append(4)
print(a)
print(b)

c = a[:]
c.append(99)
print(a)
print(c)
```

실행 결과:

```text
[1, 2, 3]
[1, 2, 3, 4]
[1, 2, 3]
[1, 2, 3, 99]
```

`list(a)`로 복사하는 방법도 있습니다. 셋 다 같은 결과입니다.

### 중첩 리스트 맛보기

리스트 안에 리스트를 넣을 수도 있습니다. 표(행과 열)를 표현할 때 씁니다.

```python
table = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
print(table[0])
print(table[1][2])
print(len(table))
```

실행 결과:

```text
[1, 2, 3]
6
3
```

`table[1][2]`는 "두 번째 행의 세 번째 값"입니다. 인덱스를 두 번 이어 쓰는 방식만 익혀 두세요. 본격적인 활용은 반복문을 배운 뒤에 합니다.

주의할 점은 `copy()`가 **얕은 복사**라는 것입니다. 바깥 리스트만 복사되고 안쪽 리스트는 공유됩니다.

```python
a = [[1, 2], [3, 4]]
b = a.copy()
b[0].append(99)
print(a)
print(b)
```

실행 결과:

```text
[[1, 2, 99], [3, 4]]
[[1, 2, 99], [3, 4]]
```

안쪽까지 완전히 복사하는 방법은 뒤에서 다룹니다. 지금은 "중첩 리스트 복사는 조심해야 한다"는 것만 알아 두세요.

### 반복 곱셈의 함정

`[[0] * 3] * 2`처럼 리스트를 곱하면 안쪽 리스트가 공유되어 한쪽을 바꾸면 다른 쪽도 바뀝니다.

```python
table = [[0] * 3] * 2
table[0][0] = 9
print(table)
```

실행 결과:

```text
[[9, 0, 0], [9, 0, 0]]
```

숫자·문자열 같은 불변 요소의 반복은 안전하지만, 리스트 요소의 반복은 위험하다는 것만 기억하세요.

## 6.8 문자열·입력과 리스트

### `split()`: 문자열을 리스트로

4·5장에서 쓴 `split()`의 결과가 바로 리스트였습니다.

```python
sentence = "파이썬은 재미있는 언어이다"
words = sentence.split()
print(words)
print(len(words))
print(words[0], words[-1])
```

실행 결과:

```text
['파이썬은', '재미있는', '언어이다']
3
파이썬은 언어이다
```

쉼표로 구분된 데이터도 같은 방식으로 나눕니다.

```python
data = "사과,바나나,포도"
fruits = data.split(",")
print(fruits)
```

실행 결과:

```text
['사과', '바나나', '포도']
```

### `join()`: 리스트를 문자열로

`join()`은 `split()`의 반대입니다. 구분자를 앞에 두고 문자열 리스트를 합칩니다.

```python
fruits = ["사과", "바나나", "포도"]
print(", ".join(fruits))
print(" / ".join(fruits))
print("".join(fruits))
```

실행 결과:

```text
사과, 바나나, 포도
사과 / 바나나 / 포도
사과바나나포도
```

숫자 리스트는 바로 합칠 수 없습니다. 먼저 문자열로 바꿔야 합니다.

```python
# 오류 예제: 실행하면 TypeError 발생
numbers = [1, 2, 3]
print(", ".join(numbers))
```

```text
TypeError: sequence item 0: expected str instance, int found
```

### 입력받아 리스트 만들기

5장에서 배운 `map()` 패턴에 `list()`를 씌우면 입력값 전체를 리스트로 받을 수 있습니다.

```python
scores = list(map(int, input("점수를 공백으로 구분해 입력: ").split()))
print(scores)
print(f"개수: {len(scores)}, 평균: {sum(scores) / len(scores):.1f}")
```

실행 결과:

```text
점수를 공백으로 구분해 입력: 85 92 78 96 88
[85, 92, 78, 96, 88]
개수: 5, 평균: 87.8
```

읽는 순서는 안쪽부터입니다. 입력 문자열 → `split()`으로 나누기 → `map(int, ...)`로 각각 정수로 바꾸기 → `list()`로 모으기. 이 한 줄이 앞으로 계속 쓰이는 입력 패턴입니다.

문자열 목록은 변환 없이 바로 받습니다.

```python
names = input("이름들을 공백으로 구분해 입력: ").split()
print(names)
print(f"총 {len(names)}명")
```

실행 결과:

```text
이름들을 공백으로 구분해 입력: 김철수 이영희 박민준
['김철수', '이영희', '박민준']
총 3명
```

### 두 리스트 나란히 다루기

이름 목록과 점수 목록처럼 짝을 이루는 리스트는 같은 인덱스로 함께 꺼낼 수 있습니다.

```python
names = ["김철수", "이영희", "박민준"]
scores = [85, 92, 78]
print(f"{names[0]}: {scores[0]}점")
print(f"{names[1]}: {scores[1]}점")
print(f"{names[2]}: {scores[2]}점")
```

실행 결과:

```text
김철수: 85점
이영희: 92점
박민준: 78점
```

지금은 인덱스를 직접 적었지만, 9장 반복문을 배우면 길이에 상관없이 한 번에 출력할 수 있게 됩니다. 최고 점수 학생의 이름도 같은 방식으로 찾을 수 있습니다.

```python
names = ["김철수", "이영희", "박민준"]
scores = [85, 92, 78]
best_index = scores.index(max(scores))
print(f"1등은 {names[best_index]} ({max(scores)}점)")
```

실행 결과:

```text
1등은 이영희 (92점)
```

## 6.9 실전 패턴

### 패턴 1: 합계와 평균

```python
prices = [1500, 2800, 900, 3200]
total = sum(prices)
average = total / len(prices)
print(f"합계: {total:,}원, 평균: {average:,.0f}원")
```

실행 결과:

```text
합계: 8,400원, 평균: 2,100원
```

### 패턴 2: 최댓값·최솟값과 위치

```python
temps = [23.5, 24.1, 22.8, 25.0, 24.4]
print(f"최고 기온: {max(temps)}도 ({temps.index(max(temps)) + 1}일째)")
print(f"최저 기온: {min(temps)}도 ({temps.index(min(temps)) + 1}일째)")
print(f"기온 차: {max(temps) - min(temps):.1f}도")
```

실행 결과:

```text
최고 기온: 25.0도 (4일째)
최저 기온: 22.8도 (3일째)
기온 차: 2.2도
```

### 패턴 3: 장바구니 담고 빼기

```python
cart = []
cart.append("사과")
cart.append("우유")
cart.append("빵")
print("담은 상품:", ", ".join(cart))

cart.remove("우유")
print("우유 제거 후:", ", ".join(cart))
print(f"남은 상품 수: {len(cart)}개")
```

실행 결과:

```text
담은 상품: 사과, 우유, 빵
우유 제거 후: 사과, 빵
남은 상품 수: 2개
```

### 패턴 4: 할 일 목록 처리하기

`pop(0)`으로 맨 앞 일을 꺼내 처리하는 패턴입니다.

```python
todos = ["숙제하기", "운동하기", "책 읽기"]
done = todos.pop(0)
print(f"완료: {done}")
print("남은 일:", todos)
todos.append("장보기")
print("추가 후:", todos)
```

실행 결과:

```text
완료: 숙제하기
남은 일: ['운동하기', '책 읽기']
추가 후: ['운동하기', '책 읽기', '장보기']
```

### 패턴 5: 순위표 만들기

```python
scores = [85, 92, 78, 96, 88]
ranked = sorted(scores, reverse=True)
print(f"1위: {ranked[0]}점")
print(f"2위: {ranked[1]}점")
print(f"3위: {ranked[2]}점")
print(f"꼴찌: {ranked[-1]}점")
```

실행 결과:

```text
1위: 96점
2위: 92점
3위: 88점
꼴찌: 78점
```

### 패턴 6: 개수 세어 비율 구하기

```python
answers = ["예", "아니오", "예", "예", "아니오", "예"]
yes = answers.count("예")
print(f"찬성: {yes}명 ({yes / len(answers):.1%})")
print(f"반대: {answers.count('아니오')}명")
```

실행 결과:

```text
찬성: 4명 (66.7%)
반대: 2명
```

f-string 안에서 따옴표가 겹치지 않도록 안쪽은 작은따옴표를 썼습니다.

### 패턴 7: 앞부분·뒷부분 잘라 쓰기

```python
logs = ["월", "화", "수", "목", "금", "토", "일"]
print("평일:", logs[:5])
print("주말:", logs[5:])
print("최근 3일:", logs[-3:])
```

실행 결과:

```text
평일: ['월', '화', '수', '목', '금']
주말: ['토', '일']
최근 3일: ['금', '토', '일']
```

## 6.10 흔한 오류 모음

### 오류 1: 인덱스 범위 초과 (`IndexError`)

```python
# 오류 예제: 실행하면 IndexError 발생
scores = [85, 92, 78]
print(scores[3])
```

요소가 3개면 마지막 인덱스는 2입니다. 마지막 요소는 `scores[-1]`로 꺼내는 습관을 들이세요.

### 오류 2: 메서드 결과를 대입해 `None` 만들기 (오류 없이 틀림)

```python
scores = [85, 92, 78]
scores = scores.sort()
print(scores)
```

실행 결과:

```text
None
```

`sort()`, `append()`, `reverse()` 등은 원본을 바꾸고 돌려주는 값이 없습니다. 대입하지 말고 그냥 호출하세요.

```python
scores = [85, 92, 78]
scores.sort()
print(scores)
```

실행 결과:

```text
[78, 85, 92]
```

### 오류 3: 대입을 복사로 착각하기 (오류 없이 틀림)

```python
original = [1, 2, 3]
backup = original
backup.append(4)
print(original)
```

실행 결과:

```text
[1, 2, 3, 4]
```

백업본을 만들려면 `backup = original.copy()`라고 써야 합니다.

### 오류 4: 없는 값 삭제·찾기 (`ValueError`)

```python
# 오류 예제: 실행하면 ValueError 발생
fruits = ["사과", "바나나"]
print(fruits.index("수박"))
```

`remove()`와 `index()`는 없는 값에 오류를 냅니다. `in`으로 먼저 확인하거나, 개수만 궁금하면 오류 없는 `count()`를 쓰세요.

### 오류 5: `append()`에 리스트 넣어 중첩 만들기 (오류 없이 틀림)

```python
cart = ["사과"]
cart.append(["우유", "빵"])
print(cart)
print(len(cart))
```

실행 결과:

```text
['사과', ['우유', '빵']]
2
```

여러 개를 풀어 넣으려면 `extend()`를 써야 합니다.

### 오류 6: 빈 리스트에서 꺼내기 (`IndexError`·`ValueError`)

```python
# 오류 예제: 실행하면 IndexError 발생
todos = []
print(todos.pop())
```

빈 리스트의 `pop()`은 `IndexError`, `min()`·`max()`는 `ValueError`를 냅니다. `len()`이 0인지 먼저 확인하는 습관이 필요합니다. 조건문(8장)에서 이 확인을 배웁니다.

### 오류 7: `join()`에 숫자 리스트 넣기 (`TypeError`)

```python
# 오류 예제: 실행하면 TypeError 발생
numbers = [1, 2, 3]
print("-".join(numbers))
```

`join()`은 문자열 리스트 전용입니다. 숫자는 먼저 문자열로 바꿔야 합니다. 바꾸는 간편한 방법은 반복문을 배운 뒤에 다룹니다.

### 오류를 고치는 순서

1. 오류 이름(`IndexError`, `ValueError`, `TypeError`)을 먼저 확인합니다.
2. 인덱스 오류면 `len()`으로 길이를 찍어 보고, 마지막 인덱스가 `길이 - 1`인지 확인합니다.
3. 결과가 `None`이면 메서드 결과를 대입하지 않았는지 확인합니다.
4. 원본까지 바뀌었다면 별칭(대입)과 복사(`copy()`)를 구분했는지 확인합니다.
5. `print(리스트)`로 중간 상태를 자주 확인합니다.

## 종합 예제: 리스트로 목록 관리하기

### 종합 예제 1. 성적 분석 프로그램

점수를 입력받아 평균, 최고·최저, 순위까지 보여 주는 프로그램입니다.

```python
# 성적 분석 프로그램
scores = list(map(int, input("점수를 공백으로 구분해 입력: ").split()))

print(f"입력한 점수: {scores}")
print(f"학생 수: {len(scores)}명")
print(f"합계: {sum(scores)}점")
print(f"평균: {sum(scores) / len(scores):.1f}점")
print(f"최고: {max(scores)}점 ({scores.index(max(scores)) + 1}번째 학생)")
print(f"최저: {min(scores)}점 ({scores.index(min(scores)) + 1}번째 학생)")

ranked = sorted(scores, reverse=True)
print(f"상위 3개 점수: {ranked[:3]}")
print(f"원본 순서 유지 확인: {scores}")
```

실행 결과:

```text
점수를 공백으로 구분해 입력: 85 92 78 96 88
입력한 점수: [85, 92, 78, 96, 88]
학생 수: 5명
합계: 439점
평균: 87.8점
최고: 96점 (4번째 학생)
최저: 78점 (3번째 학생)
상위 3개 점수: [96, 92, 88]
원본 순서 유지 확인: [85, 92, 78, 96, 88]
```

`sorted()`를 썼기 때문에 원본 순서가 유지되어 "몇 번째 학생" 정보가 깨지지 않습니다. 여기서 `scores.sort()`를 썼다면 위치 정보가 사라졌을 것입니다.

### 종합 예제 2. 장바구니 관리 프로그램

상품과 가격을 나란한 두 리스트로 관리하며 담기·삭제·합계를 처리합니다.

```python
# 장바구니 관리 프로그램
items = []
prices = []

items.append("사과")
prices.append(1500)
items.append("우유")
prices.append(2800)
items.append("빵")
prices.append(3200)

print("장바구니:", ", ".join(items))
print(f"상품 수: {len(items)}개, 합계: {sum(prices):,}원")

# 우유를 빼기: 위치를 찾아 두 리스트에서 같은 위치를 삭제
index = items.index("우유")
removed = items.pop(index)
prices.pop(index)
print(f"{removed}을(를) 뺐습니다.")
print("장바구니:", ", ".join(items))
print(f"상품 수: {len(items)}개, 합계: {sum(prices):,}원")

# 가장 비싼 상품 찾기
best_index = prices.index(max(prices))
print(f"가장 비싼 상품: {items[best_index]} ({max(prices):,}원)")
```

실행 결과:

```text
장바구니: 사과, 우유, 빵
상품 수: 3개, 합계: 7,500원
우유을(를) 뺐습니다.
장바구니: 사과, 빵
상품 수: 2개, 합계: 4,700원
가장 비싼 상품: 빵 (3,200원)
```

두 리스트를 나란히 관리할 때는 **같은 인덱스끼리 짝**이라는 약속을 지켜야 합니다. 한쪽만 지우면 짝이 어긋납니다. 이 불편함은 7장 딕셔너리와 13장 클래스를 배우면 해소됩니다.

## 실습 문제

각 문제를 코드로 작성해 실행해 보세요. 입력이 필요한 문제는 안내 문구(프롬프트)를 붙이세요.

### 기본 실습

**문제 1.** 과일 이름 4개를 담은 리스트를 만들고, 전체 리스트와 첫 번째·마지막 과일을 출력하세요.

**문제 2.** 점수 리스트 `[70, 85, 90, 65, 100]`에서 두 번째 점수를 88로 바꾸고, 전체 리스트와 길이를 출력하세요.

**문제 3.** 빈 리스트 `cart`를 만들어 상품 3개를 하나씩 `append()`로 담고, 리스트와 상품 수를 출력하세요.

**문제 4.** 숫자 리스트 `[5, 2, 8, 1, 9]`의 합계, 평균(소수점 1자리), 최댓값, 최솟값을 출력하세요.

**문제 5.** 이름 리스트 `["김철수", "이영희", "박민준"]`을 오름차순으로 정렬해 출력하되, 원본 리스트도 함께 출력해 바뀌지 않았음을 확인하세요.

**문제 6.** 색상 리스트 `["빨강", "파랑", "초록", "파랑"]`에서 `"파랑"`의 개수와 처음 등장하는 위치를 출력하세요.

**문제 7.** 문장 `"오늘은 파이썬 리스트를 배운다"`를 단어 리스트로 나누고, 단어 수와 첫 단어·마지막 단어를 출력하세요.

### 응용 실습

**문제 8.** 점수들을 공백으로 구분해 한 줄로 입력받아 리스트로 만들고, 평균과 최고 점수, 최고 점수가 몇 번째 학생인지 출력하세요.

**문제 9.** 할 일 리스트 `["숙제", "운동", "독서"]`에서 맨 앞 일을 꺼내 "완료: ..."로 출력하고, 새 할 일 `"장보기"`를 맨 앞에 끼워 넣은 뒤 남은 목록을 `", "`로 이어 붙여 출력하세요.

**문제 10.** 숫자 리스트 `[45, 12, 78, 33, 90, 56]`을 내림차순으로 정렬한 새 리스트를 만들고, 상위 3개와 하위 2개(낮은 순)를 출력하세요. 원본은 바뀌지 않아야 합니다.

### 도전 실습

**문제 11.** 이름 리스트와 점수 리스트가 다음과 같이 주어졌습니다. 최고 점수 학생의 이름과 점수, 전체 평균을 출력하세요.

```python
names = ["김철수", "이영희", "박민준", "최지우", "정수아"]
scores = [85, 92, 78, 96, 88]
```

**문제 12.** 다음 코드에는 문제 3개가 있습니다. 무엇이 문제인지 찾고, 고친 코드를 작성하세요.

```python
# 오류 예제: 아래 코드에서 문제 3개를 찾으세요
scores = [85, 92, 78, 96]
backup = scores
scores = scores.sort()
print("정렬 결과:", scores)
print("백업:", backup)
print("마지막 점수:", backup[4])
```

## 장 정리

- 리스트는 대괄호 `[]`에 값들을 순서대로 담는 자료형이며, 요소의 자료형은 무엇이든 될 수 있지만 보통 같은 종류를 모읍니다.
- 인덱스는 0부터 시작하고, 음수 인덱스는 뒤에서 셉니다. 마지막 인덱스는 `len(리스트) - 1`입니다.
- 슬라이싱 `리스트[시작:끝]`은 끝 바로 앞까지 잘라 새 리스트를 만들며, 범위를 벗어나도 오류가 나지 않습니다.
- 리스트는 변경 가능해서 요소를 직접 바꿀 수 있습니다. 문자열과의 결정적인 차이입니다.
- 추가는 `append()`(하나), `extend()`(여러 개), `insert()`(위치 지정), 삭제는 `remove()`(값), `pop()`(위치, 값 반환), `del`(위치·구간), `clear()`(전부)입니다.
- 찾기·통계는 `in`, `index()`, `count()`, `sum()`, `min()`, `max()`를 씁니다.
- `sort()`는 원본을 바꾸고, `sorted()`는 정렬된 새 리스트를 돌려줍니다. `reverse=True`면 내림차순입니다.
- `b = a`는 복사가 아니라 별칭입니다. 독립 복사본은 `a.copy()`나 `a[:]`로 만듭니다.
- `split()`은 문자열을 리스트로, `join()`은 문자열 리스트를 문자열로 바꿉니다. 입력은 `list(map(int, input().split()))` 패턴으로 받습니다.

## 자기 점검 체크리스트

- [ ] 빈 리스트와 요소가 있는 리스트를 만들 수 있다.
- [ ] 인덱스와 음수 인덱스로 요소를 꺼낼 수 있다.
- [ ] 슬라이싱으로 앞부분·뒷부분·뒤집힌 리스트를 만들 수 있다.
- [ ] `append()`와 `extend()`의 차이를 설명할 수 있다.
- [ ] `remove()`, `pop()`, `del` 중 상황에 맞는 삭제를 고를 수 있다.
- [ ] `sort()`와 `sorted()`의 차이를 설명할 수 있다.
- [ ] `b = a` 후 `b`를 바꾸면 `a`도 바뀌는 이유를 설명할 수 있다.
- [ ] 입력받은 숫자들을 리스트로 만들어 평균을 구할 수 있다.

## 실습 정답과 해설

> 학생 배포 시 이 부분은 제외하세요.

### 문제 1

```python
fruits = ["사과", "바나나", "포도", "딸기"]
print(fruits)
print(fruits[0], fruits[-1])
```

### 문제 2

```python
scores = [70, 85, 90, 65, 100]
scores[1] = 88
print(scores)
print(len(scores))
```

해설: 두 번째 요소의 인덱스는 1입니다.

### 문제 3

```python
cart = []
cart.append("사과")
cart.append("우유")
cart.append("빵")
print(cart)
print(len(cart))
```

### 문제 4

```python
numbers = [5, 2, 8, 1, 9]
print(f"합계: {sum(numbers)}")
print(f"평균: {sum(numbers) / len(numbers):.1f}")
print(f"최댓값: {max(numbers)}, 최솟값: {min(numbers)}")
```

### 문제 5

```python
names = ["김철수", "이영희", "박민준"]
print(sorted(names))
print(names)
```

해설: 원본을 지키려면 `sort()`가 아니라 `sorted()`를 써야 합니다.

### 문제 6

```python
colors = ["빨강", "파랑", "초록", "파랑"]
print(colors.count("파랑"))
print(colors.index("파랑"))
```

### 문제 7

```python
words = "오늘은 파이썬 리스트를 배운다".split()
print(len(words))
print(words[0], words[-1])
```

### 문제 8

```python
scores = list(map(int, input("점수 입력: ").split()))
print(f"평균: {sum(scores) / len(scores):.1f}점")
print(f"최고: {max(scores)}점 ({scores.index(max(scores)) + 1}번째 학생)")
```

### 문제 9

```python
todos = ["숙제", "운동", "독서"]
done = todos.pop(0)
print(f"완료: {done}")
todos.insert(0, "장보기")
print(", ".join(todos))
```

### 문제 10

```python
numbers = [45, 12, 78, 33, 90, 56]
ranked = sorted(numbers, reverse=True)
print("상위 3개:", ranked[:3])
print("하위 2개:", sorted(numbers)[:2])
print("원본:", numbers)
```

해설: 하위 2개는 오름차순 정렬 후 앞에서 자르면 낮은 순으로 나옵니다.

### 문제 11

```python
names = ["김철수", "이영희", "박민준", "최지우", "정수아"]
scores = [85, 92, 78, 96, 88]
best_index = scores.index(max(scores))
print(f"최고: {names[best_index]} ({max(scores)}점)")
print(f"평균: {sum(scores) / len(scores):.1f}점")
```

해설: 두 리스트의 같은 인덱스가 같은 학생이라는 약속을 이용합니다.

### 문제 12

문제 3개는 다음과 같습니다.

1. `backup = scores`는 복사가 아니라 별칭이라, 원본을 바꾸면 백업도 함께 바뀝니다. `scores.copy()`를 써야 합니다.
2. `scores = scores.sort()`에서 `sort()`는 돌려주는 값이 없어 `scores`가 `None`이 됩니다. 대입 없이 `scores.sort()`만 호출해야 합니다.
3. 요소가 4개인데 `backup[4]`를 꺼내려 해 `IndexError`가 발생합니다. 마지막 요소는 `backup[-1]`입니다.

고친 코드:

```python
scores = [85, 92, 78, 96]
backup = scores.copy()
scores.sort()
print("정렬 결과:", scores)
print("백업:", backup)
print("마지막 점수:", backup[-1])
```
