# 부록. 문법 치트시트와 실습 정답

> Python 기초 문법 강의 자료(1~14장)의 부록을 별도 파일로 분리한 것입니다.
> **A부 문법 치트시트**는 장별로 핵심 문법만 빠르게 찾아보는 용도이고,
> **B부 실습 정답과 해설**은 각 장 실습 12문제의 정답을 한곳에 모은 것입니다.

- **기준:** Python 3.10 이상, 편집기 VS Code
- **주의:** 학생 배포 시에는 B부(실습 정답)를 제외하세요. A부만 따로 인쇄해 나눠 주기 좋습니다.

## 목차

- A부. 문법 치트시트
  - A1. 출력과 기본 규칙 (1장)
  - A2. 변수와 자료형 (2장)
  - A3. 숫자와 연산자 (3장)
  - A4. 문자열 (4장)
  - A5. 입력, 형 변환, f-string (5장)
  - A6. 리스트 (6장)
  - A7. 튜플·딕셔너리·집합 (7장)
  - A8. 조건문 (8장)
  - A9. 반복문 (9장)
  - A10. 함수 (10장)
  - A11. 모듈과 예외 처리 (11장)
  - A12. 파일 입출력 (12장)
  - A13. 클래스 (13장)
  - A14. 프로그램 설계 패턴 (14장)
  - A15. 자주 만나는 오류 한눈에
- B부. 실습 정답과 해설 (1~14장)

---

# A부. 문법 치트시트

## A1. 출력과 기본 규칙 (1장)

```python
print("안녕하세요")            # 문자열 출력
print(3 + 4)                  # 7 (계산식)
print("3 + 4")                # 3 + 4 (문자열 그대로)
print("이름", "홍길동")        # 이름 홍길동 (공백으로 구분)
print(2026, 12, 15, sep="/")  # 2026/12/15
print("별", end="")           # 줄바꿈 없이 이어서 출력
print()                       # 빈 줄
```

| 항목 | 표기 | 비고 |
|---|---|---|
| 주석 | `# 설명` | 실행되지 않음 |
| 여러 줄 문자열 | `"""..."""` | 줄바꿈 그대로 포함 |
| 줄바꿈 / 탭 | `\n` / `\t` | 이스케이프 문자 |
| 역슬래시 자체 | `\\` | |
| 따옴표 안 따옴표 | `"그는 '안녕'이라 했다"` | 종류를 다르게 |

- 들여쓰기는 공백 4칸, 같은 블록은 같은 깊이로 맞춥니다. 탭과 공백을 섞지 않습니다.
- 오류 메시지는 마지막 줄(오류 종류)과 줄 번호부터 읽습니다.

## A2. 변수와 자료형 (2장)

```python
score = 90              # 대입
score = score + 10      # 자기 참조 계산 후 재대입
a, b = 1, 2             # 동시 대입
a, b = b, a             # 값 교환
MAX_SCORE = 100         # 상수는 대문자로 (관례)
```

| 자료형 | 예 | 확인 |
|---|---|---|
| `int` 정수 | `42`, `-7`, `1_000_000` | `type(42)` |
| `float` 실수 | `3.14`, `1e3` | `0.1 + 0.2 != 0.3` (부동소수점 오차) |
| `str` 문자열 | `"홍길동"` | `len("홍길동")` → 3 |
| `bool` 불리언 | `True`, `False` | 첫 글자 대문자 |
| `None` 없음 | `result = None` | `result is None` 으로 검사 |

- 이름 규칙: 문자·숫자·`_`만, 숫자로 시작 불가, 예약어(`if`, `for` 등) 불가, `snake_case` 권장.
- 거짓으로 취급: `False`, `None`, `0`, `0.0`, `""`, `[]`, `{}`, `set()`. 나머지는 참.
- 형 변환: `int("42")`, `float("3.14")`, `str(42)`, `bool(0)` → `False`.
  주의: `bool("False")`는 빈 문자열이 아니므로 `True`입니다.

## A3. 숫자와 연산자 (3장)

| 연산자 | 뜻 | 예 |
|---|---|---|
| `+ - *` | 덧셈·뺄셈·곱셈 | `7 * 3` → 21 |
| `/` | 나눗셈 (항상 실수) | `7 / 2` → 3.5 |
| `//` | 몫 (내림) | `7 // 2` → 3, `-7 // 2` → -4 |
| `%` | 나머지 | `7 % 2` → 1 (짝·홀 판정: `n % 2 == 0`) |
| `**` | 거듭제곱 | `2 ** 10` → 1024, `-2 ** 2` → -4 |

```python
total += price      # total = total + price (복합 대입: -= *= /= //= %=)
90 <= score <= 100  # 연쇄 비교
a == b and c != d   # 논리 연산: and / or / not
x == 1 or x == 2    # 주의: x == 1 or 2 는 틀린 표현
```

- 우선순위: `**` > `* / // %` > `+ -` > 비교 > `not` > `and` > `or`. 헷갈리면 괄호.
- 단락 평가: `and`는 앞이 거짓이면, `or`는 앞이 참이면 뒤를 검사하지 않습니다.
- 내장 함수: `abs()`, `round(x, 자릿수)`, `min()`, `max()`, `sum()`, `pow()`.
- 실수 동등 비교는 `abs(a - b) < 1e-9`처럼 오차 범위로 합니다.

## A4. 문자열 (4장)

```python
s = "Python"
s[0]        # 'P' (첫 글자)   s[-1]  # 'n' (마지막 글자)
s[0:3]      # 'Pyt'           s[::-1] # 'nohtyP' (뒤집기)
"ab" * 3    # 'ababab'        "a" + "b" # 'ab'
len(s)      # 6
# 문자열은 불변: s[0] = 'J' 는 오류 → 새 문자열을 만들어 대입
```

| 메서드 | 하는 일 |
|---|---|
| `upper()` / `lower()` / `title()` | 대문자 / 소문자 / 단어 첫 글자 대문자 |
| `strip()` / `lstrip()` / `rstrip()` | 양쪽 / 왼쪽 / 오른쪽 공백 제거 |
| `replace(옛것, 새것)` | 바꾸기 |
| `split()` / `split(",")` | 공백 / 구분자로 나누기 → 리스트 |
| `",".join(리스트)` | 구분자로 합치기 (요소는 문자열이어야 함) |
| `find(x)` / `index(x)` | 위치 찾기 (없으면 -1 / 오류) |
| `count(x)` | 개수 세기 |
| `startswith(x)` / `endswith(x)` | 시작 / 끝 검사 |
| `x in s` | 포함 여부 |
| `isdigit()` / `isalpha()` / `isalnum()` | 숫자 / 문자 / 둘 다인지 |
| `center(n)` / `ljust(n)` / `rjust(n)` / `zfill(n)` | 정렬·채우기 |

메서드는 이어 붙일 수 있습니다: `name.strip().title()`

## A5. 입력, 형 변환, f-string (5장)

```python
name = input("이름: ")              # 입력값은 항상 문자열
age = int(input("나이: "))          # 숫자로 쓰려면 변환
a, b = map(int, input().split())    # 한 줄에 여러 숫자 입력
```

```python
price = 1234567
f"{price:,}원"        # 1,234,567원 (천 단위 쉼표)
f"{3.14159:.2f}"      # 3.14 (소수점 2자리)
f"{0.856:.1%}"        # 85.6% (백분율)
f"{'홍길동':<10}"      # 왼쪽 정렬, 너비 10
f"{42:05d}"           # 00042 (0 채우기)
f"{score=}"           # score=90 (디버깅용, 3.8+)
```

- `int("3.14")`는 `ValueError`. 실수 문자열은 `float()`로 먼저 변환합니다.
- 입력 검증은 11장의 `try-except`와 함께 씁니다.

## A6. 리스트 (6장)

```python
scores = [90, 85, 77]
scores[0]            # 90        scores[-1]   # 77
scores[0:2]          # [90, 85]  scores[::-1] # 뒤집은 새 리스트
scores[1] = 88       # 요소 변경 가능 (문자열과 다름)
```

| 메서드/연산 | 하는 일 |
|---|---|
| `append(x)` | 끝에 추가 |
| `extend(리스트)` | 여러 개 이어 붙이기 |
| `insert(i, x)` | i 위치에 끼워 넣기 |
| `remove(x)` | 값으로 삭제 (없으면 오류) |
| `pop()` / `pop(i)` | 끝 / i 위치를 꺼내며 삭제 |
| `del scores[i]`, `clear()` | 위치 삭제, 전체 비우기 |
| `x in scores`, `index(x)`, `count(x)` | 포함·위치·개수 |
| `sort()` / `sorted(scores)` | 제자리 정렬 / 정렬된 새 리스트 |
| `sort(reverse=True)`, `reverse()` | 내림차순, 순서 뒤집기 |
| `sum()` / `min()` / `max()` / `len()` | 합·최소·최대·개수 |

```python
b = a          # 별칭: 같은 리스트를 가리킴 (한쪽 수정이 양쪽에 반영)
b = a.copy()   # 복사본 (중첩 리스트는 얕은 복사 주의)
```

## A7. 튜플·딕셔너리·집합 (7장)

