# 4장. 문자열 다루기

> 프로그램이 다루는 데이터의 절반은 글자입니다. 이름, 이메일, 전화번호, 파일명, 게시글 제목까지 모두 문자열(`str`)입니다. 1장에서 문자열을 출력하는 법을, 2장에서 문자열이 자료형의 하나라는 것을, 3장에서 문자열에 `+`와 `*`를 쓸 수 있다는 맛보기를 배웠습니다. 이번 장에서는 문자열을 **자르고, 찾고, 바꾸고, 다듬는** 본격적인 기술을 배웁니다. 여기서 배우는 인덱싱·슬라이싱·메서드는 6장 리스트에서도 그대로 이어지고, 5장의 입력 처리와 12장의 파일 입출력에서도 매일 쓰입니다.

- **강의 시간:** 1주 4시간 (50분 수업 + 10분 휴식 × 4교시 기준)
- **기준 버전:** Python 3.10 이상
- **준비물:** Python이 설치된 컴퓨터, 코드 편집기(VS Code 권장)
- **선수 지식:** 1장. 파이썬 시작하기 (따옴표, 이스케이프 문자), 2장. 변수와 자료형 (`str`, `len()`), 3장. 숫자와 연산자 (비교·논리 연산)

## 학습 목표

이 장을 마치면 다음을 할 수 있습니다.

1. 따옴표 종류를 상황에 맞게 골라 문자열을 만들고, 이스케이프 문자를 활용할 수 있다.
2. `+`와 `*`로 문자열을 연결·반복하고, 숫자와 섞을 때 `str()` 변환이 필요함을 설명할 수 있다.
3. 인덱싱으로 원하는 위치의 글자 하나를 꺼낼 수 있다. 음수 인덱스도 사용할 수 있다.
4. 슬라이싱으로 문자열의 일부를 잘라 낼 수 있다. 간격(step)과 뒤집기도 사용할 수 있다.
5. 문자열이 불변(immutable)임을 이해하고, 메서드의 결과를 다시 저장해야 하는 이유를 설명할 수 있다.
6. `upper()`·`lower()`·`strip()` 등 대소문자와 공백을 다듬는 메서드를 사용할 수 있다.
7. `find()`·`count()`·`in`·`startswith()`로 문자열 안에서 찾고 검사할 수 있다.
8. `replace()`·`split()`·`join()`으로 문자열을 바꾸고, 나누고, 다시 합칠 수 있다.
9. 이메일 분리, 전화번호 마스킹 같은 실전 문자열 가공을 스스로 작성할 수 있다.

## 4시간 강의 흐름

| 교시 | 내용 | 핵심 활동 |
|---|---|---|
| 1교시 | 4.1 문자열 만들기 복습, 4.2 연결과 반복, 4.3 인덱싱 | 이름·학번에서 글자 꺼내기 |
| 2교시 | 4.4 슬라이싱, 4.5 문자열은 바꿀 수 없다 | 날짜·전화번호 문자열 잘라 내기 |
| 3교시 | 4.6 대소문자·공백 정리, 4.7 찾기와 세기, 4.8 바꾸기·나누기·합치기 | 이메일 주소 분리하기 |
| 4교시 | 4.9 검사 메서드, 4.10 정렬과 채우기, 4.11 실전 패턴, 4.12 흔한 오류, 종합 예제·실습 | 회원 정보 카드 완성 |

> **강의 운영 팁:** 이 장은 "예측 → 실행 → 확인"이 특히 잘 통합니다. `word[1:3]`, `word[-1]`, `word[::-1]`처럼 결과를 먼저 손들게 한 뒤 실행하세요. 인덱스가 0부터 시작한다는 점과 슬라이싱 끝 번호가 포함되지 않는다는 점, 이 두 가지에서 학생들이 가장 많이 헷갈립니다. 칠판에 글자 아래 번호를 적어 두고 계속 참조하게 하면 좋습니다.

---

## 4.1 문자열 만들기 복습

### 따옴표 고르기

문자열은 작은따옴표(`'...'`)나 큰따옴표(`"..."`)로 감쌉니다. 둘 다 같은 문자열이 되므로, **문자열 안에 들어 있는 따옴표와 반대쪽**을 고르면 이스케이프 없이 편하게 쓸 수 있습니다.

```python
print('안녕하세요')
print("안녕하세요")
print("그는 '파이썬이 최고야'라고 말했다")   # 안에 작은따옴표
print('그녀는 "네, 맞아요"라고 답했다')       # 안에 큰따옴표
print("It's a beautiful day")               # 아포스트로피가 있어 큰따옴표 사용
```

실행 결과:

```text
안녕하세요
안녕하세요
그는 '파이썬이 최고야'라고 말했다
그녀는 "네, 맞아요"라고 답했다
It's a beautiful day
```

한 프로젝트 안에서는 따옴표 스타일을 하나로 통일하는 것이 좋습니다. 이 강의 자료는 큰따옴표를 기본으로 씁니다.

### 이스케이프 문자 복습