```python
point = (3, 4)            # 튜플: 변경 불가
one = (5,)                # 요소 하나는 쉼표 필수
x, y = point              # 언패킹
first, *rest = [1, 2, 3]  # 별표 언패킹 → 1, [2, 3]

student = {"name": "홍길동", "score": 90}   # 딕셔너리
student["score"]          # 90 (없는 키는 KeyError)
student.get("grade", "미정")  # 없으면 기본값
student["grade"] = "A"    # 추가·수정
del student["grade"]      # 삭제
student.keys() / student.values() / student.items()  # 키 / 값 / 쌍

a = {1, 2, 3}             # 집합: 중복 없음, 순서 없음
empty = set()             # 빈 집합 ({}는 빈 딕셔너리)
a | b  # 합집합   a & b  # 교집합   a - b  # 차집합   a ^ b  # 대칭 차
```

자료형 고르기: 순서 있고 바꿀 것 → 리스트, 고정된 묶음 → 튜플,
이름표로 찾기 → 딕셔너리, 중복 제거·집합 연산 → 집합.

## A8. 조건문 (8장)

```python
if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
else:
    grade = "C"

result = "합격" if score >= 60 else "불합격"   # 조건식(삼항)
```

- 좁은 조건(높은 기준)부터 검사합니다. 순서가 바뀌면 엉뚱한 가지로 빠집니다.
- `elif`는 앞 조건이 거짓일 때만 검사합니다. 독립 `if` 나열과 다릅니다.
- 복합 조건: `and`(모두), `or`(하나라도), `not`(반대), 연쇄 비교 `0 <= x <= 100`.
- `if items:`처럼 빈 컬렉션은 거짓입니다. `0`과 `None`을 구분할 때는 `is None`을 씁니다.
- 윤년: `(y % 4 == 0 and y % 100 != 0) or y % 400 == 0`

## A9. 반복문 (9장)

```python
for i in range(5):          # 0,1,2,3,4
    print(i)
for i in range(1, 11):      # 1~10
    print(i)
for i in range(10, 0, -1):  # 10~1 거꾸로
    print(i)
for name in names:          # 컬렉션 순회
    print(name)
for i, name in enumerate(names, start=1):   # 번호와 함께
    print(i, name)
for name, score in zip(names, scores):      # 짝지어 순회
    print(name, score)

while True:                 # 무한 반복 + break로 탈출
    text = input("입력(종료 q): ")
    if text == "q":
        break
    if not text:
        continue            # 이번 회차만 건너뛰기
```

- 누적 패턴: `total = 0`으로 시작해 `total += x`. 카운터: `count += 1`.
- 최댓값 패턴: 첫 값을 기준(`best = scores[0]`)으로 두고 더 크면 교체.
- 리스트 컴프리헨션 맛보기: `[x * 2 for x in nums if x > 0]`
- 중첩 반복문은 안쪽이 바깥 한 번에 전부 돕니다 (구구단, 별 패턴).

## A10. 함수 (10장)

```python
def average(scores, digits=1):        # 기본값 매개변수
    """점수 목록의 평균을 반환한다."""   # docstring
    if not scores:
        return 0.0                    # 조기 반환
    return round(sum(scores) / len(scores), digits)

average([90, 80])                     # 위치 인자
average(scores=[90, 80], digits=2)    # 키워드 인자

def total(*args, **kwargs):           # 가변 인자
    ...

low, high = min_max(scores)           # 튜플로 여러 값 반환
```

- `return`은 값을 돌려주고 함수를 끝냅니다. `print`와 다릅니다.
- 가변 기본값 함정: `def f(items=[])` 금지 → `def f(items=None)` 후 안에서 `items = []`.
- 지역 변수는 함수 안에서만 삽니다. 바깥 값을 바꾸려면 반환값으로 받으세요 (`global` 지양).
- 리스트·딕셔너리를 넘기면 함수 안 수정이 원본에 반영됩니다.
- `sorted(students, key=lambda s: s["score"], reverse=True)` — lambda 맛보기.
- 프로그램 뼈대: `def main(): ...` + `if __name__ == "__main__": main()`

## A11. 모듈과 예외 처리 (11장)

```python
import math
math.sqrt(16)                 # 4.0
from random import randint    # 이름만 가져오기
import datetime as dt         # 별명
# from math import *  ← 이름 충돌 때문에 쓰지 않음
```

| 모듈 | 자주 쓰는 것 |
|---|---|
| `math` | `sqrt`, `ceil`, `floor`, `pi` |
| `random` | `randint(a, b)`, `choice(리스트)`, `shuffle(리스트)`, `seed(n)` |
| `datetime` | `date.today()`, `datetime.now()`, `strftime("%Y-%m-%d")` |
| `statistics` | `mean`, `median`, `stdev` |
| `collections` | `Counter(리스트)` 개수 세기 |

```python
try:
    age = int(input("나이: "))
except ValueError:
    print("숫자를 입력하세요.")
except FileNotFoundError:
    print("파일이 없습니다.")
else:
    print("정상 입력")        # 예외가 없을 때만
finally:
    print("항상 실행")        # 정리 작업용
```

- traceback은 맨 아래 줄(오류 종류·메시지)부터, 그 위 호출 경로를 거슬러 읽습니다.
- 내 모듈: 같은 폴더의 `.py` 파일을 `import 파일명`으로 불러옵니다.
  모듈 파일에는 `if __name__ == "__main__":` 아래에 테스트 코드를 둡니다.
- 외부 패키지 설치: 터미널에서 `pip install 패키지명`.

## A12. 파일 입출력 (12장)

```python
# 쓰기 (w: 덮어쓰기, a: 이어 쓰기)
with open("memo.txt", "w", encoding="utf-8") as f:
    f.write("첫 줄\n")
    f.writelines(["둘째 줄\n", "셋째 줄\n"])
    print("넷째 줄", file=f)          # 줄바꿈 자동

# 읽기
with open("memo.txt", "r", encoding="utf-8") as f:
    text = f.read()                   # 전체를 하나의 문자열로
with open("memo.txt", encoding="utf-8") as f:
    for line in f:                    # 한 줄씩 (권장)
        print(line.strip())
```

- 모드: `"r"` 읽기(없으면 오류), `"w"` 쓰기(기존 내용 삭제!), `"a"` 추가.
- 한글 파일은 항상 `encoding="utf-8"`을 지정합니다.
- `with` 블록을 벗어나면 파일이 자동으로 닫힙니다.
- 파일에서 읽은 값은 문자열입니다. 숫자는 `int()`/`float()`로 변환하세요.
- 경로: 상대 경로(`"data/scores.csv"`), `pathlib.Path`로 다루면 편리합니다.

```python
import csv
with open("scores.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["이름", "점수"])
    writer.writerow(["홍길동", 90])

with open("scores.csv", encoding="utf-8", newline="") as f:
    for row in csv.DictReader(f):     # 딕셔너리로 한 줄씩
        print(row["이름"], int(row["점수"]))
```

- CSV를 열 때는 `newline=""`를 꼭 붙입니다.
- 파일이 없을 수 있으면 `try-except FileNotFoundError`로 감쌉니다.

## A13. 클래스 (13장)

```python
class Student:
    school = "행복고등학교"          # 클래스 변수 (모두 공유)

    def __init__(self, name, score):  # 생성자
        self.name = name              # 인스턴스 속성
        self.score = score

    def grade(self):                  # 메서드
        return "A" if self.score >= 90 else "B"

    def __str__(self):                # print()할 때 보이는 모습
        return f"{self.name} ({self.score}점)"

s = Student("홍길동", 90)   # 객체(인스턴스) 생성
print(s)                    # 홍길동 (90점)
s.grade()                   # 'A'
isinstance(s, Student)      # True
```

```python
class GraduateStudent(Student):       # 상속
    def __init__(self, name, score, thesis):
        super().__init__(name, score) # 부모 생성자 호출
        self.thesis = thesis
    def grade(self):                  # 오버라이딩 (재정의)
        return super().grade() + "+"
```

- `self`는 메서드를 호출한 객체 자신입니다. 호출할 때는 적지 않습니다.
- 캡슐화: `_balance`처럼 `_`로 시작하면 "내부용"이라는 약속입니다.
  `@property`로 읽기 전용·검사·계산 속성을 만들 수 있습니다.
- 다형성: 같은 메서드 이름(`area()`, `sound()`)을 객체마다 다르게 동작하게 합니다.
- 객체 리스트 정렬: `sorted(students, key=lambda s: s.score, reverse=True)`
- 저장 연계: `to_dict()` / `from_dict()` 쌍을 만들어 두면 파일 저장(12장)이 쉬워집니다.

## A14. 프로그램 설계 패턴 (14장)

큰 프로그램은 이 순서로 만듭니다.

1. **요구사항 정리**: 기능 목록과 메뉴 구조를 표로 적습니다.
2. **데이터 설계**: 클래스(속성·메서드)와 파일 형식을 먼저 정합니다.
3. **뼈대부터**: 메뉴 루프와 빈 함수부터 만들어 실행되는 상태를 유지합니다.
4. **한 기능씩**: 추가 → 조회 → 검색 → 수정 → 삭제 → 통계 → 저장/불러오기 순으로,
   단계마다 실행해 확인합니다.
5. **테스트**: 정상 입력뿐 아니라 경계값(0점, 100점, 빈 목록)과
   잘못된 입력(문자, 없는 이름, 깨진 파일 줄)까지 확인합니다.

```python
def main():
    students = load_students()        # 시작할 때 불러오기
    while True:
        print("1.추가 2.조회 3.검색 4.수정 5.삭제 6.통계 7.저장 0.종료")
        menu = input("선택: ").strip()
        if menu == "1":
            add_student(students)
        elif menu == "0":
            break
        else:
            print("잘못된 선택입니다.")

if __name__ == "__main__":
    main()
```

자주 쓰는 설계 습관:

- 상수는 파일 맨 위에 모읍니다: `DATA_FILE = "students.csv"`, `SUBJECTS = [...]`
- 입력 검증은 함수 하나로: `input_score()`가 올바른 값이 올 때까지 다시 묻습니다.
- 중복 검사는 추가 전에, 삭제·수정은 확인 메시지를 거칩니다.
- 변경이 있었는지 표시하는 플래그(`dirty`)로 종료 시 저장 여부를 묻습니다.

## A15. 자주 만나는 오류 한눈에

| 오류 | 뜻 | 흔한 원인 |
|---|---|---|
| `SyntaxError` | 문법 오류 | 괄호·따옴표·콜론(`:`) 빠뜨림 |
| `IndentationError` | 들여쓰기 오류 | 블록 깊이 불일치, 탭·공백 혼용 |
| `NameError` | 없는 이름 | 오타, 정의 전에 사용 |
| `TypeError` | 자료형이 안 맞음 | `"나이" + 20`, 인자 개수 불일치 |
| `ValueError` | 값의 형식이 틀림 | `int("abc")` |
| `IndexError` | 범위 밖 인덱스 | 리스트 길이보다 큰 번호 |
| `KeyError` | 없는 딕셔너리 키 | `d["없는키"]` → `d.get()` 사용 |
| `AttributeError` | 없는 속성·메서드 | 메서드 이름 오타 |
| `ZeroDivisionError` | 0으로 나눔 | 나누기 전 0 검사 |
| `FileNotFoundError` | 파일 없음 | 경로 오타, 파일 미생성 |
| `ModuleNotFoundError` | 모듈 없음 | 설치 안 함, 파일 이름 충돌 |
| `UnboundLocalError` | 지역 변수 미할당 | 함수 안에서 전역 변수를 수정하려 함 |

오류가 나면: ① 마지막 줄에서 종류와 메시지를 읽고 ② 줄 번호로 이동해
③ 그 줄의 값들을 `print()`로 찍어 확인합니다.

---

# B부. 실습 정답과 해설

> 각 장 실습 12문제(기본 7 · 응용 3 · 도전 2)의 정답입니다.
> 학생 배포용 자료에는 이 부분을 포함하지 마세요.
> 정답 코드는 각 장 자료의 실습 정답과 동일합니다.


## B1. 1장 파이썬 시작하기 실습 정답

1.

   ```python
   print("홍길동")
   print("컴퓨터공학과")
   print(1)
   ```

2.

   ```python
   print("홍길동", 20)
   ```

3.

   ```python
   print(15 + 27)
   print(15 - 27)
   print(15 * 27)
   print(15 / 27)
   ```

   실행 결과는 `42`, `-12`, `405`, `0.5555555555555556`입니다. 나눗셈 결과는 실수로 출력됩니다.

4.

   ```python
   print(2026, 12, 15, sep="/")
   ```

5.

   ```python
   print("별", end="")
   print("별", end="")
   print("별")
   ```

   마지막 `print()`에는 `end`를 주지 않아 줄바꿈으로 마무리합니다.

6.

   ```python
   print("첫째 줄\n둘째 줄\n셋째 줄")
   ```

7. 첫 줄은 닫는 따옴표가 없고, 둘째 줄은 문자열에 따옴표가 없습니다.

   ```python
   print("파이썬 공부를 시작합니다")
   print("열심히 하겠습니다")
   ```

8.

   ```python
   print("과목\t점수")
   print("국어\t90")
   print("영어\t85")
   print("수학\t95")
   ```

9.

   ```python
   print("=" * 30)
   print("           수업 공지")
   print("=" * 30)
   print("다음 주부터 실습실 수업입니다.")
   print("노트북을 지참하세요.")
   ```

10. (예시)

    ```python
    print("""산 너머 남촌에는
    누가 살길래
    해마다 봄바람이
    남으로 오네""")
    ```

11. (예시) 역슬래시를 출력하려면 `\\`로 적어야 합니다.

    ```python
    print("     /\\")
    print("    /  \\")
    print("   /____\\")
    print("   |    |")
    print("   | [] |")
    print("   |____|")
    ```

12. (예시)

    ```python
    print("=" * 30)
    print("\t  행복 분식")
    print("=" * 30)
    print("떡볶이\t", 5000, "원")
    print("김밥\t", 3500, "원")
    print("튀김\t", 4000, "원")
    print("-" * 30)
    print("합계\t", 5000 + 3500 + 4000, "원")
    print("거스름돈", 20000 - (5000 + 3500 + 4000), "원")
    print("=" * 30)
    ```


## B2. 2장 변수와 자료형 실습 정답

> 학생 배포 시 이 부분은 제외하세요.

### 문제 1

```python
name = "홍길동"
age = 20
major = "컴퓨터공학"

print("이름:", name)
print("나이:", age)
print("전공:", major)
```

### 문제 2

```python
print(type(100))     # <class 'int'>
print(type(100.0))   # <class 'float'>
print(type("100"))   # <class 'str'>
print(type(True))    # <class 'bool'>
print(type(None))    # <class 'NoneType'>
```

소수점이 있으면 실수, 따옴표가 있으면 문자열입니다.

### 문제 3

```python
score = 70
score += 15
score -= 5
print(score)   # 80
```

### 문제 4

사용할 수 없는 이름은 `3score`(숫자로 시작), `my-score`(하이픈 사용 불가, 뺄셈으로 해석됨), `class`(예약어), `user name`(공백 포함), `True`(예약어)입니다. `student_name`, `_count`, `Score`는 사용할 수 있습니다.

### 문제 5

```python
korean = 90
english = 85
math = 95

total = korean + english + math
average = total / 3

print("총점:", total)                  # 270
print("평균:", round(average, 1))      # 90.0
```

### 문제 6

```python
year = int("2026")
print(year + 1)              # 2027

year_text = str(2026)
print(year_text + "년")      # 2026년
```

### 문제 7

```python
a = "사과"
b = "바나나"

a, b = b, a
print(a, b)   # 바나나 사과
```

### 문제 8

```python
width = 8
height = 5

area = width * height
perimeter = (width + height) * 2

print("넓이:", area)        # 40
print("둘레:", perimeter)   # 26
```

### 문제 9

```python
DISCOUNT_RATE = 0.2

price = 35000
discount = int(price * DISCOUNT_RATE)
final_price = price - discount

print("할인 금액:", discount, "원")      # 7000 원
print("최종 가격:", final_price, "원")   # 28000 원
```

### 문제 10

출력 결과는 `20 10`입니다.

`y = x`를 실행할 때 `y`에는 그 시점의 `x` 값인 10이 저장됩니다. 이후 `x = 20`으로 `x`가 가리키는 값이 바뀌어도, `y`는 여전히 10을 가리킵니다. 변수는 서로 연결되어 자동으로 함께 바뀌지 않습니다.

### 문제 11

```python
celsius = 25
fahrenheit = celsius * 9 / 5 + 32

print("섭씨", celsius, "도 = 화씨", round(fahrenheit, 1), "도")
# 섭씨 25 도 = 화씨 77.0 도
```

### 문제 12

오류는 세 가지입니다.

1. `student name` — 공백이 포함된 변수 이름이라 `SyntaxError`입니다. `student_name`으로 고칩니다.
2. `age = "20"` — 문자열이라 `age + 1`에서 `TypeError`가 발생합니다. `age = 20`으로 고치거나 `int(age) + 1`로 변환합니다.
3. `true` — 첫 글자가 대문자인 `True`가 올바른 표기입니다. 그대로 쓰면 `NameError`입니다.

고친 코드:

```python
student_name = "홍길동"
age = 20
is_student = True
print(student_name, age + 1, is_student)
```

실행 결과:

```text
홍길동 21 True
```


## B3. 3장 숫자와 연산자 실습 정답

> 학생 배포 시 이 부분은 제외하세요.

### 문제 1

```python
print(17 // 5)   # 3 (몫)
print(17 % 5)    # 2 (나머지)
print(2 ** 5)    # 32 (거듭제곱)
print(10 / 4)    # 2.5 (나눗셈은 항상 실수)
print(10 // 4)   # 2 (몫)
```

### 문제 2

```python
total_seconds = 7543

hours = total_seconds // 3600
rest = total_seconds % 3600
minutes = rest // 60
seconds = rest % 60

print(hours, "시간", minutes, "분", seconds, "초")
# 2 시간 5 분 43 초
```

### 문제 3

```python
number = 36

print("짝수인가?", number % 2 == 0)       # True
print("3의 배수인가?", number % 3 == 0)   # True
print("5의 배수인가?", number % 5 == 0)   # False
```

### 문제 4

```python
print(3 + 4 * 2)      # 11: 곱셈 먼저
print((3 + 4) * 2)    # 14: 괄호 먼저
print(-3 ** 2)        # -9: 거듭제곱 먼저, 그다음 부호
print(2 ** 2 ** 3)    # 256: 오른쪽부터 2 ** (2 ** 3) = 2 ** 8
```