1장에서 배운 이스케이프 문자를 다시 확인합니다. 역슬래시(`\`) 뒤에 오는 글자가 특별한 뜻을 가집니다.

| 표기 | 뜻 |
|---|---|
| `\n` | 줄바꿈 |
| `\t` | 탭 (넓은 공백) |
| `\\` | 역슬래시 자체 |
| `\"` | 큰따옴표 자체 |
| `\'` | 작은따옴표 자체 |

```python
print("첫째 줄\n둘째 줄")
print("이름\t점수")
print("김철수\t90")
print("경로: C:\\Users\\student")
print("그는 \"안녕\"이라고 말했다")
```

실행 결과:

```text
첫째 줄
둘째 줄
이름	점수
김철수	90
경로: C:\Users\student
그는 "안녕"이라고 말했다
```

### 여러 줄 문자열

따옴표 세 개(`"""..."""` 또는 `'''...'''`)를 쓰면 줄바꿈을 그대로 담은 문자열을 만들 수 있습니다.

```python
notice = """[공지]
내일 수업은 휴강입니다.
과제는 금요일까지 제출하세요."""
print(notice)
```

실행 결과:

```text
[공지]
내일 수업은 휴강입니다.
과제는 금요일까지 제출하세요.
```

여러 줄 문자열 안의 줄바꿈은 `\n`과 같은 역할을 합니다. 즉 위 문자열은 `"[공지]\n내일 수업은 휴강입니다.\n과제는 금요일까지 제출하세요."`와 같습니다.

### 원시 문자열 맛보기: `r"..."`

파일 경로처럼 역슬래시가 많이 들어가는 문자열은 앞에 `r`을 붙이면 이스케이프 처리를 하지 않습니다. `r`은 raw(날것 그대로)의 약자입니다.

```python
print("C:\new")     # \n 이 줄바꿈으로 해석됨!
print(r"C:\new")    # r을 붙이면 그대로 출력
```

실행 결과:

```text
C:
ew
C:\new
```

첫 줄은 `\n`이 줄바꿈으로 해석되어 경로가 깨졌습니다. 윈도우 경로를 문자열로 적을 때는 `r"..."`를 쓰거나 역슬래시를 두 번(`\\`) 쓰세요. 단, 원시 문자열은 역슬래시로 끝날 수 없습니다.

### 빈 문자열과 길이

아무 글자도 없는 문자열 `""`을 **빈 문자열**이라고 합니다. 2장에서 본 것처럼 `len()`으로 글자 수를 셀 수 있고, 한글도 한 글자로 셉니다.

```python
empty = ""
print(len(empty))          # 빈 문자열의 길이
print(len("Python"))       # 영문 6글자
print(len("파이썬"))        # 한글도 글자 수 그대로
print(len("Hello World"))  # 공백도 한 글자
print(len("안녕\n하세요"))   # \n 도 한 글자
```

실행 결과:

```text
0
6
3
11
6
```

공백과 줄바꿈도 엄연한 한 글자라는 점을 기억하세요. 길이를 셀 때 학생들이 가장 자주 놓치는 부분입니다.

## 4.2 문자열 연결과 반복: `+`와 `*`

### `+`로 이어 붙이기

3장에서 맛본 것처럼 `+`는 문자열끼리 이어 붙입니다. 변수에 담긴 문자열도 마찬가지입니다.

```python
first = "홍"
last = "길동"
full_name = first + last
print(full_name)
print("안녕하세요, " + full_name + "님!")
print("2026" + "-" + "12" + "-" + "15")
```

실행 결과:

```text
홍길동
안녕하세요, 홍길동님!
2026-12-15
```

이어 붙일 때 공백이나 구분 문자를 직접 넣어야 합니다. `"안녕" + "하세요"`와 `"안녕" + " " + "하세요"`는 다른 문자열입니다.

### 숫자와 섞을 때: `str()` 변환

문자열과 숫자는 `+`로 바로 더할 수 없습니다. 숫자를 `str()`로 문자열로 바꾼 뒤 이어 붙이세요.

```python
age = 20
print("나이: " + str(age) + "세")

score = 95.5
print("점수: " + str(score) + "점")
```

실행 결과:

```text
나이: 20세
점수: 95.5점
```

```python
# 오류 예제: 실행하면 TypeError 발생
age = 20
print("나이: " + age + "세")   # 문자열 + 숫자라서 오류
```

쉼표로 나눠 출력하는 `print("나이:", age, "세")`도 방법이지만, 이어 붙인 결과를 변수에 저장하거나 다른 곳에 써야 할 때는 `str()` 변환이 필요합니다. 5장에서 배울 f-string을 쓰면 이 변환을 훨씬 편하게 할 수 있습니다.

### `*`로 반복하기

문자열에 정수를 곱하면 그만큼 반복됩니다. 구분선이나 패턴을 만들 때 유용합니다.

```python
print("파이썬!" * 3)
print("=" * 30)
print("-" * 10 + "공지" + "-" * 10)
print("[" + "ab" * 0 + "]")    # 0번 반복하면 빈 문자열
print("[" + "ab" * -2 + "]")   # 음수도 빈 문자열 (오류 아님)
```

실행 결과:

```text
파이썬!파이썬!파이썬!
==============================
----------공지----------
[]
[]
```

`+`와 `*`를 함께 쓰면 3장에서 배운 우선순위대로 `*`가 먼저 계산됩니다.

```python
print("ab" + "cd" * 2)     # cd를 먼저 반복
print(("ab" + "cd") * 2)   # 괄호로 묶으면 전체 반복
```

실행 결과:

```text
abcdcd
abcdabcd
```

### 복합 대입으로 쌓기: `+=`와 `*=`

문자열에도 복합 대입 연산자를 쓸 수 있습니다. 특히 `+=`로 조금씩 이어 붙이는 **누적 패턴**은 앞으로 자주 등장합니다.

```python
message = "안녕"
message += "하세요"
message += "!"
print(message)

line = "*"
line *= 5
print(line)

# 누적 패턴: 조각을 하나씩 쌓아 문장 만들기
sentence = ""
sentence += "오늘은 "
sentence += "파이썬 "
sentence += "수업입니다."
print(sentence)
```

실행 결과:

```text
안녕하세요!
*****
오늘은 파이썬 수업입니다.
```

### 문자열에 쓸 수 없는 연산

문자열에 쓸 수 있는 산술 연산자는 `+`(연결)와 `*`(반복)뿐입니다. `-`, `/`, `//`, `%`, `**`는 모두 오류입니다.

```python
# 오류 예제: 실행하면 TypeError 발생
print("Python" - "P")   # 문자열끼리 빼기는 불가능
```

특정 글자를 지우고 싶을 때는 뒤에서 배울 `replace()`를 사용합니다.

## 4.3 인덱싱: 글자 하나 꺼내기

### 인덱스는 0부터 시작한다

문자열의 각 글자에는 **인덱스(index)**라는 번호가 붙어 있습니다. 첫 글자가 0번이라는 점이 핵심입니다.

```text
문자열:  P  y  t  h  o  n
인덱스:  0  1  2  3  4  5
```

대괄호 `[]` 안에 인덱스를 적으면 그 위치의 글자 하나를 꺼낼 수 있습니다. 이것을 **인덱싱(indexing)**이라고 합니다.

```python
word = "Python"
print(word[0])   # 첫 글자
print(word[1])
print(word[2])
print(word[5])   # 마지막 글자
```

실행 결과:

```text
P
y
t
n
```

길이가 6인 문자열의 인덱스는 0부터 5까지입니다. **마지막 인덱스는 항상 `len(문자열) - 1`**입니다.

### 음수 인덱스: 뒤에서부터 세기

음수 인덱스는 뒤에서부터 셉니다. `-1`이 마지막 글자, `-2`가 끝에서 두 번째 글자입니다.

```text
문자열:     P   y   t   h   o   n
양수 인덱스: 0   1   2   3   4   5
음수 인덱스: -6  -5  -4  -3  -2  -1
```

```python
word = "Python"
print(word[-1])   # 마지막 글자
print(word[-2])   # 끝에서 두 번째
print(word[-6])   # 첫 글자 (word[0]과 같음)
```

실행 결과:

```text
n
o
P
```

길이를 몰라도 마지막 글자를 `word[-1]`로 바로 꺼낼 수 있어 실전에서 매우 자주 씁니다.

### 인덱스에 식 쓰기

대괄호 안에는 숫자뿐 아니라 변수나 식도 넣을 수 있습니다.

```python
word = "Python"
i = 2
print(word[i])              # 변수 사용
print(word[i + 1])          # 식 사용
print(word[len(word) - 1])  # 마지막 글자 (word[-1]과 같음)

name = "홍길동"
print(name[0])              # 성
print(name[1] + name[2])    # 이름 부분만 이어 붙이기
```

실행 결과:

```text
t
h
n
홍
길동
```

### 범위 밖 인덱스: `IndexError`

존재하지 않는 인덱스를 꺼내려 하면 `IndexError`가 발생합니다.

```python
# 오류 예제: 실행하면 IndexError 발생
word = "Python"     # 인덱스는 0~5
print(word[6])      # 6번 글자는 없음
```

음수 쪽도 마찬가지입니다. `word[-7]`도 오류입니다. 인덱싱 전에 길이를 확인하거나, 음수 인덱스로 뒤에서 접근하는 습관을 들이세요.

### 인덱싱 실전 예

```python
student_id = "20261234"      # 학번: 입학 연도 4자리 + 번호 4자리
print("입학 연도 첫 자리:", student_id[0])
print("마지막 자리:", student_id[-1])

phone = "010-1234-5678"
print("첫 자리:", phone[0])
print("구분 문자:", phone[3])    # 하이픈도 한 글자

filename = "report.pdf"
print("확장자 마지막 글자:", filename[-1])
```

실행 결과:

```text
입학 연도 첫 자리: 2
마지막 자리: 4
첫 자리: 0
구분 문자: -
확장자 마지막 글자: f
```

하이픈, 점, 공백 같은 문자도 모두 인덱스를 가진 한 글자입니다.

## 4.4 슬라이싱: 일부 잘라 내기

### 기본 형태: `[시작:끝]`

인덱싱이 글자 하나를 꺼낸다면, **슬라이싱(slicing)**은 연속된 구간을 잘라 냅니다. `[시작:끝]`에서 **끝 번호의 글자는 포함되지 않습니다.** 시작부터 끝 직전까지입니다.

```python
word = "Python"
print(word[0:3])   # 0, 1, 2번 글자 (3번 제외)
print(word[1:4])   # 1, 2, 3번 글자
print(word[2:5])   # 2, 3, 4번 글자
print(word[0:6])   # 전체
```

실행 결과:

```text
Pyt
yth
tho
Python
```

잘라 낸 글자 수는 `끝 - 시작`입니다. `word[0:3]`은 3 - 0 = 3글자입니다. 끝을 제외하는 방식은 처음엔 어색하지만, 길이를 계산하기 쉽다는 장점이 있어 파이썬 곳곳에서 쓰입니다.

### 시작과 끝 생략하기

시작을 생략하면 처음부터, 끝을 생략하면 끝까지 잘라 냅니다. 둘 다 생략하면 전체 복사본입니다.

```python
word = "Python"
print(word[:3])    # 처음부터 2번까지
print(word[3:])    # 3번부터 끝까지
print(word[:])     # 전체
print(word[1:])    # 첫 글자만 빼고
```

실행 결과:

```text
Pyt
hon
Python
ython
```

### 음수 인덱스로 자르기

슬라이싱에도 음수 인덱스를 쓸 수 있습니다. 끝부분을 잘라 낼 때 특히 편리합니다.

```python
word = "Python"
print(word[-3:])    # 뒤에서 3글자
print(word[:-1])    # 마지막 글자만 빼고
print(word[-4:-1])  # 뒤에서 4번째부터 마지막 직전까지
```

실행 결과:

```text
hon
Pytho
tho
```

`word[:-1]`처럼 "마지막 하나만 빼기"는 파일 확장자를 떼거나 문장 끝 마침표를 지울 때 자주 쓰는 패턴입니다.

### 간격(step) 지정하기: `[시작:끝:간격]`

세 번째 자리에 간격을 적으면 그만큼 건너뛰며 글자를 고릅니다.

```python
digits = "0123456789"
print(digits[::2])     # 처음부터 2칸씩: 짝수 위치
print(digits[1::2])    # 1번부터 2칸씩: 홀수 위치
print(digits[::3])     # 3칸씩
print(digits[2:8:2])   # 구간 안에서 2칸씩
```

실행 결과:

```text
02468
13579
0369
246
```

### 거꾸로 뒤집기: `[::-1]`

간격에 `-1`을 주면 뒤에서부터 한 글자씩 고르므로 문자열이 거꾸로 뒤집힙니다.

```python
word = "Python"
print(word[::-1])
print("안녕하세요"[::-1])
print("12345"[::-2])   # 뒤에서부터 2칸씩
```

실행 결과:

```text
nohtyP
요세하녕안
531
```

`[::-1]`은 문자열 뒤집기의 표준 관용구이니 통째로 외워 두세요.

### 슬라이싱은 범위를 벗어나도 오류가 아니다

인덱싱과 달리 슬라이싱은 범위를 벗어나도 오류 없이 가능한 만큼만 잘라 냅니다.

```python
word = "Python"
print(word[0:100])    # 끝까지만 잘라 냄
print(word[100:200])  # 빈 문자열
print(word[3:3])      # 시작과 끝이 같으면 빈 문자열
print(word[4:2])      # 시작이 끝보다 뒤면 빈 문자열
```

실행 결과:

```text
Python
```

빈 문자열이 출력되어 빈 줄이 보입니다. 오류가 나지 않는다는 점은 편리하지만, 반대로 실수를 조용히 지나칠 수 있으니 결과가 비어 있으면 범위를 의심하세요.

### 슬라이싱 실전 예

형식이 고정된 문자열은 슬라이싱으로 부분을 꺼내기 좋습니다.

```python
date = "20261215"            # YYYYMMDD 형식
year = date[0:4]
month = date[4:6]
day = date[6:8]
print(year + "년 " + month + "월 " + day + "일")

student_id = "20261234"
print("입학 연도:", student_id[:4])
print("개인 번호:", student_id[4:])

phone = "01012345678"
print(phone[:3] + "-" + phone[3:7] + "-" + phone[7:])
```

실행 결과:

```text
2026년 12월 15일
입학 연도: 2026
개인 번호: 1234
010-1234-5678
```

단, 슬라이싱은 자릿수가 고정되어 있을 때만 안전합니다. 길이가 달라질 수 있는 데이터는 뒤에서 배울 `split()` 같은 메서드로 나누는 편이 좋습니다.

## 4.5 문자열은 바꿀 수 없다: 불변성

### 글자를 직접 바꾸려 하면 오류

문자열은 한 번 만들면 그 안의 글자를 직접 바꿀 수 없습니다. 이런 성질을 **불변(immutable)**이라고 합니다.

```python
# 오류 예제: 실행하면 TypeError 발생
word = "Python"
word[0] = "J"      # 문자열의 글자는 직접 바꿀 수 없음
```

### 새 문자열을 만들어 다시 저장하기

글자를 바꾸고 싶으면 슬라이싱과 연결로 **새 문자열을 만들어 같은 변수에 다시 저장**합니다.

```python
word = "Python"
word = "J" + word[1:]    # 새 문자열 "Jython"을 만들어 재대입
print(word)

text = "안녕하세오"
text = text[:4] + "요"   # 마지막 글자 교체
print(text)
```

실행 결과:

```text
Jython
안녕하세요
```

### 메서드는 원본을 바꾸지 않는다

뒤에서 배울 모든 문자열 메서드도 같은 원리입니다. 메서드는 원본을 건드리지 않고 **새 문자열을 돌려주므로**, 결과를 변수에 다시 저장하지 않으면 아무 일도 일어나지 않습니다.

```python
name = "python"
name.upper()          # 결과를 버림: name은 그대로
print(name)

name = name.upper()   # 결과를 다시 저장해야 바뀜
print(name)
```

실행 결과:

```text
python
PYTHON
```

이 실수는 이 장에서 가장 흔한 실수입니다. "메서드를 썼는데 안 바뀌어요"라는 질문의 답은 거의 항상 이것입니다.

## 4.6 대소문자와 공백 다듬기

문자열 뒤에 점(`.`)을 찍고 호출하는 함수를 **메서드(method)**라고 합니다. 문자열 메서드는 문자열이 스스로 가진 도구라고 생각하면 됩니다.

### 대소문자 변환: `upper()`, `lower()`

```python
text = "Hello Python"
print(text.upper())   # 모두 대문자
print(text.lower())   # 모두 소문자
print(text)           # 원본은 그대로
```

실행 결과:

```text
HELLO PYTHON
hello python
Hello Python
```

한글에는 대소문자가 없어 그대로 유지되고, 영문 부분만 바뀝니다.

```python
print("파이썬 Python".upper())
print("파이썬 Python".lower())
```

실행 결과:

```text
파이썬 PYTHON
파이썬 python
```

### 첫 글자만 대문자로: `capitalize()`, `title()`

```python
print("hello python world".capitalize())  # 문장 첫 글자만 대문자
print("hello python world".title())       # 단어마다 첫 글자 대문자
print("hELLO".capitalize())               # 나머지는 소문자로 정리됨
print("Hello".swapcase())                 # 대소문자 뒤집기
```

실행 결과:

```text
Hello python world
Hello Python World
Hello
hELLO
```

`title()`은 아포스트로피 뒤 글자도 대문자로 만드는 버릇이 있습니다.

```python
print("don't give up".title())   # Don'T 가 됨에 주의
```

실행 결과:

```text
Don'T Give Up
```

### 대소문자를 무시하고 비교하기

3장에서 본 것처럼 `"Python" == "python"`은 `False`입니다. 대소문자를 무시하려면 양쪽을 모두 `lower()`(또는 `upper()`)로 통일한 뒤 비교합니다.

```python
answer = "Python"
print(answer == "python")            # 대소문자가 달라 False
print(answer.lower() == "python")    # 통일 후 비교하면 True

user_input = "YES"
print(user_input.lower() == "yes")
```

실행 결과:

```text
False
True
True
```

사용자 입력이나 검색어를 비교할 때 꼭 필요한 패턴입니다.

### 공백 제거: `strip()`, `lstrip()`, `rstrip()`

사용자가 입력한 값이나 파일에서 읽은 값에는 앞뒤 공백이 붙어 있는 경우가 많습니다. `strip()`은 양쪽 끝의 공백(스페이스, 탭, 줄바꿈)을 제거합니다.

```python
text = "  Hello Python  "
print("[" + text + "]")
print("[" + text.strip() + "]")    # 양쪽 제거
print("[" + text.lstrip() + "]")   # 왼쪽만 제거
print("[" + text.rstrip() + "]")   # 오른쪽만 제거
```

실행 결과:

```text
[  Hello Python  ]
[Hello Python]
[Hello Python  ]
[  Hello Python]
```

가운데 공백은 건드리지 않습니다. 파일에서 한 줄을 읽으면 끝에 줄바꿈(`\n`)이 붙어 있는데, `strip()`으로 제거하는 것이 12장 파일 입출력의 기본 패턴입니다.

```python
line = "홍길동\n"
print("[" + line.strip() + "]")
```

실행 결과:

```text
[홍길동]
```

### 특정 문자 제거하기

`strip()`에 문자열을 주면, 그 안에 든 글자들을 양쪽 끝에서 반복해서 제거합니다. "접두사 제거"가 아니라 "글자 집합 제거"라는 점에 주의하세요.

```python
print("###공지사항###".strip("#"))
print("...안녕하세요...".strip("."))
print("banana".strip("an"))    # 양쪽 끝의 a, n을 계속 제거해 "b"만 남음
```

실행 결과:

```text
공지사항
안녕하세요
b
```

### 접두사·접미사 제거: `removeprefix()`, `removesuffix()`

정해진 덩어리를 정확히 떼어 내고 싶으면 Python 3.9부터 쓸 수 있는 이 메서드들이 안전합니다.

```python
url = "www.example.com"
print(url.removeprefix("www."))
print("report.pdf".removesuffix(".pdf"))
print("report.pdf".removeprefix("www."))   # 없으면 그대로
```

실행 결과:

```text
example.com
report
report.pdf
```

### 메서드 이어 쓰기(체이닝)

메서드가 돌려준 새 문자열에 다시 메서드를 붙여 한 줄로 처리할 수 있습니다. 이것을 **메서드 체이닝**이라고 합니다.

```python
raw = "  Hello Python  "
clean = raw.strip().lower()
print(clean)

name = "  hONG gIL-dONG  "
print(name.strip().title())
```

실행 결과:

```text
hello python
Hong Gil-Dong
```

왼쪽부터 순서대로 적용됩니다. 너무 길게 이어 쓰면 읽기 어려워지므로, 2~3개까지가 적당합니다.

## 4.7 찾기와 세기

### 포함 여부: `in`과 `not in`

부분 문자열이 들어 있는지 확인할 때는 `in` 연산자를 씁니다. 결과는 `True`/`False`입니다.

```python
text = "Python is fun"
print("Python" in text)
print("Java" in text)
print("Java" not in text)
print("py" in text)      # 대소문자를 구분하므로 False
print("" in text)        # 빈 문자열은 항상 포함된 것으로 취급
```

실행 결과:

```text
True
False
True
False
True
```

### 위치 찾기: `find()`와 `rfind()`

`find()`는 부분 문자열이 처음 나타나는 인덱스를 돌려줍니다. 없으면 `-1`을 돌려줍니다.

```python
text = "banana"
print(text.find("na"))    # 처음 나타나는 위치
print(text.rfind("na"))   # 마지막으로 나타나는 위치
print(text.find("b"))
print(text.find("x"))     # 없으면 -1
```

실행 결과:

```text
2
4
0
-1
```

찾은 위치를 슬라이싱과 조합하면 구분 문자를 기준으로 앞뒤를 나눌 수 있습니다.

```python
email = "student@example.com"
at = email.find("@")
print("아이디:", email[:at])
print("도메인:", email[at + 1:])
```

실행 결과:

```text
아이디: student
도메인: example.com
```

### `index()`: 없으면 오류

`index()`는 `find()`와 같지만, 찾지 못하면 `-1` 대신 `ValueError` 오류를 냅니다.

```python
text = "banana"
print(text.index("na"))
```

실행 결과:

```text
2
```

```python
# 오류 예제: 실행하면 ValueError 발생
text = "banana"
print(text.index("x"))   # 없으면 오류
```

반드시 있다고 확신할 때만 `index()`를 쓰고, 없을 수도 있으면 `find()`나 `in`을 쓰세요.

### 개수 세기: `count()`

```python
text = "banana"
print(text.count("a"))
print(text.count("na"))
print(text.count("x"))     # 없으면 0

print("aaaa".count("aa"))  # 겹치지 않게 세므로 2 (겹치면 3)
```

실행 결과:

```text
3
2
0
2
```

`count()`는 겹치는 경우를 세지 않습니다. `"aaaa"`에서 `"aa"`는 0~1번, 2~3번으로 2개로 셉니다.

### 시작·끝 검사: `startswith()`, `endswith()`

```python
filename = "report.pdf"
print(filename.startswith("report"))
print(filename.endswith(".pdf"))
print(filename.endswith(".jpg"))

url = "https://example.com"
print(url.startswith("https://"))
```

실행 결과:

```text
True
True
False
True
```

여러 후보 중 하나로 끝나는지 확인할 때는 튜플(7장)을 줄 수 있습니다.

```python
filename = "photo_01.jpg"
print(filename.endswith((".jpg", ".png", ".gif")))
print(filename.startswith(("img_", "photo_")))
```

실행 결과:

```text
True
True
```

### 어떤 도구를 고를까

| 목적 | 도구 | 없을 때 |
|---|---|---|
| 들어 있는지 여부만 | `in` | `False` |
| 위치가 필요함 | `find()` | `-1` |
| 위치가 필요하고 반드시 있음 | `index()` | 오류 |
| 몇 개인지 | `count()` | `0` |
| 시작·끝 확인 | `startswith()` / `endswith()` | `False` |

### 문자 코드 맛보기: `ord()`와 `chr()`

컴퓨터는 글자를 숫자로 저장합니다. `ord()`는 글자 하나의 코드 번호를, `chr()`은 번호에 해당하는 글자를 돌려줍니다.

```python
print(ord("A"))
print(ord("a"))      # 소문자가 대문자보다 32 큼
print(ord("0"))
print(chr(65))
print(chr(97))
print("A" < "a")     # 코드 번호 순으로 비교되므로 True
```

실행 결과:

```text
65
97
48
A
a
True
```

3장에서 본 문자열 비교가 코드 번호 순이라는 것을 이제 설명할 수 있습니다. 대문자가 소문자보다 앞에 오는 이유입니다.

## 4.8 바꾸기, 나누기, 합치기

### 바꾸기: `replace()`

`replace(찾을것, 바꿀것)`은 해당하는 부분을 모두 바꿉니다.

```python
text = "사과를 먹었다. 사과는 맛있다."
print(text.replace("사과", "배"))
print(text)    # 원본은 그대로

phone = "010-1234-5678"
print(phone.replace("-", ""))     # 빈 문자열로 바꾸면 제거 효과
print(phone.replace("-", " "))
```

실행 결과:

```text
배를 먹었다. 배는 맛있다.
사과를 먹었다. 사과는 맛있다.
01012345678
010 1234 5678
```

세 번째 인자로 바꿀 개수를 제한할 수 있습니다.

```python
print("aaa".replace("a", "b"))       # 모두 교체
print("aaa".replace("a", "b", 2))    # 앞에서 2개만 교체
print("hello".replace("x", "y"))     # 없으면 그대로
```

실행 결과:

```text
bbb
bba
hello
```

### 나누기: `split()`

`split()`은 문자열을 조각내어 **리스트**(6장)로 돌려줍니다. 인자를 주지 않으면 공백(스페이스, 탭, 줄바꿈)을 기준으로 나눕니다.

```python
sentence = "파이썬은 배우기 쉬운 언어입니다"
words = sentence.split()
print(words)
print(len(words))      # 단어 개수
print(words[0])        # 첫 단어 (리스트도 인덱싱 가능)
print(words[-1])       # 마지막 단어
```

실행 결과:

```text
['파이썬은', '배우기', '쉬운', '언어입니다']
4
파이썬은
언어입니다
```

리스트는 6장에서 본격적으로 배우지만, `split()`의 결과에 인덱싱과 `len()`을 쓰는 것까지는 지금 익혀 두세요.

구분 문자를 지정하면 그 문자를 기준으로 나눕니다. 구분 문자 자체는 결과에서 사라집니다.

```python
print("사과,배,포도".split(","))
print("2026-12-15".split("-"))
print("student@example.com".split("@"))
```

실행 결과:

```text
['사과', '배', '포도']
['2026', '12', '15']
['student', 'example.com']
```

### `split()`과 `split(" ")`의 차이

인자 없는 `split()`은 연속된 공백을 하나로 취급하고 앞뒤 공백도 무시합니다. 반면 `split(" ")`는 스페이스 하나하나를 구분자로 취급해 빈 조각이 생길 수 있습니다.

```python
text = "  사과   배  포도  "
print(text.split())       # 공백을 알아서 정리
print(text.split(" "))    # 빈 문자열 조각이 생김
```

실행 결과:

```text
['사과', '배', '포도']
['', '', '사과', '', '', '배', '', '포도', '', '']
```

단어로 나눌 때는 인자 없는 `split()`을 쓰는 것이 안전합니다.

### 나누는 횟수 제한하기

두 번째 인자로 최대 분할 횟수를 지정할 수 있습니다.

```python
print("2026-12-15".split("-", 1))        # 첫 하이픈에서만 나눔
print("이름: 홍길동: 학생".split(":", 1))
```

실행 결과:

```text
['2026', '12-15']
['이름', ' 홍길동: 학생']
```

### 줄 단위로 나누기: `splitlines()`

여러 줄 문자열을 줄 단위 리스트로 나눕니다. 파일 내용을 다룰 때 유용합니다.

```python
text = "첫째 줄\n둘째 줄\n셋째 줄"
lines = text.splitlines()
print(lines)
print(len(lines))
```

실행 결과:

```text
['첫째 줄', '둘째 줄', '셋째 줄']
3
```

### 합치기: `join()`

`join()`은 `split()`의 반대입니다. 구분 문자열이 리스트의 조각들을 이어 붙입니다. **구분자가 앞에 오는** 형태에 주의하세요.

```python
words = ["파이썬", "문자열", "수업"]
print(" ".join(words))
print("-".join(words))
print("".join(words))

print("-".join(["2026", "12", "15"]))
print(", ".join(["사과", "배", "포도"]))
```

실행 결과:

```text
파이썬 문자열 수업
파이썬-문자열-수업
파이썬문자열수업
2026-12-15
사과, 배, 포도
```

`join()`의 조각은 모두 문자열이어야 합니다. 숫자가 섞이면 오류가 나므로 `str()`로 먼저 바꿔야 합니다.

```python
# 오류 예제: 실행하면 TypeError 발생
print("-".join([2026, 12, 15]))   # 숫자는 join 할 수 없음
```

### 공백 정리 패턴: `split()` + `join()`

둘을 조합하면 지저분한 공백을 깔끔하게 정리할 수 있습니다.

```python
messy = "  오늘은   파이썬    수업입니다  "
clean = " ".join(messy.split())
print(clean)
```

실행 결과:

```text
오늘은 파이썬 수업입니다
```

### 한 번만 나누기: `partition()` 맛보기

구분자를 기준으로 앞부분, 구분자, 뒷부분 세 조각으로 나누고 싶을 때는 `partition()`이 편리합니다.

```python
email = "student@example.com"
parts = email.partition("@")
print(parts)
print(parts[0])   # 아이디
print(parts[2])   # 도메인
```

실행 결과:

```text
('student', '@', 'example.com')
student
example.com
```

결과는 튜플(7장)입니다. 구분자가 없으면 뒷부분이 빈 문자열이 됩니다.

## 4.9 검사 메서드: `is`로 시작하는 메서드들

문자열이 어떤 종류의 글자로 이루어졌는지 검사하는 메서드들입니다. 모두 `True`/`False`를 돌려줍니다.

| 메서드 | `True`가 되는 경우 |
|---|---|
| `isdigit()` | 모두 숫자 글자 |
| `isalpha()` | 모두 문자(한글·영문) |
| `isalnum()` | 모두 문자 또는 숫자 |
| `isspace()` | 모두 공백 |
| `islower()` / `isupper()` | 소문자/대문자만 있음 (숫자·기호 무시) |

```python
print("12345".isdigit())
print("12a45".isdigit())
print("3.14".isdigit())     # 소수점이 있어 False
print("파이썬".isalpha())
print("Python3".isalpha())  # 숫자가 섞여 False
print("Python3".isalnum())
print("   ".isspace())
print("hello".islower())
print("HELLO123".isupper()) # 숫자는 무시하고 문자만 검사
```

실행 결과:

```text
True
False
False
True
False
True
True
True
True
```

빈 문자열은 모든 검사에서 `False`입니다.

```python
print("".isdigit())
print("".isalpha())
print("".isspace())
```

실행 결과:

```text
False
False
False
```

### 활용: 숫자로 바꿀 수 있는지 확인

5장에서 배울 `input()`은 항상 문자열을 돌려줍니다. `int()`로 바꾸기 전에 `isdigit()`로 검사하면 오류를 피할 수 있습니다. 조건문(8장)을 배우면 본격적으로 쓰게 됩니다.

```python
age_text = "20"
print(age_text.isdigit())        # 숫자로 바꿀 수 있음
print(int(age_text) + 1)

bad_text = "스무살"
print(bad_text.isdigit())        # 바꿀 수 없음
```

실행 결과:

```text
True
21
False
```

단, `"-5".isdigit()`은 마이너스 기호 때문에 `False`입니다. 음수까지 허용하려면 다른 검사가 필요합니다.

## 4.10 정렬과 채우기

### 너비 맞춰 채우기: `ljust()`, `rjust()`, `center()`

지정한 너비가 되도록 공백(또는 지정한 문자)으로 채웁니다. 표 형태 출력에 유용합니다.

```python
print("[" + "Python".ljust(10) + "]")    # 왼쪽 정렬, 오른쪽 채움
print("[" + "Python".rjust(10) + "]")    # 오른쪽 정렬, 왼쪽 채움
print("[" + "Python".center(10) + "]")   # 가운데 정렬
print("공지".center(10, "-"))            # 채울 문자 지정
print("Python".center(4))                # 이미 더 길면 그대로
```

실행 결과:

```text
[Python    ]
[    Python]
[  Python  ]
----공지----
Python
```

한글은 화면에서 영문 두 글자 너비를 차지하지만, 파이썬은 한 글자로 세어 채웁니다. 그래서 한글과 영문이 섞인 표는 눈으로 볼 때 정렬이 어긋날 수 있습니다.

### 0으로 채우기: `zfill()`

숫자 문자열의 앞을 0으로 채워 자릿수를 맞춥니다. 학번, 날짜, 일련번호 표시에 자주 씁니다.

```python
print("7".zfill(3))
print("42".zfill(5))
print(str(7).zfill(3))     # 숫자는 str()로 바꾼 뒤 사용
print("-7".zfill(4))       # 부호 뒤를 채움
```

실행 결과:

```text
007
00042
007
-007
```

```python
# 번호표 만들기
for_number = 3
print("대기 번호: " + str(for_number).zfill(3) + "번")
print("2026년 " + "5".zfill(2) + "월 " + "9".zfill(2) + "일")
```

실행 결과:

```text
대기 번호: 003번
2026년 05월 09일
```

5장에서 배울 f-string의 서식 지정(`{n:03d}` 등)을 쓰면 정렬과 채우기를 더 편하게 할 수 있습니다. 지금은 메서드로 원리를 익혀 두세요.

## 4.11 실전 문자열 패턴

지금까지 배운 도구를 조합한, 실무에서 그대로 쓰이는 패턴들입니다.

### 패턴 1: 이메일 분리

```python
email = "  Student@Example.COM  "
email = email.strip().lower()     # 공백 제거 + 소문자 통일
parts = email.split("@")
user_id = parts[0]
domain = parts[1]
print("아이디:", user_id)
print("도메인:", domain)
print("학교 메일인가?", domain.endswith(".ac.kr"))
```

실행 결과:

```text
아이디: student
도메인: example.com
학교 메일인가? False
```

### 패턴 2: 전화번호 마스킹

개인정보를 가릴 때는 앞부분과 뒷부분만 남기고 가운데를 `*`로 바꿉니다.

```python
phone = "010-1234-5678"
masked = phone[:3] + "-****-" + phone[-4:]
print(masked)

name = "홍길동"
print(name[0] + "*" * (len(name) - 1))   # 성만 남기고 가리기
```

실행 결과:

```text
010-****-5678
홍**
```

### 패턴 3: 파일명과 확장자 분리

확장자는 마지막 점 뒤에 있으므로 `rfind()`로 마지막 점의 위치를 찾습니다.

```python
filename = "보고서.최종.pdf"
dot = filename.rfind(".")
print("이름:", filename[:dot])
print("확장자:", filename[dot + 1:])
print("PDF인가?", filename.lower().endswith(".pdf"))
```

실행 결과:

```text
이름: 보고서.최종
확장자: pdf
PDF인가? True
```

### 패턴 4: 날짜 문자열 변환

```python
date = "2026-12-15"
parts = date.split("-")
print(parts[0] + "년 " + parts[1] + "월 " + parts[2] + "일")
print("".join(parts))              # 하이픈 제거
print("/".join(parts))             # 다른 구분자로 교체
print(date.replace("-", "."))      # replace로도 가능
```

실행 결과:

```text
2026년 12월 15일
20261215
2026/12/15
2026.12.15
```

### 패턴 5: 단어 수와 글자 수 세기

```python
text = "파이썬은 배우기 쉽고 재미있는 언어입니다"
print("글자 수(공백 포함):", len(text))
print("글자 수(공백 제외):", len(text.replace(" ", "")))
print("단어 수:", len(text.split()))
```

실행 결과:

```text
글자 수(공백 포함): 22
글자 수(공백 제외): 18
단어 수: 5
```

### 패턴 6: 금지어 가리기와 검색

```python
comment = "이 영화는 정말 재미없고 지루했다"
print(comment.replace("재미없고", "***"))
print("재미" in comment)
print(comment.find("지루"))
```

실행 결과:

```text
이 영화는 정말 *** 지루했다
True
14
```

대소문자가 섞인 영문에서 검색할 때는 양쪽을 `lower()`로 통일한 뒤 찾습니다.

```python
title = "Introduction to Python"
keyword = "python"
print(keyword in title)              # 대소문자가 달라 False
print(keyword in title.lower())      # 통일하면 True
```

실행 결과:

```text
False
True
```

## 4.12 흔한 오류 모음

### 오류 1: 범위 밖 인덱스 (`IndexError`)

```python
# 오류 예제: 실행하면 IndexError 발생
word = "Python"
print(word[len(word)])   # len은 6이지만 마지막 인덱스는 5
```

`word[len(word)]`는 고전적인 실수입니다. 마지막 글자는 `word[len(word) - 1]` 또는 `word[-1]`입니다.

### 오류 2: 글자 직접 바꾸기 (`TypeError`)

```python
# 오류 예제: 실행하면 TypeError 발생
word = "Python"
word[0] = "J"
```

문자열은 불변입니다. `"J" + word[1:]`처럼 새 문자열을 만들어 다시 저장하세요.

### 오류 3: 메서드 결과 버리기 (오류 없이 틀림)

```python
text = "  Hello  "
text.strip()        # 결과를 저장하지 않아 아무 변화 없음
print("[" + text + "]")

text = text.strip() # 올바르게 다시 저장
print("[" + text + "]")
```

실행 결과:

```text
[  Hello  ]
[Hello]
```

오류 메시지가 없어 더 찾기 어렵습니다. 메서드를 썼는데 값이 안 바뀌면 이 실수를 먼저 의심하세요.

### 오류 4: 문자열과 숫자 더하기 (`TypeError`)

```python
# 오류 예제: 실행하면 TypeError 발생
score = 90
print("점수: " + score)
```

`str(score)`로 변환하거나 쉼표로 나눠 출력하세요.

### 오류 5: 슬라이싱 끝 번호 착각 (오류 없이 틀림)

```python
word = "Python"
print(word[0:2])   # "Pyt"가 아니라 "Py" (2번 제외)
print(word[0:3])   # 3글자를 원하면 끝을 3으로
```

원하는 글자 수만큼 끝 번호를 크게 잡아야 합니다. "끝은 제외"를 반복해서 확인하세요.

### 오류 6: `find()`의 -1을 인덱스로 사용 (오류 없이 틀림)

```python
email = "student.example.com"   # @가 없음
at = email.find("@")
print(at)              # -1
print(email[:at])      # 마지막 글자만 빠진 이상한 결과
```

실행 결과:

```text
-1
student.example.co
```

`find()` 결과를 슬라이싱에 쓰기 전에 `-1`이 아닌지 확인해야 합니다. 조건문(8장)을 배우면 이 검사를 코드로 쓸 수 있습니다.

### 오류 7: `split()` 결과를 문자열로 착각

```python
# 오류 예제: 실행하면 AttributeError 발생
parts = "사과,배,포도".split(",")
print(parts.upper())   # 리스트에는 upper()가 없음
```

`split()`의 결과는 리스트입니다. 조각 하나를 꺼낸 뒤(`parts[0].upper()`) 메서드를 쓰세요.

### 오류를 고치는 순서

1. 오류 메시지의 마지막 줄에서 오류 종류를 확인합니다.
2. `IndexError`면 문자열 길이와 인덱스 범위를 출력해 확인합니다.
3. `TypeError`면 더하려는 값들의 자료형을 `type()`으로 확인합니다.
4. 오류 없이 결과가 이상하면 메서드 결과를 저장했는지, 슬라이싱 끝 번호가 맞는지 점검합니다.
5. 중간 결과를 `print()`로 찍어 어느 단계에서 값이 틀어지는지 찾습니다.

---

## 종합 예제: 문자열 가공으로 프로그램 완성하기

### 종합 예제 1. 회원 정보 카드 만들기

지저분하게 입력된 회원 정보를 다듬어 카드 형태로 출력하는 프로그램입니다.

```python
# 회원 정보 카드 프로그램

# 입력된 원본 데이터 (공백, 대소문자가 제각각)
raw_name = "  hong gil-dong  "
raw_email = "  Hong.GilDong@Example.COM "
phone = "01012345678"
join_date = "20261215"
member_no = 7

# 이름 정리: 공백 제거 후 단어 첫 글자 대문자
name = raw_name.strip().title()

# 이메일 정리 후 아이디와 도메인 분리
email = raw_email.strip().lower()
email_parts = email.split("@")
user_id = email_parts[0]
domain = email_parts[1]

# 전화번호: 하이픈 넣은 형태와 마스킹 형태
phone_formatted = phone[:3] + "-" + phone[3:7] + "-" + phone[7:]
phone_masked = phone[:3] + "-****-" + phone[-4:]

# 가입일: YYYYMMDD -> YYYY-MM-DD
join_formatted = join_date[:4] + "-" + join_date[4:6] + "-" + join_date[6:]

# 회원 번호: M-0007 형태
member_code = "M-" + str(member_no).zfill(4)

print("=" * 34)
print("회원 정보 카드".center(30))
print("=" * 34)
print("회원 번호:", member_code)
print("이름:", name)
print("아이디:", user_id)
print("도메인:", domain)
print("전화번호:", phone_formatted)
print("전화번호(마스킹):", phone_masked)
print("가입일:", join_formatted)
print("=" * 34)
```

실행 결과:

```text
==================================
           회원 정보 카드           
==================================
회원 번호: M-0007
이름: Hong Gil-Dong
아이디: hong.gildong
도메인: example.com
전화번호: 010-1234-5678
전화번호(마스킹): 010-****-5678
가입일: 2026-12-15
==================================
```

`center(30)`은 한글을 한 글자로 세어 채우므로, 눈으로 보기에는 가운데에서 조금 어긋나 보일 수 있습니다. 4.10절에서 언급한 현상입니다.

### 종합 예제 2. 문장 분석기

문장 하나를 받아 글자 수, 단어 수, 특정 단어 등장 횟수 등을 분석합니다.

```python
# 문장 분석 프로그램

text = "Python is easy. Python is fun. I love Python!"
keyword = "python"

print("원문:", text)
print("글자 수:", len(text))
print("글자 수(공백 제외):", len(text.replace(" ", "")))

words = text.split()
print("단어 수:", len(words))
print("첫 단어:", words[0])
print("마지막 단어:", words[-1])

# 대소문자를 통일해 키워드 등장 횟수 세기
print("키워드 등장 횟수:", text.lower().count(keyword))
print("마침표 개수:", text.count("."))

# 미리보기: 앞 20글자만 보여 주고 말줄임표 붙이기
print("미리보기:", text[:20] + "...")

# 단어 교체
print("교체 결과:", text.replace("Python", "파이썬"))
```

실행 결과:

```text
원문: Python is easy. Python is fun. I love Python!
글자 수: 45
글자 수(공백 제외): 37
단어 수: 9
첫 단어: Python
마지막 단어: Python!
키워드 등장 횟수: 3
마침표 개수: 2
미리보기: Python is easy. Pyth...
교체 결과: 파이썬 is easy. 파이썬 is fun. I love 파이썬!
```

공백 제외 글자 수는 공백 8개를 뺀 37입니다. 키워드를 셀 때 `lower()`로 통일했기 때문에 `Python` 세 개가 모두 잡힙니다.

## 실습 문제

### 기본 실습

**문제 1.** 다음 코드의 출력 결과를 실행 전에 예측하고, 실행해 확인하세요.

```python
word = "Programming"
print(word[0])
print(word[-1])
print(word[0:4])
print(word[4:])
print(word[::-1])
```

**문제 2.** 변수 `name = "김철수"`와 `age = 21`을 이용해 `김철수님은 21세입니다.`를 `+`와 `str()`로 만들어 출력하세요. 구분선 `"*"` 20개도 함께 출력하세요.

**문제 3.** 학번 `student_id = "20261234"`에서 입학 연도와 개인 번호를 슬라이싱으로 꺼내 출력하세요.

**문제 4.** 문자열 `text = "  Hello Python  "`의 앞뒤 공백을 제거하고, 모두 대문자로 바꿔 출력하세요. 메서드 체이닝을 사용하세요.

**문제 5.** 이메일 `email = "student@example.com"`에서 아이디와 도메인을 `split()`으로 분리해 출력하세요.

**문제 6.** 문장 `sentence = "파이썬은 재미있다"`에서 `"재미"`가 들어 있는지 `in`으로, `"파이썬"`이 몇 번 나오는지 `count()`로, `"재미"`의 위치를 `find()`로 출력하세요.

**문제 7.** 전화번호 `phone = "010-9876-5432"`에서 하이픈을 모두 제거한 형태와, 가운데 네 자리를 `****`로 가린 형태를 출력하세요.

### 응용 실습

**문제 8.** 파일명 `filename = "과제_최종본.hwp"`에서 확장자를 제외한 이름과 확장자를 분리해 출력하세요. 점이 여러 개 있어도 동작하도록 `rfind()`를 사용하세요.

**문제 9.** 날짜 문자열 `date = "2026/12/15"`를 `"2026년 12월 15일"` 형태로 바꿔 출력하세요. `split()`과 `join()` 또는 인덱싱을 활용하세요.

**문제 10.** 다음 코드의 출력 결과를 예측하고, 실행해 확인한 뒤 각 줄의 이유를 설명하세요.

```python
text = "banana"
print(text.count("a"))
print(text.find("na"))
print(text.replace("a", "o"))
print(text)
print("na" in text)
```

### 도전 실습

**문제 11.** 지저분한 문장 `messy = "  오늘은   파이썬    문자열을   배웁니다  "`를 공백이 하나씩만 있는 깔끔한 문장으로 정리하고, 단어 수와 첫 단어, 마지막 단어를 출력하세요.

**문제 12.** 다음 코드에는 오류 또는 잘못된 결과가 3개 있습니다. 모두 찾아 고치고, 각 문제의 원인을 쓰세요.

```python
# 오류 예제: 아래 코드에서 문제 3개를 찾으세요
word = "Python"
print(word[6])

name = "  hong  "
name.strip()
print("[" + name + "]")

score = 95
print("점수: " + score)
```

---

## 장 정리

- 문자열은 작은따옴표나 큰따옴표로 감싸고, 여러 줄은 따옴표 세 개를 씁니다. 경로처럼 역슬래시가 많으면 원시 문자열 `r"..."`를 씁니다.
- `+`는 연결, `*`는 반복입니다. 숫자와 이어 붙일 때는 `str()`로 변환합니다.
- 인덱스는 0부터 시작하고, 음수 인덱스는 뒤에서부터 셉니다. 마지막 글자는 `[-1]`입니다.
- 슬라이싱 `[시작:끝]`은 끝 번호를 포함하지 않습니다. 생략하면 처음/끝까지, 간격을 주면 건너뛰며, `[::-1]`은 뒤집기입니다.
- 문자열은 불변입니다. 메서드는 새 문자열을 돌려주므로 결과를 다시 저장해야 합니다.
- `upper()`·`lower()`·`title()`·`capitalize()`로 대소문자를, `strip()` 계열로 앞뒤 공백을 다듬습니다. 대소문자를 무시한 비교는 양쪽을 `lower()`로 통일합니다.
- 찾기는 `in`(여부), `find()`(위치, 없으면 -1), `index()`(위치, 없으면 오류), `count()`(개수), `startswith()`·`endswith()`(시작·끝)를 구분해 씁니다.
- `replace()`로 바꾸고, `split()`으로 나누고(결과는 리스트), `join()`으로 합칩니다. `" ".join(text.split())`은 공백 정리 패턴입니다.
- `isdigit()`·`isalpha()` 등 `is` 메서드로 글자 종류를 검사하고, `ljust()`·`rjust()`·`center()`·`zfill()`로 정렬과 채우기를 합니다.
- 이메일 분리, 전화번호 마스킹, 확장자 분리 같은 실전 가공은 슬라이싱과 메서드의 조합입니다.

## 자기 점검 체크리스트

- [ ] 문자열 안에 따옴표가 있을 때 어떤 따옴표로 감싸야 하는지 안다.
- [ ] `"나이: " + age`가 왜 오류인지, 어떻게 고치는지 설명할 수 있다.
- [ ] `word[0]`, `word[-1]`, `word[len(word) - 1]`이 각각 무엇을 꺼내는지 안다.
- [ ] `word[0:3]`이 왜 3글자인지, 끝 번호가 포함되지 않는다는 것을 안다.
- [ ] `[::-1]`로 문자열을 뒤집을 수 있다.
- [ ] 메서드를 썼는데 값이 안 바뀌는 이유를 설명할 수 있다.
- [ ] `find()`와 `index()`의 차이(없을 때)를 안다.
- [ ] `split()`의 결과가 리스트라는 것과, `join()`에서 구분자가 앞에 오는 형태를 안다.
- [ ] 대소문자를 무시하고 비교·검색하는 방법을 안다.
- [ ] 이메일에서 아이디만, 전화번호에서 뒷자리만 꺼내는 코드를 스스로 쓸 수 있다.

## 실습 정답과 해설

> 학생 배포 시 이 부분은 제외하세요.

### 문제 1

```python
word = "Programming"
print(word[0])
print(word[-1])
print(word[0:4])
print(word[4:])
print(word[::-1])
```

실행 결과:

```text
P
g
Prog
ramming
gnimmargorP
```

`word[0:4]`는 0~3번 글자 네 개입니다. 끝 번호 4는 포함되지 않습니다.

### 문제 2

```python
name = "김철수"
age = 21
print("*" * 20)
print(name + "님은 " + str(age) + "세입니다.")
```

실행 결과:

```text
********************
김철수님은 21세입니다.
```

숫자 `age`는 `str()`로 변환해야 문자열과 이어 붙일 수 있습니다.

### 문제 3

```python
student_id = "20261234"
print("입학 연도:", student_id[:4])
print("개인 번호:", student_id[4:])
```

실행 결과:

```text
입학 연도: 2026
개인 번호: 1234
```

앞 네 자리와 나머지로 나누는 고정 형식이라 슬라이싱이 적합합니다.

### 문제 4

```python
text = "  Hello Python  "
print(text.strip().upper())
```

실행 결과:

```text
HELLO PYTHON
```

`strip()`으로 공백을 제거한 새 문자열에 `upper()`를 이어 붙였습니다.

### 문제 5

```python
email = "student@example.com"
parts = email.split("@")
print("아이디:", parts[0])
print("도메인:", parts[1])
```

실행 결과:

```text
아이디: student
도메인: example.com
```

`split("@")`의 결과는 리스트이므로 인덱스로 조각을 꺼냅니다.

### 문제 6

```python
sentence = "파이썬은 재미있다"
print("재미" in sentence)
print(sentence.count("파이썬"))
print(sentence.find("재미"))
```

실행 결과:

```text
True
1
5
```

`"파이썬은 "`이 0~4번이므로 `"재미"`는 5번부터 시작합니다.

### 문제 7

```python
phone = "010-9876-5432"
print(phone.replace("-", ""))
print(phone[:4] + "****" + phone[-5:])
```

실행 결과:

```text
01098765432
010-****-5432
```

마스킹은 앞부분 `"010-"`(4글자)과 뒷부분 `"-5432"`(5글자)를 남기고 가운데를 바꿨습니다.

### 문제 8

```python
filename = "과제_최종본.hwp"
dot = filename.rfind(".")
print("이름:", filename[:dot])
print("확장자:", filename[dot + 1:])
```

실행 결과:

```text
이름: 과제_최종본
확장자: hwp
```

`rfind()`는 마지막 점의 위치를 찾으므로 이름에 점이 있어도 확장자만 정확히 분리됩니다.

### 문제 9

```python
date = "2026/12/15"
parts = date.split("/")
print(parts[0] + "년 " + parts[1] + "월 " + parts[2] + "일")
```

실행 결과:

```text
2026년 12월 15일
```

구분자로 나눈 뒤 원하는 형태로 다시 이어 붙이는 패턴입니다.

### 문제 10

```python
text = "banana"
print(text.count("a"))
print(text.find("na"))
print(text.replace("a", "o"))
print(text)
print("na" in text)
```

실행 결과:

```text
3
2
bonono
banana
True
```

`replace()`는 새 문자열을 돌려줄 뿐 원본 `text`를 바꾸지 않으므로 네 번째 줄은 여전히 `banana`입니다.

### 문제 11

```python
messy = "  오늘은   파이썬    문자열을   배웁니다  "
clean = " ".join(messy.split())
print(clean)

words = clean.split()
print("단어 수:", len(words))
print("첫 단어:", words[0])
print("마지막 단어:", words[-1])
```

실행 결과:

```text
오늘은 파이썬 문자열을 배웁니다
단어 수: 4
첫 단어: 오늘은
마지막 단어: 배웁니다
```

인자 없는 `split()`이 연속 공백과 앞뒤 공백을 알아서 정리해 주므로, `join()`으로 다시 합치면 깔끔해집니다.

### 문제 12

문제는 세 가지입니다.

1. `word[6]`: 길이가 6인 문자열의 인덱스는 0~5라서 `IndexError`가 발생합니다. 마지막 글자는 `word[-1]`입니다.
2. `name.strip()`: 결과를 저장하지 않아 공백이 그대로 남습니다. `name = name.strip()`으로 다시 저장해야 합니다.
3. `"점수: " + score`: 문자열과 숫자는 더할 수 없어 `TypeError`가 발생합니다. `str(score)`로 변환합니다.

```python
word = "Python"
print(word[-1])

name = "  hong  "
name = name.strip()
print("[" + name + "]")

score = 95
print("점수: " + str(score))
```

실행 결과:

```text
n
[hong]
점수: 95
```

---

> **다음 장 예고:** 5장에서는 사용자에게 입력을 받는 `input()`, 형 변환, 그리고 문자열 안에 값을 편하게 넣는 f-string을 배웁니다. 이번 장에서 `+`와 `str()`로 고생하며 만든 문장들을 훨씬 깔끔하게 만들 수 있게 됩니다.