### 문제 5

```python
balance = 50000
balance -= 12000
balance += 30000
balance += int(balance * 0.02)
print("최종 잔액:", balance, "원")   # 69360 원
```

이자 계산에서 `balance *= 1.02`를 쓰면 실수가 되므로, 이자 금액을 `int()`로 정수화해 더하는 방식이 금액 관리에 적합합니다.

### 문제 6

```python
score = 72

print("60점 이상인가?", score >= 60)          # True
print("90점 이상인가?", score >= 90)          # False
print("0~100 범위인가?", 0 <= score <= 100)   # True
```

### 문제 7

```python
print(abs(-15))                    # 15
print(round(3.14159, 2))           # 3.14
print(min(45, 78, 23, 91))         # 23
print(max(45, 78, 23, 91))         # 91
```

### 문제 8

```python
price = 127000
DISCOUNT_RATE = 0.2
TAX_RATE = 0.1

discounted = price - int(price * DISCOUNT_RATE)
tax = int(discounted * TAX_RATE)
final_price = discounted + tax

print("할인 후 금액:", discounted, "원")   # 101600 원
print("부가세:", tax, "원")                # 10160 원
print("최종 가격:", final_price, "원")     # 111760 원
```

### 문제 9

```python
height = 125
age = 8
with_guardian = True

can_enter = (height >= 130 and age >= 6) or with_guardian
print("입장 가능한가?", can_enter)   # True (보호자 동반)

with_guardian = False
can_enter = (height >= 130 and age >= 6) or with_guardian
print("입장 가능한가?", can_enter)   # False (키 부족, 보호자 없음)
```

`and`가 `or`보다 먼저 계산되므로 괄호가 없어도 같은 결과이지만, 조건의 묶음을 드러내기 위해 괄호를 쓰는 것이 좋습니다.

### 문제 10

```python
print(7 % 3 == 1 and 10 // 3 == 3)   # True: 양쪽 모두 참
print(not (5 > 3))                  # False: True를 뒤집음
print(1 < 2 < 3)                    # True: 연쇄 비교
print(3 > 2 > 1)                    # True: 연쇄 비교
print(0.1 + 0.2 == 0.3)             # False: 부동소수점 오차
```

### 문제 11

```python
change = 48600

print("10000원권:", change // 10000, "장")
change %= 10000
print("5000원권:", change // 5000, "장")
change %= 5000
print("1000원권:", change // 1000, "장")
change %= 1000
print("500원 동전:", change // 500, "개")
change %= 500
print("100원 동전:", change // 100, "개")
```

실행 결과:

```text
10000원권: 4 장
5000원권: 1 장
1000원권: 3 장
500원 동전: 1 개
100원 동전: 1 개
```

### 문제 12

문제는 세 가지입니다.

1. `price ^ 2` — `^`는 거듭제곱이 아니라 비트 XOR 연산이라 엉뚱한 값이 나옵니다. 할인 금액은 `price * discount_rate`로 계산해야 합니다. (`discount_rate`를 선언해 놓고 쓰지 않은 것도 단서입니다.)
2. `choice == 1 or 2` — 결과로 숫자 `2`가 나오고 참으로 취급되어 조건이 항상 참이 됩니다. `choice == 1 or choice == 2`로 써야 합니다.
3. `a + b / 2` — 나눗셈이 먼저 계산되어 평균이 아닙니다. `(a + b) / 2`로 괄호를 써야 합니다.

고친 코드:

```python
price = 30000
discount_rate = 0.2
final = price - int(price * discount_rate)
print("최종 가격:", final)

choice = 3
print("1번 또는 2번인가?", choice == 1 or choice == 2)

a, b = 80, 90
print("평균:", (a + b) / 2)
```

실행 결과:

```text
최종 가격: 24000
1번 또는 2번인가? False
평균: 85.0
```


## B4. 4장 문자열 다루기 실습 정답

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


## B5. 5장 입력, 형 변환, f-string 실습 정답

> 학생 배포 시 이 부분은 제외하세요.

### 문제 1

```python
name = input("이름: ").strip()
age = int(input("나이: "))
print(f"{name}님은 내년에 {age + 1}세가 됩니다.")
```

해설: 나이는 계산에 쓰이므로 `int()`로 변환합니다.

### 문제 2

```python
a, b = map(int, input("두 수: ").split())
print(f"합: {a + b}, 차: {a - b}, 곱: {a * b}, 평균: {(a + b) / 2:.1f}")
```

해설: 평균 식 전체에 `:.1f` 서식을 적용합니다. 괄호를 빼면 `b / 2`에만 서식이 붙어 오류가 납니다.

### 문제 3

```python
celsius = float(input("섭씨 온도: "))
fahrenheit = celsius * 9 / 5 + 32
print(f"섭씨 {celsius:.1f}도는 화씨 {fahrenheit:.1f}도입니다.")
```

해설: 온도는 소수점이 있을 수 있어 `float()`로 받습니다.

### 문제 4

```python
price = int(input("가격(원): "))
print(f"정가: {price:,}원")
print(f"할인가: {price * 0.9:,.0f}원")
```

해설: 할인가는 실수가 되므로 `,.0f`로 쉼표와 소수점 없음을 함께 지정합니다.

### 문제 5

```python
birth_year = int(input("출생 연도: "))
age = 2026 - birth_year
print(f"2026년 기준 {age}세입니다.")
```

### 문제 6

```python
minutes = int(input("분: "))
hour, minute = divmod(minutes, 60)
print(f"{minutes}분 = {hour}시간 {minute}분")
```

해설: `divmod(135, 60)`은 `(2, 15)`를 돌려줍니다.

### 문제 7

```python
name = input("이름: ").strip()
score = int(input("점수: "))
print(f"[{name:<8}][{score:>5}]")
```

실행 결과:

```text
이름: 김철수
점수: 90
[김철수     ][   90]
```

해설: 이름은 글자 수 기준 너비 8이라 뒤에 공백 5칸이 붙습니다.

### 문제 8

```python
height = float(input("키(cm): "))
weight = float(input("몸무게(kg): "))
bmi = weight / (height / 100) ** 2
print(f"BMI: {bmi:.2f}")
```

### 문제 9

```python
kor, eng, math = map(int, input("국어 영어 수학: ").split())
average = (kor + eng + math) / 3
print(f"평균: {average:.1f}점, 달성률: {average / 100:.1%}")
```

해설: 백분율 서식에는 비율(`average / 100`)을 넣어야 합니다.

### 문제 10

```python
year, month, day = map(int, input("날짜 (예: 2026-12-15): ").split("-"))
print(f"{year}년 {month}월 {day}일")
print(f"{month:02d}/{day:02d}")
```

해설: `split("-")`로 나누고 `map(int, ...)`로 변환하면 `2026-3-5` 같은 입력도 처리됩니다.

### 문제 11

```python
principal = int(input("원금(원): "))
rate = float(input("연이율(%): ")) / 100
years = int(input("기간(년): "))
interest = principal * rate * years
print(f"이자: {interest:,.0f}원")
print(f"만기 금액: {principal + interest:,.0f}원")
```

해설: 이율은 백분율 숫자로 입력받아 비율로 바꿔 계산합니다.

### 문제 12

문제 3개는 다음과 같습니다.

1. `score`가 문자열이라 `score + 5`에서 `TypeError`가 발생합니다. `int(input(...))`로 변환해야 합니다.
2. 첫 번째 `print`에 f가 없어 `{name}`이 글자 그대로 출력됩니다.
3. `rate = score / 100`도 문자열 나눗셈이라 오류입니다. 변환 후에는 비율이 되므로 `:.1%` 서식 자체는 올바릅니다.

고친 코드:

```python
name = input("이름: ")
score = int(input("점수: "))
print(f"{name}님의 점수는 {score + 5}점입니다.")
rate = score / 100
print(f"달성률: {rate:.1%}")
```


## B6. 6장 리스트 실습 정답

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


## B7. 7장 튜플·딕셔너리·집합 실습 정답

> 학생 배포 시 이 부분은 제외하세요.

### 문제 1

```python
point = (10, 20)
x, y = point
print(point)
print(x, y)
```

### 문제 2

```python
print(type((100,)))
print(type((100)))
```

해설: 쉼표가 없으면 튜플이 아니라 괄호로 묶은 숫자 `int`입니다.

### 문제 3

```python
menu = {"김밥": 3500, "라면": 4500, "떡볶이": 5000}
print(menu["라면"])
print("순대" in menu)
```

### 문제 4

```python
menu = {"김밥": 3500, "라면": 4500, "떡볶이": 5000}
menu["순대"] = 4000
menu["김밥"] = 3800
print(menu)
```

해설: 없는 키에 대입하면 추가, 있는 키에 대입하면 수정입니다.

### 문제 5

```python
colors = ["빨강", "파랑", "빨강", "초록", "파랑"]
unique = set(colors)
print(len(unique))
print(sorted(unique))
```

### 문제 6

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
print(sorted(a | b))
print(sorted(a & b))
print(sorted(a - b))
```

### 문제 7

```python
scores = (85, 92, 78, 96, 88)
first, *rest = scores
print(first)
print(rest)
```

해설: `rest`는 튜플이 아니라 리스트로 받습니다.

### 문제 8

```python
stock = {"사과": 10, "우유": 3, "빵": 7}
stock["사과"] -= 2
stock["계란"] = 12
print(sum(stock.values()))
print(stock)
```

### 문제 9

```python
applicants = ["김철수", "이영희", "김철수", "박민준", "최지우", "이영희"]
attended = {"김철수", "박민준", "최지우"}
applied = set(applicants)
print(len(applied))
print(sorted(applied - attended))
```

해설: 신청자 리스트를 집합으로 바꾸면 중복이 제거되고, 차집합으로 결석자를 구할 수 있습니다.

### 문제 10

```python
student = {"이름": "김철수", "점수": [85, 92, 78]}
scores = student["점수"]
print(student["이름"])
print(f"{sum(scores) / len(scores):.1f}")
```

### 문제 11

```python
kim = {"파이썬", "자료구조", "영어", "수학"}
lee = {"파이썬", "영어", "데이터베이스"}
print(sorted(kim & lee))
print(sorted(kim - lee))
print(len(kim | lee))
```

### 문제 12

문제 3개는 다음과 같습니다.

1. 튜플은 불변이라 `point[0] = 10`으로 요소를 바꿀 수 없습니다(`TypeError`). 새 튜플로 교체해야 합니다.
2. `{}`는 빈 집합이 아니라 빈 딕셔너리라 `add()` 메서드가 없습니다(`AttributeError`). 빈 집합은 `set()`으로 만들어야 합니다.
3. 메뉴에 없는 키 `"라떼"`를 꺼내 `KeyError`가 발생합니다. `get()`으로 안전하게 조회해야 합니다.

고친 코드:

```python
point = (3, 5)
point = (10, point[1])
members = set()
members.add("김철수")
menu = {"아메리카노": 4000}
print(point)
print(members)
print(menu.get("라떼", "판매하지 않음"))
```


## B8. 8장 조건문 실습 정답

> 학생 배포 시 이 부분은 제외하세요.

### 문제 1

```python
score = 73
if score >= 60:
    print("합격입니다.")
else:
    print("불합격입니다.")
```

### 문제 2

```python
number = -5
if number > 0:
    print("양수입니다.")
elif number < 0:
    print("음수입니다.")
else:
    print("0입니다.")
```

### 문제 3

```python
score = 88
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
print(f"{score}점: {grade}학점")
```

해설: 좁은 조건(90 이상)부터 검사해야 합니다.

### 문제 4

```python
age = 19
if age >= 20:
    print("성인")
elif age >= 14:
    print("청소년")
else:
    print("어린이")
```

### 문제 5

```python
total = 28000
shipping = 0 if total >= 30000 else 3000
print(f"배송비: {shipping:,}원")
print(f"결제 금액: {total + shipping:,}원")
```

### 문제 6

```python
day = "일요일"
if day in ("토요일", "일요일"):
    print("주말입니다.")
else:
    print("평일입니다.")
```

### 문제 7

```python
cart = []
if cart:
    print(f"장바구니에 {len(cart)}개 상품이 있습니다.")
else:
    print("장바구니가 비어 있습니다.")
```

해설: 빈 리스트는 거짓으로 취급됩니다.

### 문제 8

```python
height = float(input("키(m)를 입력하세요: "))
weight = float(input("몸무게(kg)를 입력하세요: "))
bmi = weight / (height ** 2)
if bmi >= 30:
    category = "비만"
elif bmi >= 25:
    category = "과체중"
elif bmi >= 18.5:
    category = "정상"
else:
    category = "저체중"
print(f"BMI: {bmi:.1f} ({category})")
```

### 문제 9

```python
user_id = input("아이디를 입력하세요: ")
password = input("비밀번호를 입력하세요: ")
if user_id == "admin":
    if password == "python123":
        print("로그인 성공")
    else:
        print("비밀번호가 틀렸습니다.")
else:
    print("존재하지 않는 아이디입니다.")
```

### 문제 10

```python
year = 1900
if (year % 4 == 0 and year % 100 != 0) or year % 400 == 0:
    print(f"{year}년은 윤년입니다.")
else:
    print(f"{year}년은 평년입니다.")
```

해설: 1900년은 100으로 나누어떨어지고 400으로는 나누어떨어지지 않아 평년입니다.

### 문제 11

```python
age = 16
is_morning = True
if age >= 20:
    fee = 15000
elif age >= 14:
    fee = 12000
else:
    fee = 9000
if is_morning:
    fee -= 3000
if fee < 0:
    fee = 0
print(f"영화 요금: {fee:,}원")
```

해설: 연령 구간은 배타적이므로 `elif`, 조조 할인은 연령과 동시에 성립하므로 독립 `if`입니다. 실행 결과는 9,000원입니다.

### 문제 12

문제 3개는 다음과 같습니다.

1. `if score = 95:`는 대입 연산자를 써서 `SyntaxError`가 발생합니다. 비교는 `==`입니다.
2. `score >= 60`이 `score >= 90`보다 먼저 있어 "우수" 분기에 절대 도달하지 못합니다. 좁은 조건을 먼저 두어야 합니다.
3. `day == "토요일" or "일요일"`에서 `"일요일"`은 항상 참이라 수요일에도 주말이라고 출력됩니다. 각각 비교하거나 `in`을 써야 합니다.

고친 코드:

```python
score = 95
if score == 95:
    print("만점에 가깝습니다.")
if score >= 90:
    grade = "우수"
elif score >= 60:
    grade = "합격"
day = "수요일"
if day in ("토요일", "일요일"):
    print("주말입니다.")
print(grade)
```


## B9. 9장 반복문 실습 정답

> 학생 배포 시 이 부분은 제외하세요.

### 문제 1

```python
total = 0
for i in range(1, 11):
    total += i
print(f"1부터 10까지의 합: {total}")
```

해설: 끝값 10을 포함하려면 `range(1, 11)`입니다. 결과는 55입니다.

### 문제 2

```python
fruits = ["사과", "바나나", "포도"]
for number, fruit in enumerate(fruits, start=1):
    print(f"{number}. {fruit}")
```

### 문제 3

```python
for i in range(1, 21):
    if i % 2 == 1:
        continue
    print(i, end=" ")
print()
```

해설: 홀수를 건너뛰면 짝수만 남습니다. `range(2, 21, 2)`로 간격을 써도 같은 결과입니다.

### 문제 4

```python
scores = [72, 88, 95, 60, 47, 83]
total = 0
pass_count = 0
for score in scores:
    total += score
    if score >= 60:
        pass_count += 1
print(f"합계: {total}")
print(f"평균: {total / len(scores):.1f}")
print(f"60점 이상: {pass_count}명")
```

해설: 합계 445, 평균 74.2, 60점 이상은 5명입니다.

### 문제 5

```python
count = 10
while count >= 1:
    print(count)
    count -= 1
print("발사!")
```

해설: `count -= 1`이 조건을 거짓으로 만드는 변화입니다. 빠뜨리면 무한 루프가 됩니다.

### 문제 6

```python
menu = {"아메리카노": 4500, "카페라테": 5000, "녹차": 4000}
total = 0
for name, price in menu.items():
    print(f"{name}: {price:,}원")
    total += price
print(f"합계: {total:,}원")
```

해설: 합계는 13,500원입니다.

### 문제 7

```python
for i in range(5, 0, -1):
    print("*" * i)
```

해설: 음수 간격으로 5부터 1까지 셉니다.

### 문제 8

```python
scores = []
while True:
    score = int(input("점수 입력 (종료는 -1): "))
    if score == -1:
        break
    scores.append(score)
if not scores:
    print("입력된 점수가 없습니다.")
else:
    print(f"개수: {len(scores)}개")
    print(f"평균: {sum(scores) / len(scores):.1f}점")
```

해설: 예를 들어 80, 90, -1을 입력하면 개수 2개, 평균 85.0점이 출력됩니다.

### 문제 9

```python
names = ["김철수", "이영희", "박민수", "최지우"]
scores = [85, 92, 78, 90]
best_name = names[0]
best_score = scores[0]
for name, score in zip(names, scores):
    print(f"{name}: {score}점")
    if score > best_score:
        best_name = name
        best_score = score
print(f"최고 점수: {best_name} {best_score}점")
```

해설: 최고 점수는 이영희 92점입니다.

### 문제 10

```python
number = int(input("정수를 입력하세요: "))
divisors = []
for i in range(1, number + 1):
    if number % i == 0:
        divisors.append(i)
print(f"약수: {divisors}")
if len(divisors) == 2:
    print(f"{number}은(는) 소수입니다.")
else:
    print(f"{number}은(는) 소수가 아닙니다.")
```

해설: 예를 들어 17을 입력하면 약수 [1, 17]과 함께 소수라고 출력됩니다. 약수가 1과 자기 자신뿐이면 소수입니다.

### 문제 11

```python
for dan in range(2, 10):
    print(f"{dan}단:", end=" ")
    for i in range(1, 10):
        print(dan * i, end=" ")
    print()
```

해설: 안쪽 반복이 한 줄을 채우고, 바깥 반복이 줄을 바꿉니다. 각 줄 끝에는 공백이 하나 붙습니다.

### 문제 12

문제 3개는 다음과 같습니다.

1. `range(1, len(scores))`는 인덱스 1부터 시작해 첫 원소 85를 건너뜁니다. 0부터 시작해야 합니다.
2. `total = score`는 누적이 아니라 덮어쓰기라 마지막 값 90만 남습니다. `total += score`여야 합니다.
3. `while` 블록에 `i += 1`이 없어 무한 루프가 됩니다.

고친 코드:

```python
scores = [85, 92, 78, 90]
for i in range(len(scores)):
    print(scores[i])
total = 0
for score in scores:
    total += score
print(f"합계: {total}")
i = 1
while i <= 3:
    print(i)
    i += 1
```

해설: 합계는 345입니다.


## B10. 10장 함수 실습 정답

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


## B11. 11장 모듈과 예외 처리 입문 실습 정답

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


## B12. 12장 파일 입출력 실습 정답

> 학생 배포 시 이 부분은 제외하세요.

### 문제 1

```python
with open("hello.txt", "w", encoding="utf-8") as f:
    f.write("안녕하세요\n")
    f.write("파이썬 파일 입출력\n")

with open("hello.txt", "r", encoding="utf-8") as f:
    print(f.read())
```

해설: 두 줄이 그대로 출력됩니다. `read()` 결과 끝에 `\n`이 있어 `print()`의 줄바꿈과 겹쳐 빈 줄이 하나 더 보입니다.

### 문제 2

```python
names = ["홍길동", "김철수", "이영희"]

with open("names.txt", "w", encoding="utf-8") as f:
    for name in names:
        f.write(name + "\n")

with open("names.txt", "r", encoding="utf-8") as f:
    for number, line in enumerate(f, start=1):
        print(f"{number}. {line.strip()}")
```

해설: `1. 홍길동`, `2. 김철수`, `3. 이영희`가 출력됩니다. 파일 객체도 `enumerate()`로 번호를 붙여 순회할 수 있습니다.

### 문제 3

```python
with open("numbers.txt", "w", encoding="utf-8") as f:
    for number in range(1, 11):
        f.write(f"{number}\n")

numbers = []
with open("numbers.txt", "r", encoding="utf-8") as f:
    for line in f:
        numbers.append(int(line.strip()))

print(f"합계: {sum(numbers)}")
print(f"평균: {sum(numbers) / len(numbers):.1f}")
```

해설: 합계 55, 평균 5.5가 출력됩니다.

### 문제 4

```python
with open("diary.txt", "a", encoding="utf-8") as f:
    f.write("오늘 파일 입출력을 배웠다.\n")
```

해설: `"a"` 모드라서 실행할 때마다 한 줄씩 쌓여, 두 번 실행하면 같은 줄이 두 개 들어갑니다. `"w"` 모드로 바꾸면 실행할 때마다 기존 내용이 지워져 항상 한 줄만 남습니다.

### 문제 5

```python
with open("menu_price.txt", "w", encoding="utf-8") as f:
    f.write("아메리카노,4500\n")
    f.write("카페라떼,5000\n")
    f.write("바닐라라떼,5500\n")

with open("menu_price.txt", "r", encoding="utf-8") as f:
    for line in f:
        name, price = line.strip().split(",")
        print(f"{name}: {int(price):,}원")
```

해설: `아메리카노: 4,500원`처럼 천 단위 쉼표가 붙어 출력됩니다. 가격을 숫자로 바꿔야 f-string의 `:,` 서식을 쓸 수 있습니다.

### 문제 6

```python
try:
    with open("no_file.txt", "r", encoding="utf-8") as f:
        print(f.read())
except FileNotFoundError:
    print("파일이 없습니다.")
```

해설: 파일이 없으면 안내 문구가 출력되고 프로그램은 정상 종료됩니다.

### 문제 7

```python
from pathlib import Path

if Path("memo.txt").exists():
    print("파일이 있습니다.")
else:
    print("파일이 없습니다.")
```

해설: 현재 작업 폴더에 `memo.txt`가 있는지에 따라 결과가 달라집니다.

### 문제 8

```python
while True:
    text = input("이름과 점수를 입력하세요 (예: 홍길동 88, 종료는 엔터): ").strip()
    if not text:
        break
    try:
        name, score_text = text.split()
        score = int(score_text)
    except ValueError:
        print("형식이 올바르지 않습니다. 예: 홍길동 88")
        continue
    with open("students.txt", "a", encoding="utf-8") as f:
        f.write(f"{name},{score}\n")
    print(f"{name} 학생을 저장했습니다.")

students = []
try:
    with open("students.txt", "r", encoding="utf-8") as f:
        for line in f:
            name, score = line.strip().split(",")
            students.append((name, int(score)))
except FileNotFoundError:
    pass

for name, score in students:
    print(f"{name}: {score}점")
if students:
    average = sum(score for _, score in students) / len(students)
    print(f"평균: {average:.1f}")
```

해설: 입력할 때마다 `"a"` 모드로 한 줄씩 쌓이므로, 프로그램을 다시 실행해도 이전 학생이 남아 있습니다. 형식이 틀린 입력은 `ValueError`로 걸러 냅니다. `text.split()`의 결과가 두 개가 아니어도 `ValueError`가 발생합니다.

### 문제 9

```python
import csv

with open("report_card.csv", "r", encoding="utf-8", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        scores = [int(row["국어"]), int(row["영어"]), int(row["수학"])]
        average = sum(scores) / len(scores)
        if average >= 85:
            print(f"{row['이름']}: 평균 {average:.1f}")
```

해설: 종합 예제 1의 데이터 기준으로는 홍길동(86.3)과 김철수(91.3)가 출력됩니다.

### 문제 10

```python
with open("article.txt", "w", encoding="utf-8") as f:
    f.write("파이썬은 배우기 쉬운 언어입니다.\n")
    f.write("파일 입출력을 배우면 데이터를 저장할 수 있습니다.\n")

with open("article.txt", "r", encoding="utf-8") as f:
    lines = f.readlines()

text = "".join(lines)
print(f"글자 수(공백 제외): {len(text.replace(' ', '').replace(chr(10), ''))}")
print(f"단어 수: {len(text.split())}")
print(f"줄 수: {len(lines)}")
```

해설: 위 예시 파일 기준 글자 수(공백·줄바꿈 제외) 37자, 단어 수 11개, 줄 수 2줄이 출력됩니다. `chr(10)`은 줄바꿈 문자 `\n`과 같습니다.

### 문제 11

```python
import random

FILENAME = "words.txt"


def add_word(word, meaning):
    with open(FILENAME, "a", encoding="utf-8") as f:
        f.write(f"{word},{meaning}\n")


def load_words():
    words = {}
    try:
        with open(FILENAME, "r", encoding="utf-8") as f:
            for line in f:
                word, meaning = line.strip().split(",", 1)
                words[word] = meaning
    except FileNotFoundError:
        pass
    return words


def quiz():
    words = load_words()
    if not words:
        print("저장된 단어가 없습니다.")
        return
    word = random.choice(list(words.keys()))
    answer = input(f"'{word}'의 뜻은? ").strip()
    if answer == words[word]:
        print("정답입니다!")
    else:
        print(f"아쉽습니다. 정답은 '{words[word]}'입니다.")


add_word("apple", "사과")
add_word("banana", "바나나")
print(load_words())
quiz()
```

해설: `load_words()`가 `{'apple': '사과', 'banana': '바나나'}`를 출력하고, 무작위 단어 하나의 뜻을 묻습니다. 뜻에 쉼표가 들어갈 수 있어 `split(",", 1)`로 첫 쉼표에서만 나눕니다. 실행할 때마다 단어가 파일에 쌓이므로, 같은 단어를 다시 추가하면 딕셔너리에서 덮어써집니다.

### 문제 12

문제 3개는 다음과 같습니다.

1. `open()`에 `encoding="utf-8"`이 없고, `with` 문 없이 열어 `close()`도 하지 않았습니다. 한글이 깨질 수 있고, 쓴 내용이 파일에 반영되지 않을 수 있습니다.
2. `f.write(score)`에서 숫자 `score`를 그대로 쓰려 해 `TypeError`가 발생합니다. f-string으로 문자열로 바꾸고 `\n`도 붙여야 합니다.
3. 읽은 `line`에는 `\n`이 붙어 있어 `line == "88"` 비교가 항상 거짓입니다. `line.strip() == "88"`로 비교해야 합니다.

고친 코드:

```python
with open("scores.txt", "w", encoding="utf-8") as f:
    for score in [88, 95, 72]:
        f.write(f"{score}\n")

with open("scores.txt", "r", encoding="utf-8") as f:
    for line in f:
        if line.strip() == "88":
            print("88점을 찾았습니다")
```

해설: `88점을 찾았습니다`가 출력됩니다. 세 문제 모두 이 장의 핵심 함정(인코딩·`with`, 문자열 변환과 `\n`, `strip()`)입니다.


## B13. 13장 클래스 실습 정답

### 문제 1

```python
class Book:
    def __init__(self, title, author, price):
        self.title = title
        self.author = author
        self.price = price


book1 = Book("파이썬 입문", "홍길동", 25000)
book2 = Book("자료구조", "김철수", 32000)
print(book1.title, book1.author, book1.price)
print(book2.title, book2.author, book2.price)
```

해설: `__init__`에서 세 속성을 모두 선언하는 것이 기본형입니다.

### 문제 2

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

    def perimeter(self):
        return (self.width + self.height) * 2


rect = Rectangle(4, 6)
print(rect.area(), rect.perimeter())
```

해설: 넓이 24, 둘레 20이 출력됩니다. 계산 메서드는 출력하지 않고 반환합니다.

### 문제 3

```python
class Book:
    def __init__(self, title, author, price):
        self.title = title
        self.author = author
        self.price = price

    def __str__(self):
        return f"{self.title} - {self.author} ({self.price:,}원)"


book = Book("파이썬 입문", "홍길동", 25000)
print(book)
```

해설: `파이썬 입문 - 홍길동 (25,000원)`이 출력됩니다.

### 문제 4

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self._balance = balance

    def deposit(self, amount):
        if amount <= 0:
            print("입금액은 양수여야 합니다.")
            return
        self._balance += amount

    def withdraw(self, amount):
        if amount > self._balance:
            print("잔액이 부족합니다.")
            return False
        self._balance -= amount
        return True

    def transfer(self, other, amount):
        if self.withdraw(amount):
            other.deposit(amount)
            print(f"{other.owner}님께 {amount:,}원을 이체했습니다.")

    def get_balance(self):
        return self._balance


hong = BankAccount("홍길동", 10000)
kim = BankAccount("김철수", 5000)
hong.transfer(kim, 3000)
hong.transfer(kim, 20000)
print(hong.get_balance(), kim.get_balance())
```

해설: `withdraw()`가 성공 여부를 반환하게 바꾸면 `transfer()`가 이를 재사용할 수 있습니다. 잔액은 7000, 8000이 됩니다.

### 문제 5

```python
class Car:
    count = 0

    def __init__(self, model):
        self.model = model
        Car.count += 1


car1 = Car("아반떼")
car2 = Car("소나타")
car3 = Car("그랜저")
print(Car.count)
```

해설: `3`이 출력됩니다. 클래스 변수는 `Car.count`처럼 클래스 이름으로 다룹니다.

### 문제 6

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self._age = age

    @property
    def age(self):
        return self._age

    @age.setter
    def age(self, value):
        if not 0 <= value <= 150:
            print("나이는 0~150 사이여야 합니다.")
            return
        self._age = value


hong = Person("홍길동", 20)
hong.age = 21
print(hong.age)
hong.age = 200
print(hong.age)
```

해설: 21, 안내 메시지, 21이 출력됩니다. 실제 값은 `_age`에 저장합니다.

### 문제 7

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def sound(self):
        return "..."


class Dog(Animal):
    def sound(self):
        return "멍멍"


class Cat(Animal):
    def sound(self):
        return "야옹"


animals = [Dog("바둑이"), Cat("나비")]
for animal in animals:
    print(f"{animal.name}: {animal.sound()}")
```

해설: 같은 `sound()` 호출이 객체 종류에 따라 다르게 동작하는 다형성입니다.

### 문제 8

```python
class Employee:
    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    def pay(self):
        return self.salary


class Manager(Employee):
    def pay(self):
        return int(super().pay() * 1.2)


emp = Employee("김철수", 3000000)
mgr = Manager("홍길동", 4000000)
print(emp.name, f"{emp.pay():,}원")
print(mgr.name, f"{mgr.pay():,}원")
```

해설: 김철수 3,000,000원, 홍길동 4,800,000원이 출력됩니다. `super().pay()`로 부모 계산을 재사용합니다.

### 문제 9

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def __str__(self):
        return f"{self.name}({self.score}점)"


students = [
    Student("홍길동", 90),
    Student("김철수", 85),
    Student("이영희", 95),
    Student("박민수", 72),
    Student("최지우", 88),
]

average = sum(s.score for s in students) / len(students)
best = max(students, key=lambda s: s.score)
over80 = sum(1 for s in students if s.score >= 80)
print(f"평균: {average:.1f}")
print(f"최고: {best}")
print(f"80점 이상: {over80}명")
```

해설: 평균 86.0, 최고 이영희(95점), 80점 이상 4명이 출력됩니다.

### 문제 10

```python
class Book:
    def __init__(self, title, author):
        self.title = title
        self.author = author
        self.borrowed = False

    def __str__(self):
        state = "대출 중" if self.borrowed else "대출 가능"
        return f"{self.title} - {self.author} [{state}]"


class Library:
    def __init__(self):
        self.books = []

    def add(self, book):
        self.books.append(book)

    def find(self, title):
        for book in self.books:
            if book.title == title:
                return book
        return None

    def borrow(self, title):
        book = self.find(title)
        if book is None:
            print(f"'{title}'은(는) 없는 책입니다.")
        elif book.borrowed:
            print(f"'{title}'은(는) 이미 대출 중입니다.")
        else:
            book.borrowed = True
            print(f"'{title}'을(를) 대출했습니다.")

    def return_book(self, title):
        book = self.find(title)
        if book is not None and book.borrowed:
            book.borrowed = False
            print(f"'{title}'을(를) 반납했습니다.")

    def available(self):
        return [book.title for book in self.books if not book.borrowed]


library = Library()
library.add(Book("파이썬 입문", "홍길동"))
library.add(Book("자료구조", "김철수"))
library.borrow("파이썬 입문")
library.borrow("파이썬 입문")
print(library.available())
library.return_book("파이썬 입문")
print(library.available())
```

해설: 두 번째 대출 시도는 "이미 대출 중" 메시지가 나오고, 반납 후에는 두 책 모두 대출 가능 목록에 나타납니다. `Library`가 `Book`들을 담는 조합 구조입니다.

### 문제 11

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def __str__(self):
        return f"{self.name}({self.score}점)"


students = [Student("홍길동", 90), Student("김철수", 85), Student("이영희", 95)]

with open("students.txt", "w", encoding="utf-8") as f:
    for student in students:
        f.write(f"{student.name},{student.score}\n")

loaded = []
with open("students.txt", "r", encoding="utf-8") as f:
    for line in f:
        name, score = line.strip().split(",")
        loaded.append(Student(name, int(score)))

for student in loaded:
    print(student)
```

해설: 파일에는 문자열만 저장되므로, 읽을 때 `int()`로 점수를 되돌려 객체를 다시 만듭니다. 패턴 4의 `to_dict()`/`from_dict()`로 확장하면 JSON 저장도 같은 방식으로 됩니다.

### 문제 12

문제 3개는 다음과 같습니다.

1. `subjects = []`가 클래스 변수라 모든 학생이 같은 리스트를 공유합니다. `__init__` 안에서 `self.subjects = []`로 만들어야 합니다.
2. `score = score`는 지역 변수 대입일 뿐 속성이 생기지 않습니다. `self.score = score`로 써야 합니다.
3. `introduce()`에 `self`가 없어 호출 시 `TypeError`가 발생합니다. `def introduce(self):`로 고쳐야 합니다.

고친 코드:

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score
        self.subjects = []

    def introduce(self):
        print(f"저는 {self.name}입니다.")


hong = Student("홍길동", 90)
hong.subjects.append("수학")
kim = Student("김철수", 85)
print(hong.subjects, kim.subjects)
hong.introduce()
```

해설: `['수학'] []`와 `저는 홍길동입니다.`가 출력됩니다. 세 문제 모두 이 장의 핵심 함정(공유 리스트, `self.` 누락, `self` 매개변수 누락)입니다.


## B14. 14장 종합 예제 실습 정답

### 문제 1

바꿀 곳은 세 군데입니다.

```python
SUBJECTS = ("korean", "english", "math", "science")
SUBJECT_LABELS = {"korean": "국어", "english": "영어",
                  "math": "수학", "science": "과학"}


class Student:
    def __init__(self, name, korean, english, math, science):
        self.name = name
        self.korean = korean
        self.english = english
        self.math = math
        self.science = science

    def total(self):
        return self.korean + self.english + self.math + self.science

    def to_row(self):
        return [self.name, self.korean, self.english, self.math, self.science]

    @classmethod
    def from_row(cls, row):
        return cls(row[0], int(row[1]), int(row[2]), int(row[3]), int(row[4]))
```

해설: 입력·수정·통계는 `SUBJECTS`를 순회하므로 자동으로 과학까지 처리합니다. 상수로 분리해 둔 보람이 여기서 나옵니다. 단, 기존 `grades.csv`에는 과학 열이 없어 `row[4]`에서 `IndexError`가 나고, 그 줄들이 모두 건너뛰어집니다. 형식이 바뀌면 기존 파일의 변환 방법을 함께 정해야 합니다. 예를 들어 열이 모자란 줄은 과학을 0으로 채우는 식입니다.

### 문제 2

```python
def search_student(students):
    keyword = input("검색할 이름(일부 가능): ").strip()
    found = [s for s in students if keyword in s.name]
    if not found:
        print(f"'{keyword}'을(를) 포함한 학생을 찾을 수 없습니다.")
        return
    for student in found:
        print(student)
```

해설: 반환이 한 명에서 리스트로 바뀌므로 출력도 반복문이 됩니다. 빈 문자열을 입력하면 모든 이름에 포함되므로 전체가 출력됩니다. 이를 막으려면 빈 입력을 먼저 검사하세요.

### 문제 3

```python
def honor_students(students):
    return [s.name for s in students if s.average() >= 90]


def care_students(students):
    return [s.name for s in students if s.average() < 60]
```

해설: 조건에 맞는 객체만 골라 이름 리스트로 바꾸는 컴프리헨션입니다. 경계값 90.0은 우수 학생에 포함되고, 60.0은 지도 대상에서 빠집니다. 명세의 등급 기준과 같은 경계인지 확인하세요.

### 문제 4

```python
import unicodedata


def display_width(text):
    return sum(2 if unicodedata.east_asian_width(ch) in "WF" else 1
               for ch in text)


def pad(text, width):
    return text + " " * max(0, width - display_width(text))


print(pad("홍길동", 10) + "|")
print(pad("Kim", 10) + "|")
```

실행 결과:

```text
홍길동    |
Kim       |
```

해설: f-string의 정렬은 글자 수 기준이라 한글 폭을 반영하지 못합니다. 표시 폭을 직접 계산해 공백을 채우면 열이 맞습니다. `list_students()`에서 이름 부분만 `pad(s.name, 10)`으로 바꾸면 됩니다.

### 문제 5

```python
def list_students(students):
    if not students:
        print("등록된 학생이 없습니다.")
        return
    print("1. 평균순  2. 이름순  3. 수학 점수순")
    choice = input("정렬 기준: ").strip()
    if choice == "2":
        ordered = sorted(students, key=lambda s: s.name)
    elif choice == "3":
        ordered = sorted(students, key=lambda s: s.math, reverse=True)
    else:
        ordered = sorted(students, key=lambda s: s.average(), reverse=True)
    for s in ordered:
        print(s)
```

해설: 정렬 기준만 바뀌고 출력은 같습니다. 잘못된 입력은 기본값인 평균순으로 처리했습니다. 석차 표와 합치려면 표 출력 부분을 별도 함수로 빼는 것이 좋습니다.

### 문제 6

통계 내용을 문자열 리스트로 만드는 함수와, 그것을 출력·저장하는 쪽을 분리합니다.

```python
def statistics_lines(students):
    lines = [f"학생 수: {len(students)}명"]
    averages = [s.average() for s in students]
    lines.append(f"전체 평균: {sum(averages) / len(averages):.1f}")
    # ... 나머지 통계도 같은 방식으로 append
    return lines


def save_report(students, file_name="report.txt"):
    if not students:
        print("등록된 학생이 없습니다.")
        return
    with open(file_name, "w", encoding="utf-8") as f:
        f.write("\n".join(statistics_lines(students)) + "\n")
    print(f"보고서를 {file_name}에 저장했습니다.")
```

해설: "내용 만들기"와 "보여 주기"를 나누면 화면 출력은 `print("\n".join(lines))`, 파일 저장은 `f.write(...)`로 같은 내용을 재사용합니다. 내용이 두 곳에 복사되면 한쪽만 고치는 실수가 생깁니다.

### 문제 7

메뉴 분기에서 변경이 일어날 때마다 저장합니다.

```python
        if choice == "1":
            if add_student(students):
                save_students(students)
        elif choice == "4":
            if update_student(students):
                save_students(students)
        elif choice == "5":
            if delete_student(students):
                save_students(students)
```

해설: 항상 저장된 상태이므로 `changed` 플래그와 종료 시 확인은 필요 없어집니다. 대신 저장 안내 문구가 매번 출력되므로, `save_students()`에 조용히 저장하는 선택지를 두면 좋습니다. 데이터가 커지면 매번 전체를 쓰는 비용도 고려해야 합니다.

### 문제 8

핵심 변경은 다음과 같습니다.

```python
class Student:
    def __init__(self, student_id, name, korean, english, math):
        self.student_id = student_id
        self.name = name
        self.korean = korean
        self.english = english
        self.math = math
    # total/average/grade는 그대로


def find_by_id(students, student_id):
    for student in students:
        if student.student_id == student_id:
            return student
    return None
```

해설: 중복 검사는 `find_by_id()`로 학번만 검사하므로 동명이인이 허용됩니다. 검색은 문제 2의 부분 일치로 후보를 보여 주고, 수정·삭제는 학번을 입력받아 대상을 확정합니다. CSV 머리글에도 `student_id` 열이 추가됩니다. "무엇이 대상을 유일하게 구분하는가"를 정하는 것이 데이터 설계의 핵심입니다.

### 문제 9

```python
import json


class Student:
    # __init__ 등은 기존과 동일
    def to_dict(self):
        return {"name": self.name, "korean": self.korean,
                "english": self.english, "math": self.math}

    @classmethod
    def from_dict(cls, data):
        return cls(data["name"], data["korean"],
                   data["english"], data["math"])


def save_students(students, file_name="grades.json"):
    data = [s.to_dict() for s in students]
    with open(file_name, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
    print(f"{len(students)}명의 정보를 {file_name}에 저장했습니다.")


def load_students(file_name="grades.json"):
    if not os.path.exists(file_name):
        print("저장 파일이 없어 빈 목록으로 시작합니다.")
        return []
    with open(file_name, encoding="utf-8") as f:
        data = json.load(f)
    students = [Student.from_dict(item) for item in data]
    print(f"{len(students)}명의 정보를 불러왔습니다.")
    return students
```

해설: 점수가 숫자로 저장되므로 `int()` 변환이 사라집니다. `ensure_ascii=False`를 넣어야 한글이 그대로 보입니다. 파일 전체가 깨졌을 때의 예외(`json.JSONDecodeError`) 처리까지 넣으면 더 완성도가 높습니다.

### 문제 10

종합 예제 2의 반복문에 월별 누적과 최대 지출 추적을 추가합니다.

```python
import csv
from collections import defaultdict

monthly = defaultdict(int)
biggest = None  # (금액, 날짜, 분류)
with open("expenses.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        try:
            amount = int(row["amount"])
        except ValueError:
            continue
        monthly[row["date"][:7]] += amount
        if biggest is None or amount > biggest[0]:
            biggest = (amount, row["date"], row["category"])

for month in sorted(monthly):
    print(f"{month}: {monthly[month]:,}원")
if biggest is not None:
    print(f"가장 큰 지출: {biggest[1]} {biggest[2]} {biggest[0]:,}원")
```

실행 결과:

```text
2026-12: 53,000원
가장 큰 지출: 2026-12-03 문화 15,000원
```

해설: 날짜 문자열의 앞 7자리(`2026-12`)가 월을 나타냅니다. 문자열 슬라이싱(4장)으로 간단히 월을 뽑을 수 있는 것은 날짜 형식을 `YYYY-MM-DD`로 통일했기 때문입니다. 데이터 형식의 일관성이 분석을 쉽게 만듭니다.

### 문제 11

도서관 프로그램의 설계 예시입니다. 주제가 달라도 표의 모양은 같습니다.

| 기능 | 규칙 |
|---|---|
| 도서 추가 | 제목·저자 입력, 대출 가능 상태로 등록 |
| 도서 목록 | 제목순 출력, 대출 여부 표시 |
| 대출 | 대출 가능한 책만, 대출자 이름 기록 |
| 반납 | 대출 중인 책만 반납 가능 |
| 저장·불러오기 | `books.csv`, 머리글 포함 |

| 함수 | 역할 | 반환값 |
|---|---|---|
| `add_book(books)` | 도서 추가 | 변경 여부 |
| `list_books(books)` | 목록 출력 | 없음 |
| `borrow_book(books)` | 대출 처리 | 변경 여부 |
| `return_book(books)` | 반납 처리 | 변경 여부 |
| `save_books(books)` / `load_books()` | CSV 저장·불러오기 | 없음 / 도서 리스트 |
| `main()` | 메뉴 루프 | 없음 |

해설: 최소 기능(추가·목록·저장)까지 먼저 완성해 실행한 뒤 대출·반납을 붙이는 순서가 중요합니다. 성적 관리의 `Student`가 `Book`으로, 점수 검증이 대출 가능 여부 검사로 바뀔 뿐 구조는 같습니다.

### 문제 12

문제는 세 가지입니다.

1. **머리글을 건너뛰지 않았습니다.** `name,korean,...` 줄까지 학생으로 들어갑니다.
2. **점수가 문자열입니다.** `row[1] + row[2] + row[3]`은 덧셈이 아니라 문자열 연결이라 정렬 기준이 엉뚱해지고, `/ 3`에서는 `TypeError`가 납니다.
3. **파일이 없을 때를 처리하지 않았습니다.** 첫 실행에서 `FileNotFoundError`로 프로그램이 죽습니다.

고친 코드:

```python
import csv
import os

students = []
if os.path.exists("grades.csv"):
    with open("grades.csv", newline="", encoding="utf-8") as f:
        reader = csv.reader(f)
        next(reader, None)  # 머리글 건너뛰기
        for row in reader:
            try:
                scores = [int(row[1]), int(row[2]), int(row[3])]
            except (ValueError, IndexError):
                continue
            students.append((row[0], scores))

students.sort(key=lambda item: sum(item[1]), reverse=True)
for name, scores in students:
    print(name, round(sum(scores) / 3, 1))
```

해설: 이 장의 `load_students()`가 왜 머리글 건너뛰기, `int()` 변환, 파일 존재 확인, 깨진 줄 건너뛰기를 모두 갖추었는지 이 문제로 확인할 수 있습니다. 방어 코드는 장식이 아니라 실제 실패 지점을 막는 장치입니다.
