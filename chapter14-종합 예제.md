# 14장. 종합 예제: 성적 관리 프로그램 완성하기

> 마지막 장입니다. 이 장에서는 새 문법을 거의 배우지 않습니다. 대신 1장부터 13장까지 배운 것을 하나의 완성형 프로그램으로 엮습니다. 메뉴를 고르고, 학생을 추가·검색·수정·삭제하고, 통계를 보고, 파일에 저장했다가 다시 불러오는 **학생 성적 관리 프로그램**을 단계별로 만들어 갑니다. 핵심은 "큰 프로그램을 어떻게 쪼개서 만드는가"입니다. 요구사항을 정리하고, 뼈대를 세우고, 한 단계씩 실행하며 확인하는 과정을 그대로 따라가 보세요.

- **강의 시간:** 1주 4시간 (50분 수업 + 10분 휴식 × 4교시 기준)
- **기준 버전:** Python 3.10 이상
- **준비물:** Python이 설치된 컴퓨터, 코드 편집기(VS Code 권장), 12·13장 자료
- **선수 지식:** 전 과정. 특히 8장 조건문, 9장 반복문, 10장 함수, 11장 예외 처리, 12장 파일 입출력, 13장 클래스

## 학습 목표

이 장을 마치면 다음을 할 수 있습니다.

1. 프로그램 요구사항을 기능 목록과 메뉴 구조로 정리할 수 있다.
2. 데이터 모델(클래스)과 파일 형식을 먼저 설계하고 코딩을 시작할 수 있다.
3. 큰 프로그램을 단계로 나누어, 각 단계를 실행·확인하며 완성할 수 있다.
4. 입력 검증 함수를 분리해 잘못된 입력에도 프로그램이 죽지 않게 만들 수 있다.
5. 객체 리스트를 검색·정렬·집계해 표와 통계로 출력할 수 있다.
6. CSV 파일로 데이터를 저장하고, 깨진 줄을 건너뛰며 불러올 수 있다.
7. 메뉴 루프와 `main()` 구조로 프로그램 전체 흐름을 제어할 수 있다.
8. 정상·경계·오류 입력으로 프로그램을 테스트하는 시나리오를 만들 수 있다.
9. 완성한 프로그램을 확장하는 방법을 스스로 계획할 수 있다.
10. 같은 설계 방법으로 다른 주제(카페 주문, 가계부)의 프로그램을 만들 수 있다.

## 4시간 강의 흐름

| 교시 | 내용 | 핵심 활동 |
|---|---|---|
| 1교시 | 14.1 완성 프로그램 미리 보기, 14.2 요구사항 분석과 설계, 14.3 뼈대와 `Student` 클래스 | 설계표 작성, 클래스 테스트 |
| 2교시 | 14.4 입력 검증과 추가, 14.5 목록·검색, 14.6 수정·삭제 | CRUD 기능 완성 |
| 3교시 | 14.7 통계, 14.8 파일 저장·불러오기, 14.9 메뉴 루프와 `main()`, 14.10 완성 코드 | 프로그램 완성, 실행 시나리오 테스트 |
| 4교시 | 14.11 테스트, 14.12 확장과 다듬기, 14.13 실전 패턴, 14.14 흔한 오류, 종합 예제·실습 | 카페 주문 프로그램, 확장 실습 |

> **강의 운영 팁:** 이 장은 완성 코드를 한 번에 보여 주면 효과가 없습니다. 각 단계마다 코드를 추가하고 바로 실행해 "지금 어디까지 동작하는가"를 확인하는 리듬을 유지하세요. 학생이 직접 타이핑하게 하되, 14.10의 완성 코드는 막혔을 때 비교하는 용도로만 열어 보게 하는 것이 좋습니다. 파일이 생성되는 위치(작업 폴더)를 처음에 한 번 확인시켜 두면 14.8에서 혼란이 줄어듭니다.

---

## 14.1 완성 프로그램 미리 보기

### 무엇을 만드는가

선생님이 반 학생들의 국어·영어·수학 점수를 관리하는 콘솔 프로그램입니다. 실행하면 저장된 데이터를 불러오고, 메뉴가 반복해서 나타납니다.

```text
3명의 정보를 불러왔습니다.

===== 학생 성적 관리 =====
1. 학생 추가   2. 전체 목록   3. 학생 검색
4. 점수 수정   5. 학생 삭제   6. 통계 보기
7. 파일 저장   0. 종료
메뉴 선택:
```

전체 목록을 고르면 석차순 표가 나옵니다.

```text
석차    이름           국어   영어   수학    총점      평균  등급
--------------------------------------------------------
1     이영희          95   92   98   285    95.0  A
2     홍길동          90   85   88   263    87.7  B
3     김철수          70   75   80   225    75.0  C
```

통계를 고르면 반 전체의 요약이 나옵니다.

```text
학생 수: 3명
전체 평균: 85.9
최고 평균: 이영희 (95.0)
최저 평균: 김철수 (75.0)
국어 평균: 85.0
영어 평균: 84.0
수학 평균: 88.7
등급 분포: A 1명, B 1명, C 1명, D 0명, F 0명
```

### 기능 명세

만들기 전에 기능을 문장으로 적어 둡니다. 이것이 **요구사항 명세**의 축소판입니다.

| 번호 | 기능 | 규칙 |
|---|---|---|
| 1 | 학생 추가 | 이름 중복 불가, 점수는 0~100 정수만 허용 |
| 2 | 전체 목록 | 총점 내림차순 석차, 평균 소수 첫째 자리, 등급 표시 |
| 3 | 학생 검색 | 이름이 정확히 일치하는 학생 1명 출력, 없으면 안내 |
| 4 | 점수 수정 | 기존 점수를 보여 주고 세 과목을 다시 입력 |
| 5 | 학생 삭제 | 삭제 전 `y/n` 확인 |
| 6 | 통계 보기 | 전체·과목별 평균, 최고·최저, 등급 분포 |
| 7 | 파일 저장 | `grades.csv`에 머리글과 함께 저장 |
| 0 | 종료 | 저장하지 않은 변경이 있으면 저장 여부 확인 |

등급 기준은 평균 90 이상 A, 80 이상 B, 70 이상 C, 60 이상 D, 그 미만 F입니다. 프로그램 시작 시 `grades.csv`가 있으면 자동으로 불러오고, 없으면 빈 목록으로 시작합니다.

### 어느 장의 내용이 어디에 쓰이는가

| 프로그램 요소 | 사용한 장 |
|---|---|
| `print()`와 f-string 표 출력 | 1장, 5장 |
| 변수·상수, 자료형 | 2장 |
| 총점·평균·등급 계산, 비교·논리 연산 | 3장, 8장 |
| 이름 문자열 처리(`strip()`, `lower()`) | 4장 |
| `input()`과 형 변환 | 5장 |
| 학생 리스트, 정렬 | 6장 |
| 딕셔너리(과목 이름표), 튜플(과목 목록) | 7장 |
| 메뉴 분기, 등급 판정 | 8장 |
| 메뉴 루프, 입력 검증 루프 | 9장 |
| 기능별 함수 분리 | 10장 |
| `csv`, `os`, `collections` 모듈, 예외 처리 | 11장 |
| 파일 저장·불러오기 | 12장 |
| `Student` 클래스 | 13장 |

새로 배우는 것은 거의 없습니다. 종합 예제의 어려움은 문법이 아니라 **조합**에 있습니다.

## 14.2 요구사항 분석과 설계

코드를 쓰기 전에 세 가지를 정합니다. 데이터, 파일 형식, 함수 목록입니다.

### 데이터 설계

학생 한 명은 13장의 `Student` 클래스로 표현합니다. 속성 네 개(이름, 국어, 영어, 수학)와, 데이터에서 계산되는 값(총점, 평균, 등급)은 메서드로 둡니다. 반 전체는 `Student` 객체들의 리스트 `students`입니다.

```text
students = [Student("홍길동", 90, 85, 88), Student("김철수", 70, 75, 80), ...]
```

이름이 학생을 구분하는 기준이므로, 같은 이름은 등록할 수 없게 합니다. 동명이인이 필요해지면 학번 같은 고유 번호를 추가해야 하는데, 이는 14.12의 확장 과제입니다.

### 파일 형식 설계

저장은 12장의 CSV를 씁니다. 첫 줄은 머리글, 이후 한 줄에 학생 한 명입니다.

```text
name,korean,english,math
홍길동,90,85,88
김철수,70,75,80
이영희,95,92,98
```

머리글을 두면 엑셀에서 열어도 각 열의 뜻이 보이고, 나중에 열을 추가할 때도 구분이 쉽습니다. 불러올 때는 머리글을 건너뛰고, 형식이 깨진 줄은 건너뛰며 개수만 알려 줍니다. 파일이 손상됐다고 프로그램 전체가 죽으면 안 되기 때문입니다.

### 함수 목록 설계

기능 하나에 함수 하나를 대응시킵니다. 각 함수가 무엇을 받고 무엇을 반환하는지 먼저 정하면, 함수끼리 엉키지 않습니다.

| 함수 | 역할 | 반환값 |
|---|---|---|
| `input_score(label)` | 0~100 점수를 검증하며 입력 | 점수(int) |
| `find_student(students, name)` | 이름으로 학생 검색 | `Student` 또는 `None` |
| `add_student(students)` | 학생 추가 | 변경 여부(bool) |
| `list_students(students)` | 석차순 표 출력 | 없음 |
| `search_student(students)` | 한 명 검색·출력 | 없음 |
| `update_student(students)` | 점수 수정 | 변경 여부(bool) |
| `delete_student(students)` | 확인 후 삭제 | 변경 여부(bool) |
| `show_statistics(students)` | 통계 출력 | 없음 |
| `save_students(students)` | CSV 저장 | 없음 |
| `load_students()` | CSV 불러오기 | 학생 리스트 |
| `print_menu()` | 메뉴 출력 | 없음 |
| `main()` | 전체 흐름 제어 | 없음 |

추가·수정·삭제가 변경 여부를 반환하는 이유는 종료 시 "저장하지 않은 변경"을 알려 주기 위해서입니다. `main()`이 이 값을 모아 `changed` 플래그를 관리합니다.

### 개발 순서

한 번에 다 쓰지 않고, 실행 가능한 상태를 유지하며 키웁니다.

1. 상수와 `Student` 클래스 → 객체를 만들어 출력해 본다.
2. 입력 검증과 추가 → 임시 코드로 추가해 본다.
3. 목록·검색·수정·삭제 → 샘플 데이터로 확인한다.
4. 통계 → 손으로 계산한 값과 비교한다.
5. 저장·불러오기 → 파일을 열어 눈으로 확인한다.
6. 메뉴 루프와 `main()` → 전체 시나리오를 실행한다.

이 순서를 지키면 오류가 나도 "방금 추가한 부분"만 보면 됩니다.

## 14.3 1단계: 뼈대와 `Student` 클래스

파일 이름은 `grade_program.py`로 합니다. 맨 위에는 문서 문자열(docstring)과 import, 상수를 둡니다.

```python
"""학생 성적 관리 프로그램 (14장 종합 예제 완성본)."""
import csv
import os
from collections import Counter

FILE_NAME = "grades.csv"
SUBJECTS = ("korean", "english", "math")
SUBJECT_LABELS = {"korean": "국어", "english": "영어", "math": "수학"}
```

- 파일 이름과 과목 목록을 상수로 빼 두면, 나중에 바꿀 때 한 곳만 고치면 됩니다.
- `SUBJECTS`는 속성 이름이자 CSV 열 이름입니다. `SUBJECT_LABELS`는 화면 표시용 한글 이름입니다. 내부 이름과 표시 이름을 분리하는 것이 핵심입니다.
- 과목이 늘어나면 이 두 상수와 `Student` 속성만 손대면 되는 구조를 목표로 합니다.

이어서 `Student` 클래스를 정의합니다.

```python
class Student:
    """학생 한 명의 이름과 세 과목 점수를 담는 클래스."""

    def __init__(self, name, korean, english, math):
        self.name = name
        self.korean = korean
        self.english = english
        self.math = math

    def total(self):
        return self.korean + self.english + self.math

    def average(self):
        return self.total() / len(SUBJECTS)

    def grade(self):
        avg = self.average()
        if avg >= 90:
            return "A"
        if avg >= 80:
            return "B"
        if avg >= 70:
            return "C"
        if avg >= 60:
            return "D"
        return "F"
```

`average()`에서 3으로 나누지 않고 `len(SUBJECTS)`로 나눈 점에 주목하세요. 과목 수가 바뀌어도 이 메서드는 그대로입니다. `grade()`는 8장에서 배운 대로 큰 값부터 검사하므로 `elif` 없이 조기 반환으로 짧게 쓸 수 있습니다.

파일 저장과 출력을 위한 메서드도 클래스 안에 둡니다. "학생을 한 줄로 바꾸는 법"은 학생 자신이 가장 잘 알기 때문입니다.

```python
    def to_row(self):
        return [self.name, self.korean, self.english, self.math]

    @classmethod
    def from_row(cls, row):
        return cls(row[0], int(row[1]), int(row[2]), int(row[3]))

    def __str__(self):
        return (f"{self.name} | 국어 {self.korean} 영어 {self.english} "
                f"수학 {self.math} | 평균 {self.average():.1f} ({self.grade()})")
```

- `to_row()`는 CSV 한 줄이 될 리스트를 만듭니다.
- `from_row()`는 반대로 CSV 한 줄(문자열 리스트)에서 `Student`를 만듭니다. 객체가 아직 없는 상태에서 호출하므로 `@classmethod`로 만들고, 첫 매개변수 `cls`로 클래스를 받습니다. 13장의 정적 메서드와 비슷한 자리입니다.
- CSV에서 읽은 점수는 문자열이므로 `int()` 변환을 여기서 책임집니다. 변환이 실패하면 `ValueError`가 나는데, 이 예외는 불러오기 쪽에서 잡습니다.

여기까지 쓰고 바로 테스트합니다. 파일 끝에 임시 테스트 코드를 붙여 실행해 보세요.

```python
hong = Student("홍길동", 90, 85, 88)
print(hong)
print(hong.total(), round(hong.average(), 1), hong.grade())
print(hong.to_row())
kim = Student.from_row(["김철수", "70", "75", "80"])
print(kim)
```

실행 결과:

```text
홍길동 | 국어 90 영어 85 수학 88 | 평균 87.7 (B)
263 87.7 B
['홍길동', 90, 85, 88]
김철수 | 국어 70 영어 75 수학 80 | 평균 75.0 (C)
```

평균 87.7은 B, 75.0은 C로 등급 경계도 맞습니다. 확인이 끝나면 임시 테스트 코드는 지웁니다. 이렇게 작은 단위로 확인하는 습관이 큰 프로그램에서 시간을 아낍니다.

## 14.4 2단계: 입력 검증과 학생 추가

### 점수 입력 검증 함수

사용자 입력은 믿을 수 없습니다. 숫자가 아닌 값, 범위 밖의 값이 들어와도 프로그램이 죽지 않고 다시 물어야 합니다. 9장의 입력 검증 루프와 11장의 예외 처리를 합친 함수입니다.

```python
def input_score(label):
    """0~100 사이의 정수 점수를 입력받을 때까지 반복한다."""
    while True:
        text = input(f"{label} 점수 (0~100): ").strip()
        try:
            score = int(text)
        except ValueError:
            print("숫자로 입력해 주세요.")
            continue
        if 0 <= score <= 100:
            return score
        print("0부터 100 사이로 입력해 주세요.")
```

- `int(text)`가 실패하면 `ValueError`를 잡아 안내하고 `continue`로 다시 묻습니다.
- 변환에 성공해도 범위를 검사합니다. 3장의 연쇄 비교 `0 <= score <= 100`을 씁니다.
- 올바른 값이 들어올 때만 `return`하므로, 이 함수를 호출하는 쪽은 결과를 그대로 믿을 수 있습니다.

실행해 보면 이렇습니다.

```text
국어 점수 (0~100): abc
숫자로 입력해 주세요.
국어 점수 (0~100): 105
0부터 100 사이로 입력해 주세요.
국어 점수 (0~100): 90
```

검증을 함수로 분리한 덕분에 추가와 수정에서 같은 코드를 재사용합니다. 검증 규칙이 바뀌어도 고칠 곳은 한 곳입니다.

### 이름으로 찾기

검색·수정·삭제·추가(중복 검사)가 모두 "이름으로 학생 찾기"를 필요로 합니다. 이것도 함수로 분리합니다.

```python
def find_student(students, name):
    """이름이 일치하는 학생을 찾아 반환하고, 없으면 None을 반환한다."""
    for student in students:
        if student.name == name:
            return student
    return None
```

찾으면 그 객체를, 끝까지 없으면 `None`을 반환합니다. 호출하는 쪽은 `if student is None:`으로 확인합니다. 2장에서 배운 대로 `None` 비교는 `is`를 씁니다.

### 학생 추가

```python
def add_student(students):
    name = input("학생 이름: ").strip()
    if not name:
        print("이름을 입력해야 합니다.")
        return False
    if find_student(students, name) is not None:
        print(f"{name} 학생은 이미 등록되어 있습니다.")
        return False
    scores = [input_score(SUBJECT_LABELS[s]) for s in SUBJECTS]
    students.append(Student(name, *scores))
    print(f"{name} 학생을 추가했습니다.")
    return True
```

읽는 순서대로 짚어 봅시다.

1. `strip()`으로 앞뒤 공백을 제거합니다. 빈 이름이면 추가하지 않고 `False`(변경 없음)를 반환합니다.
2. 같은 이름이 이미 있으면 중복 등록을 막습니다.
3. 리스트 컴프리헨션으로 과목 순서대로 점수를 입력받습니다. `SUBJECT_LABELS[s]`가 "국어", "영어", "수학" 안내 문구를 만듭니다.
4. `Student(name, *scores)`에서 `*`는 리스트를 풀어 인자로 전달합니다(10장). 즉 `Student(name, scores[0], scores[1], scores[2])`와 같습니다.
5. 실제로 추가했을 때만 `True`를 반환합니다.

임시 테스트로 확인합니다.

```python
students = []
add_student(students)
add_student(students)   # 같은 이름을 다시 넣어 보기
print(students[0])
```

실행 결과(입력 포함):

```text
학생 이름: 홍길동
국어 점수 (0~100): 90
영어 점수 (0~100): 85
수학 점수 (0~100): 88
홍길동 학생을 추가했습니다.
학생 이름: 홍길동
홍길동 학생은 이미 등록되어 있습니다.
홍길동 | 국어 90 영어 85 수학 88 | 평균 87.7 (B)
```

중복 검사가 점수를 묻기 전에 동작하는 점이 중요합니다. 다 입력받은 뒤에 거부하면 사용자의 수고가 헛됩니다.

## 14.5 3단계: 전체 목록과 검색

### 석차순 표 출력

```python
def list_students(students):
    if not students:
        print("등록된 학생이 없습니다.")
        return
    ranked = sorted(students, key=lambda s: s.total(), reverse=True)
    print(f"{'석차':<6}{'이름':<10}{'국어':>5}{'영어':>5}{'수학':>5}{'총점':>6}{'평균':>8}  등급")
    print("-" * 56)
    for rank, s in enumerate(ranked, start=1):
        print(f"{rank:<6}{s.name:<10}{s.korean:>5}{s.english:>5}{s.math:>5}"
              f"{s.total():>6}{s.average():>8.1f}  {s.grade()}")
```

- 빈 리스트 검사를 먼저 합니다. 이 "빈 경우 먼저 처리하고 반환"하는 모양은 이 프로그램 곳곳에 나옵니다.
- `sorted()`는 원본 `students`를 건드리지 않고 정렬된 새 리스트를 만듭니다(6장). 등록 순서를 유지한 채 석차만 따로 보는 것입니다. `key=lambda s: s.total()`은 "총점을 기준으로 비교하라"는 뜻이고, `reverse=True`로 내림차순을 만듭니다.
- `enumerate(ranked, start=1)`이 석차를 1부터 매깁니다(9장).
- f-string의 `<`(왼쪽 정렬), `>`(오른쪽 정렬), `.1f`(소수 첫째 자리)는 5장에서 배운 서식입니다. 숫자는 오른쪽 정렬해야 자릿수가 맞아 보입니다.

샘플 데이터로 테스트합니다.

```python
students = [Student("홍길동", 90, 85, 88),
            Student("김철수", 70, 75, 80),
            Student("이영희", 95, 92, 98)]
list_students(students)
list_students([])
```

실행 결과:

```text
석차    이름           국어   영어   수학    총점      평균  등급
--------------------------------------------------------
1     이영희          95   92   98   285    95.0  A
2     홍길동          90   85   88   263    87.7  B
3     김철수          70   75   80   225    75.0  C
등록된 학생이 없습니다.
```

한글은 영문보다 폭이 넓어 머리글과 열이 완전히 맞지는 않지만, 행끼리는 일정하게 정렬됩니다. 콘솔 표에서 흔히 만나는 한계로, 정확한 정렬이 필요하면 실습 문제 4의 방법을 씁니다.

### 학생 검색

```python
def search_student(students):
    name = input("검색할 이름: ").strip()
    student = find_student(students, name)
    if student is None:
        print(f"{name} 학생을 찾을 수 없습니다.")
    else:
        print(student)
```

`print(student)`는 13장에서 정의한 `__str__`을 부릅니다. 출력 형식을 클래스에 맡긴 덕분에 검색 코드는 세 줄로 끝납니다.

## 14.6 4단계: 점수 수정과 학생 삭제

### 점수 수정

```python
def update_student(students):
    name = input("수정할 학생 이름: ").strip()
    student = find_student(students, name)
    if student is None:
        print(f"{name} 학생을 찾을 수 없습니다.")
        return False
    print(f"현재: {student}")
    for subject in SUBJECTS:
        setattr(student, subject, input_score(SUBJECT_LABELS[subject]))
    print(f"수정 완료: {student}")
    return True
```

여기서 처음 보는 `setattr()`이 나옵니다. `setattr(student, "korean", 95)`는 `student.korean = 95`와 같습니다. 속성 이름이 변수(`subject`)에 들어 있을 때 쓰는 도구입니다. 과목 이름을 코드에 직접 나열하지 않고 `SUBJECTS`를 순회하므로, 과목이 늘어도 이 함수는 그대로입니다.

수정 전에 현재 값을 보여 주는 것도 중요합니다. 사용자는 무엇을 바꾸는지 확인하고 입력할 수 있습니다.

실행 예:

```text
수정할 학생 이름: 김철수
현재: 김철수 | 국어 70 영어 75 수학 80 | 평균 75.0 (C)
국어 점수 (0~100): 78
영어 점수 (0~100): 82
수학 점수 (0~100): 85
수정 완료: 김철수 | 국어 78 영어 82 수학 85 | 평균 81.7 (B)
```

### 학생 삭제

```python
def delete_student(students):
    name = input("삭제할 학생 이름: ").strip()
    student = find_student(students, name)
    if student is None:
        print(f"{name} 학생을 찾을 수 없습니다.")
        return False
    answer = input(f"{name} 학생을 정말 삭제할까요? (y/n): ").strip().lower()
    if answer != "y":
        print("삭제를 취소했습니다.")
        return False
    students.remove(student)
    print(f"{name} 학생을 삭제했습니다.")
    return True
```

- 삭제는 되돌리기 어려운 동작이므로 확인을 받습니다. `lower()`로 대문자 `Y`도 받아 줍니다.
- `y`가 아닌 모든 입력은 취소로 처리합니다. "확실히 동의할 때만 실행"이 안전한 기본값입니다.
- `students.remove(student)`는 그 객체를 리스트에서 제거합니다. 객체가 리스트에 있음이 `find_student`로 보장되므로 오류가 나지 않습니다.

여기까지가 데이터의 추가(Create)·조회(Read)·수정(Update)·삭제(Delete), 이른바 **CRUD**입니다. 대부분의 관리 프로그램은 이 네 가지의 변형입니다.

## 14.7 5단계: 통계 보기

```python
def show_statistics(students):
    if not students:
        print("등록된 학생이 없습니다.")
        return
    averages = [s.average() for s in students]
    best = max(students, key=lambda s: s.average())
    worst = min(students, key=lambda s: s.average())
    print(f"학생 수: {len(students)}명")
    print(f"전체 평균: {sum(averages) / len(averages):.1f}")
    print(f"최고 평균: {best.name} ({best.average():.1f})")
    print(f"최저 평균: {worst.name} ({worst.average():.1f})")
    for subject in SUBJECTS:
        scores = [getattr(s, subject) for s in students]
        print(f"{SUBJECT_LABELS[subject]} 평균: {sum(scores) / len(scores):.1f}")
    counts = Counter(s.grade() for s in students)
    distribution = ", ".join(f"{g} {counts.get(g, 0)}명" for g in "ABCDF")
    print(f"등급 분포: {distribution}")
```

새로 짚을 점은 세 가지입니다.

1. `max(students, key=lambda s: s.average())`는 평균이 가장 큰 **학생 객체**를 반환합니다. 값만이 아니라 누구인지까지 알 수 있습니다.
2. `getattr(s, subject)`는 `setattr`의 반대입니다. `getattr(s, "korean")`은 `s.korean`과 같습니다. 과목별 평균을 과목 이름 나열 없이 구합니다.
3. `Counter`(11장)는 등급별 개수를 셉니다. `counts.get(g, 0)`으로 해당 등급이 한 명도 없을 때 0을 표시합니다. 문자열 `"ABCDF"`를 순회해 A부터 F까지 빠짐없이 출력하는 점도 봐 두세요.

앞의 샘플 데이터로 실행하면 14.1에서 본 통계가 그대로 나옵니다. 손으로 검산해 봅시다. 전체 평균은 (87.7 + 75.0 + 95.0) / 3 ≈ 85.9, 국어 평균은 (90 + 70 + 95) / 3 = 85.0으로 맞습니다. 통계 코드는 이렇게 작은 데이터로 검산하는 습관이 중요합니다.

## 14.8 6단계: 파일 저장과 불러오기

12장의 CSV를 그대로 씁니다. 저장과 불러오기를 함수로 분리하고, 파일 이름은 기본값 인자로 둡니다. 테스트할 때 다른 파일 이름을 넘길 수 있어 편리합니다.

### 저장

```python
def save_students(students, file_name=FILE_NAME):
    with open(file_name, "w", newline="", encoding="utf-8") as f:
        writer = csv.writer(f)
        writer.writerow(["name", *SUBJECTS])
        for student in students:
            writer.writerow(student.to_row())
    print(f"{len(students)}명의 정보를 {file_name}에 저장했습니다.")
```

- `"w"` 모드는 기존 내용을 덮어씁니다. 전체 목록을 한 번에 다시 쓰는 방식이므로 덮어쓰기가 맞습니다.
- `newline=""`와 `encoding="utf-8"`은 12장의 규칙 그대로입니다.
- 머리글 `["name", *SUBJECTS]`는 `["name", "korean", "english", "math"]`가 됩니다.

### 불러오기

```python
def load_students(file_name=FILE_NAME):
    if not os.path.exists(file_name):
        print("저장 파일이 없어 빈 목록으로 시작합니다.")
        return []
    students = []
    skipped = 0
    with open(file_name, newline="", encoding="utf-8") as f:
        reader = csv.reader(f)
        next(reader, None)  # 머리글 건너뛰기
        for row in reader:
            try:
                students.append(Student.from_row(row))
            except (ValueError, IndexError):
                skipped += 1
    print(f"{len(students)}명의 정보를 불러왔습니다.")
    if skipped:
        print(f"형식이 잘못된 {skipped}줄은 건너뛰었습니다.")
    return students
```

설계에서 정한 규칙이 코드에 그대로 드러납니다.

1. 파일이 없으면 오류가 아니라 빈 목록으로 시작합니다. 첫 실행에서 당연히 일어나는 일이기 때문입니다.
2. `next(reader, None)`으로 머리글 한 줄을 건너뜁니다. 두 번째 인자 `None`은 파일이 비어 있어도 오류가 나지 않게 합니다.
3. 점수가 숫자가 아니거나(`ValueError`) 열이 모자란(`IndexError`) 줄은 건너뛰고 셉니다. 한 줄이 깨졌다고 전체를 잃지 않습니다.

저장 후 파일 내용을 직접 열어 확인하는 것도 테스트입니다.

```text
name,korean,english,math
홍길동,90,85,88
김철수,70,75,80
이영희,95,92,98
```

깨진 줄 처리도 확인해 봅시다. 파일에 `박민수,90,점수없음,80` 같은 줄을 손으로 넣어 다시 실행하면, 그 줄만 건너뛰고 나머지가 불러와져야 합니다.

## 14.9 7단계: 메뉴 루프와 `main()`

마지막으로 전체 흐름을 잇습니다.

```python
def print_menu():
    print("\n===== 학생 성적 관리 =====")
    print("1. 학생 추가   2. 전체 목록   3. 학생 검색")
    print("4. 점수 수정   5. 학생 삭제   6. 통계 보기")
    print("7. 파일 저장   0. 종료")


def main():
    students = load_students()
    changed = False
    while True:
        print_menu()
        choice = input("메뉴 선택: ").strip()
        if choice == "1":
            changed = add_student(students) or changed
        elif choice == "2":
            list_students(students)
        elif choice == "3":
            search_student(students)
        elif choice == "4":
            changed = update_student(students) or changed
        elif choice == "5":
            changed = delete_student(students) or changed
        elif choice == "6":
            show_statistics(students)
        elif choice == "7":
            save_students(students)
            changed = False
        elif choice == "0":
            if changed:
                answer = input("저장하지 않은 변경이 있습니다. 저장할까요? (y/n): ")
                if answer.strip().lower() == "y":
                    save_students(students)
            print("프로그램을 종료합니다.")
            break
        else:
            print("0부터 7 사이의 메뉴 번호를 입력해 주세요.")


if __name__ == "__main__":
    main()
```

구조를 읽어 봅시다.

- 시작하자마자 `load_students()`로 이전 데이터를 불러옵니다.
- 메뉴 선택은 문자열로 비교합니다. `int()`로 변환하면 숫자가 아닌 입력에서 예외가 나지만, 문자열 비교는 어떤 입력에도 안전하고 `else`에서 안내할 수 있습니다.
- `changed = add_student(students) or changed`는 "이번에 바뀌었거나, 이전에 이미 바뀐 상태면 True"라는 뜻입니다. 한 번 `True`가 되면 저장하기 전까지 유지됩니다.
- 저장을 하면 `changed`를 `False`로 되돌리고, 종료할 때 `changed`가 남아 있으면 저장 여부를 묻습니다. 데이터를 잃는 사고를 막는 장치입니다.
- `if __name__ == "__main__":`은 11장의 패턴입니다. 이 파일을 모듈로 불러와 함수만 테스트할 수도 있게 합니다.

## 14.10 완성 코드 전체

지금까지 만든 조각을 하나의 파일 `grade_program.py`로 합친 완성본입니다. 단계별로 따라온 코드와 같은지 비교해 보세요.

```python
"""학생 성적 관리 프로그램 (14장 종합 예제 완성본)."""
import csv
import os
from collections import Counter

FILE_NAME = "grades.csv"
SUBJECTS = ("korean", "english", "math")
SUBJECT_LABELS = {"korean": "국어", "english": "영어", "math": "수학"}


class Student:
    """학생 한 명의 이름과 세 과목 점수를 담는 클래스."""

    def __init__(self, name, korean, english, math):
        self.name = name
        self.korean = korean
        self.english = english
        self.math = math

    def total(self):
        return self.korean + self.english + self.math

    def average(self):
        return self.total() / len(SUBJECTS)

    def grade(self):
        avg = self.average()
        if avg >= 90:
            return "A"
        if avg >= 80:
            return "B"
        if avg >= 70:
            return "C"
        if avg >= 60:
            return "D"
        return "F"

    def to_row(self):
        return [self.name, self.korean, self.english, self.math]

    @classmethod
    def from_row(cls, row):
        return cls(row[0], int(row[1]), int(row[2]), int(row[3]))

    def __str__(self):
        return (f"{self.name} | 국어 {self.korean} 영어 {self.english} "
                f"수학 {self.math} | 평균 {self.average():.1f} ({self.grade()})")


def input_score(label):
    """0~100 사이의 정수 점수를 입력받을 때까지 반복한다."""
    while True:
        text = input(f"{label} 점수 (0~100): ").strip()
        try:
            score = int(text)
        except ValueError:
            print("숫자로 입력해 주세요.")
            continue
        if 0 <= score <= 100:
            return score
        print("0부터 100 사이로 입력해 주세요.")


def find_student(students, name):
    """이름이 일치하는 학생을 찾아 반환하고, 없으면 None을 반환한다."""
    for student in students:
        if student.name == name:
            return student
    return None


def add_student(students):
    name = input("학생 이름: ").strip()
    if not name:
        print("이름을 입력해야 합니다.")
        return False
    if find_student(students, name) is not None:
        print(f"{name} 학생은 이미 등록되어 있습니다.")
        return False
    scores = [input_score(SUBJECT_LABELS[s]) for s in SUBJECTS]
    students.append(Student(name, *scores))
    print(f"{name} 학생을 추가했습니다.")
    return True


def list_students(students):
    if not students:
        print("등록된 학생이 없습니다.")
        return
    ranked = sorted(students, key=lambda s: s.total(), reverse=True)
    print(f"{'석차':<6}{'이름':<10}{'국어':>5}{'영어':>5}{'수학':>5}{'총점':>6}{'평균':>8}  등급")
    print("-" * 56)
    for rank, s in enumerate(ranked, start=1):
        print(f"{rank:<6}{s.name:<10}{s.korean:>5}{s.english:>5}{s.math:>5}"
              f"{s.total():>6}{s.average():>8.1f}  {s.grade()}")


def search_student(students):
    name = input("검색할 이름: ").strip()
    student = find_student(students, name)
    if student is None:
        print(f"{name} 학생을 찾을 수 없습니다.")
    else:
        print(student)


def update_student(students):
    name = input("수정할 학생 이름: ").strip()
    student = find_student(students, name)
    if student is None:
        print(f"{name} 학생을 찾을 수 없습니다.")
        return False
    print(f"현재: {student}")
    for subject in SUBJECTS:
        setattr(student, subject, input_score(SUBJECT_LABELS[subject]))
    print(f"수정 완료: {student}")
    return True


def delete_student(students):
    name = input("삭제할 학생 이름: ").strip()
    student = find_student(students, name)
    if student is None:
        print(f"{name} 학생을 찾을 수 없습니다.")
        return False
    answer = input(f"{name} 학생을 정말 삭제할까요? (y/n): ").strip().lower()
    if answer != "y":
        print("삭제를 취소했습니다.")
        return False
    students.remove(student)
    print(f"{name} 학생을 삭제했습니다.")
    return True


def show_statistics(students):
    if not students:
        print("등록된 학생이 없습니다.")
        return
    averages = [s.average() for s in students]
    best = max(students, key=lambda s: s.average())
    worst = min(students, key=lambda s: s.average())
    print(f"학생 수: {len(students)}명")
    print(f"전체 평균: {sum(averages) / len(averages):.1f}")
    print(f"최고 평균: {best.name} ({best.average():.1f})")
    print(f"최저 평균: {worst.name} ({worst.average():.1f})")
    for subject in SUBJECTS:
        scores = [getattr(s, subject) for s in students]
        print(f"{SUBJECT_LABELS[subject]} 평균: {sum(scores) / len(scores):.1f}")
    counts = Counter(s.grade() for s in students)
    distribution = ", ".join(f"{g} {counts.get(g, 0)}명" for g in "ABCDF")
    print(f"등급 분포: {distribution}")


def save_students(students, file_name=FILE_NAME):
    with open(file_name, "w", newline="", encoding="utf-8") as f:
        writer = csv.writer(f)
        writer.writerow(["name", *SUBJECTS])
        for student in students:
            writer.writerow(student.to_row())
    print(f"{len(students)}명의 정보를 {file_name}에 저장했습니다.")


def load_students(file_name=FILE_NAME):
    if not os.path.exists(file_name):
        print("저장 파일이 없어 빈 목록으로 시작합니다.")
        return []
    students = []
    skipped = 0
    with open(file_name, newline="", encoding="utf-8") as f:
        reader = csv.reader(f)
        next(reader, None)  # 머리글 건너뛰기
        for row in reader:
            try:
                students.append(Student.from_row(row))
            except (ValueError, IndexError):
                skipped += 1
    print(f"{len(students)}명의 정보를 불러왔습니다.")
    if skipped:
        print(f"형식이 잘못된 {skipped}줄은 건너뛰었습니다.")
    return students


def print_menu():
    print("\n===== 학생 성적 관리 =====")
    print("1. 학생 추가   2. 전체 목록   3. 학생 검색")
    print("4. 점수 수정   5. 학생 삭제   6. 통계 보기")
    print("7. 파일 저장   0. 종료")


def main():
    students = load_students()
    changed = False
    while True:
        print_menu()
        choice = input("메뉴 선택: ").strip()
        if choice == "1":
            changed = add_student(students) or changed
        elif choice == "2":
            list_students(students)
        elif choice == "3":
            search_student(students)
        elif choice == "4":
            changed = update_student(students) or changed
        elif choice == "5":
            changed = delete_student(students) or changed
        elif choice == "6":
            show_statistics(students)
        elif choice == "7":
            save_students(students)
            changed = False
        elif choice == "0":
            if changed:
                answer = input("저장하지 않은 변경이 있습니다. 저장할까요? (y/n): ")
                if answer.strip().lower() == "y":
                    save_students(students)
            print("프로그램을 종료합니다.")
            break
        else:
            print("0부터 7 사이의 메뉴 번호를 입력해 주세요.")


if __name__ == "__main__":
    main()
```

## 14.11 실행 시나리오와 테스트

완성했으면 정해진 순서대로 실행해 보는 **테스트 시나리오**를 돌립니다. 아래는 저장 파일이 없는 상태에서 시작하는 전체 흐름입니다. 메뉴가 반복 출력되는 부분은 줄여서 표시했습니다.

```text
저장 파일이 없어 빈 목록으로 시작합니다.

===== 학생 성적 관리 =====
1. 학생 추가   2. 전체 목록   3. 학생 검색
4. 점수 수정   5. 학생 삭제   6. 통계 보기
7. 파일 저장   0. 종료
메뉴 선택: 1
학생 이름: 홍길동
국어 점수 (0~100): 90
영어 점수 (0~100): 85
수학 점수 (0~100): 88
홍길동 학생을 추가했습니다.
(메뉴 반복)
메뉴 선택: 1
학생 이름: 김철수
국어 점수 (0~100): 70
영어 점수 (0~100): abc
숫자로 입력해 주세요.
영어 점수 (0~100): 75
수학 점수 (0~100): 105
0부터 100 사이로 입력해 주세요.
수학 점수 (0~100): 80
김철수 학생을 추가했습니다.
(메뉴 반복)
메뉴 선택: 1
학생 이름: 이영희
국어 점수 (0~100): 95
영어 점수 (0~100): 92
수학 점수 (0~100): 98
이영희 학생을 추가했습니다.
(메뉴 반복)
메뉴 선택: 2
석차    이름           국어   영어   수학    총점      평균  등급
--------------------------------------------------------
1     이영희          95   92   98   285    95.0  A
2     홍길동          90   85   88   263    87.7  B
3     김철수          70   75   80   225    75.0  C
(메뉴 반복)
메뉴 선택: 6
학생 수: 3명
전체 평균: 85.9
최고 평균: 이영희 (95.0)
최저 평균: 김철수 (75.0)
국어 평균: 85.0
영어 평균: 84.0
수학 평균: 88.7
등급 분포: A 1명, B 1명, C 1명, D 0명, F 0명
(메뉴 반복)
메뉴 선택: 7
3명의 정보를 grades.csv에 저장했습니다.
(메뉴 반복)
메뉴 선택: 0
프로그램을 종료합니다.
```

프로그램을 다시 실행하면 저장한 데이터가 불러와집니다.

```text
3명의 정보를 불러왔습니다.
```

### 테스트 체크리스트

정상 동작만 확인하면 절반만 테스트한 것입니다. 경계값과 잘못된 입력을 일부러 넣어 보세요.

| 종류 | 확인할 것 | 기대 결과 |
|---|---|---|
| 정상 | 학생 추가 후 목록·통계 | 석차와 평균이 손계산과 일치 |
| 정상 | 저장 후 재실행 | 같은 목록이 불러와짐 |
| 경계 | 점수 0과 100 입력 | 그대로 등록됨 |
| 경계 | 평균 정확히 90.0 | A 등급 |
| 경계 | 학생 0명에서 목록·통계 | "등록된 학생이 없습니다" 안내 |
| 오류 | 점수에 `abc`, `105`, `-1` | 안내 후 다시 입력받음 |
| 오류 | 없는 이름 검색·수정·삭제 | "찾을 수 없습니다" 안내 |
| 오류 | 이미 있는 이름 추가 | 중복 안내, 점수는 묻지 않음 |
| 오류 | 메뉴에 `9`, `가` 입력 | 안내 후 메뉴로 복귀 |
| 오류 | 저장 없이 종료 | 저장 여부 확인 |
| 오류 | CSV에 깨진 줄 삽입 후 실행 | 그 줄만 건너뛰고 불러옴 |

이 표를 하나씩 통과하면, 프로그램이 "내가 생각한 대로"가 아니라 "사용자가 어떻게 써도" 동작한다는 확신이 생깁니다.

## 14.12 코드 다듬기와 확장

완성한 뒤에는 두 방향으로 발전시킬 수 있습니다. 같은 기능을 더 좋은 코드로 만드는 **리팩터링**과, 기능을 늘리는 **확장**입니다.

### 다듬기: 이름 부분 검색

지금 검색은 이름이 정확히 일치해야 합니다. "홍"만 입력해도 홍길동을 찾게 바꾸면 사용하기 편해집니다. 4장의 `in` 연산자를 씁니다.

```python
def search_students(students, keyword):
    """이름에 keyword가 포함된 학생들의 리스트를 반환한다."""
    return [s for s in students if keyword in s.name]


students = [Student("홍길동", 90, 85, 88),
            Student("홍민수", 80, 82, 79),
            Student("김철수", 70, 75, 80)]
for s in search_students(students, "홍"):
    print(s.name, f"{s.average():.1f}")
```

실행 결과:

```text
홍길동 87.7
홍민수 80.3
```

한 명을 반환하던 검색이 리스트를 반환하게 바뀌었으므로, 호출하는 쪽도 반복문으로 출력하도록 함께 고쳐야 합니다. 함수를 바꿀 때는 그 함수를 부르는 곳을 모두 확인하는 것이 리팩터링의 기본입니다.

### 확장 아이디어

쉬운 것부터 어려운 순서로 나열했습니다. 실습 문제와도 연결됩니다.

1. **과목 추가**: 과학 과목을 넣습니다. 상수 두 개와 `Student` 속성을 고치고, 기존 CSV와의 호환을 생각해 봅니다.
2. **학번 도입**: 동명이인을 허용하도록 고유 번호를 추가하고, 검색·수정의 기준을 학번으로 바꿉니다.
3. **정렬 기준 선택**: 이름순, 평균순, 특정 과목순으로 목록을 볼 수 있게 합니다.
4. **등급별 명단**: A 등급 학생만, 또는 평균 60 미만 학생만 추려 출력합니다.
5. **보고서 파일 출력**: 통계를 화면이 아닌 `report.txt`로 저장합니다.
6. **JSON 저장**: 12장에서 맛본 JSON으로 저장 형식을 바꿔 봅니다. `to_dict()`/`from_dict()`가 필요합니다.
7. **모듈 분리**: `Student` 클래스를 `student.py`로 분리해 import합니다(11장).
8. **그래프 맛보기**: `matplotlib`를 설치해 과목별 평균을 막대그래프로 그립니다. 외부 라이브러리를 쓰는 첫 경험으로 좋습니다.

확장할 때도 순서는 같습니다. 명세를 한 줄 적고, 가장 작은 단위부터 만들어 실행하며 확인합니다.

### JSON으로 저장하면

6번 확장의 뼈대만 미리 봅니다. 13장의 `to_dict()` 패턴입니다.

```python
import json

data = [{"name": "홍길동", "korean": 90, "english": 85, "math": 88}]
text = json.dumps(data, ensure_ascii=False, indent=2)
print(text)
restored = json.loads(text)
print(restored[0]["name"], restored[0]["math"])
```

실행 결과:

```text
[
  {
    "name": "홍길동",
    "korean": 90,
    "english": 85,
    "math": 88
  }
]
홍길동 88
```

CSV보다 구조가 분명하고 숫자가 숫자로 저장되는 대신, 엑셀에서 바로 열리지는 않습니다. 어느 쪽이 나은지는 "누가 이 파일을 여는가"로 정합니다.

## 14.13 프로그램 작성 실전 패턴

이 장에서 쓴 방법 중 다른 프로그램에도 그대로 쓰이는 것들을 모았습니다.

### 패턴 1. 명세 → 설계 → 단계별 구현

기능을 문장으로 적고, 데이터와 함수 목록을 정한 뒤, 실행 가능한 단위부터 만듭니다. 코드부터 쓰기 시작하면 중간에 구조가 꼬입니다.

### 패턴 2. 입력 검증은 한곳에서

사용자 입력이 들어오는 길목을 함수로 감싸면, 프로그램 안쪽은 검증된 값만 다룹니다.

```python
def input_yes_no(prompt):
    while True:
        answer = input(prompt).strip().lower()
        if answer in ("y", "n"):
            return answer == "y"
        print("y 또는 n으로 입력해 주세요.")
```

### 패턴 3. 찾으면 객체, 없으면 `None`

검색 함수의 반환 약속을 하나로 통일하면 호출 쪽이 단순해집니다. 여러 명을 찾을 때는 빈 리스트를 반환하는 쪽이 자연스럽습니다.

### 패턴 4. 빈 경우를 먼저 처리

```python
def show(items):
    if not items:
        print("항목이 없습니다.")
        return
    # 여기부터는 항목이 있다고 가정할 수 있다
```

본문이 한 단계 덜 들여써지고, 0으로 나누는 오류도 함께 막힙니다.

### 패턴 5. 변경 여부 플래그

데이터를 바꾸는 함수가 변경 여부를 반환하고, `main()`이 모아 관리하면 저장 안내 같은 흐름 제어가 쉬워집니다.

### 패턴 6. 상수로 설정 분리

파일 이름, 과목 목록, 등급 기준처럼 바뀔 수 있는 값은 코드 맨 위 상수로 모읍니다. 본문에 숫자나 문자열이 흩어져 있으면 수정할 때 빠뜨리기 쉽습니다.

### 패턴 7. 테스트 시나리오를 적어 두기

14.11의 체크리스트처럼 입력과 기대 결과를 표로 적어 두면, 코드를 고칠 때마다 같은 검사를 반복할 수 있습니다. 이것이 자동화 테스트로 가는 첫걸음입니다.

## 14.14 흔한 오류 모음

### 오류 1. 메뉴 입력에서 `int()` 변환이 터짐

```python
# 오류 예제: 메뉴에 문자를 입력하면 ValueError 발생
choice = int(input("메뉴 선택: "))
```

메뉴 번호는 문자열로 비교하거나, 변환을 `try`로 감싸야 합니다. 이 장에서는 문자열 비교를 택했습니다.

### 오류 2. CSV에서 읽은 점수가 문자열

CSV의 모든 값은 문자열입니다. 변환을 빠뜨리면 평균 계산에서 `TypeError`가 나거나, 문자열 연결이 되어 버립니다. `from_row()`처럼 변환 책임을 한곳에 두세요.

### 오류 3. `sort()`로 원본 순서를 바꿈

`students.sort(...)`는 등록 순서를 영구히 바꿉니다. 목록 보기처럼 잠깐 정렬할 때는 `sorted()`로 새 리스트를 만드세요.

### 오류 4. 저장 파일이 엉뚱한 폴더에 생김

상대 경로는 프로그램 파일 위치가 아니라 **실행한 위치(작업 폴더)** 기준입니다. 파일이 안 보이면 먼저 작업 폴더를 확인하세요. `os.getcwd()`로 현재 위치를 출력해 볼 수 있습니다.

### 오류 5. `"w"` 모드로 불러오기 전에 덮어씀

저장 함수를 잘못 호출하면 기존 파일이 빈 내용으로 덮입니다. 불러오기가 먼저인지, 저장 시점이 맞는지 흐름을 확인하세요. 중요한 데이터는 저장 전 백업 파일(`grades_backup.csv`)을 만드는 확장도 좋습니다.

### 오류 6. 인코딩을 빼먹어 한글이 깨짐

`encoding="utf-8"`을 빼면 운영체제 기본 인코딩에 따라 한글이 깨질 수 있습니다. 읽을 때와 쓸 때 같은 인코딩을 명시하세요(12장).

### 오류 7. 종료 조건이 없어 무한 루프

메뉴 루프에서 `break`에 닿는 길이 없으면 프로그램이 끝나지 않습니다. 종료 메뉴를 가장 먼저 만들고 테스트하는 습관을 들이세요. 이미 무한 루프에 빠졌다면 `Ctrl+C`로 강제 종료할 수 있습니다.

## 종합 예제: 같은 방법으로 만드는 다른 프로그램

성적 관리에서 쓴 설계(클래스 → 검증 → 메뉴 루프 → 파일 기록)를 다른 주제에 적용해 봅니다.

### 종합 예제 1. 카페 주문 관리

13장에서 만든 `MenuItem`·`DiscountedItem`·`Order`에 주문 입력 루프와 매출 기록 파일을 붙인 완성본입니다. 손님마다 주문을 받고, 영수증을 출력하고, `cafe_sales.txt`에 한 줄씩 기록합니다.

```python
"""카페 주문 관리 프로그램 (14장 종합 예제 2)."""
from datetime import datetime

LOG_FILE = "cafe_sales.txt"


class MenuItem:
    def __init__(self, name, price):
        self.name = name
        self.price = price

    def final_price(self):
        return self.price

    def __str__(self):
        return f"{self.name} {self.final_price():,}원"


class DiscountedItem(MenuItem):
    """할인율이 적용되는 메뉴."""

    def __init__(self, name, price, rate):
        super().__init__(name, price)
        self.rate = rate

    def final_price(self):
        return round(self.price * (1 - self.rate))

    def __str__(self):
        return (f"{self.name} {self.price:,}원 → {self.final_price():,}원 "
                f"({self.rate:.0%} 할인)")


class Order:
    def __init__(self, customer):
        self.customer = customer
        self.items = []

    def add(self, item, count=1):
        self.items.extend([item] * count)

    def total(self):
        return sum(item.final_price() for item in self.items)

    def receipt(self):
        lines = [f"=== {self.customer}님 주문 ==="]
        for item in self.items:
            lines.append(f"- {item}")
        lines.append(f"합계: {self.total():,}원")
        return "\n".join(lines)


MENU = [
    MenuItem("아메리카노", 4500),
    MenuItem("카페라테", 5000),
    DiscountedItem("치즈케이크", 6000, 0.2),
    MenuItem("크로아상", 3800),
]


def print_menu():
    print("\n--- 메뉴 ---")
    for number, item in enumerate(MENU, start=1):
        print(f"{number}. {item}")
    print("0. 주문 완료")


def take_order():
    customer = input("손님 이름: ").strip() or "손님"
    order = Order(customer)
    while True:
        print_menu()
        choice = input("메뉴 번호: ").strip()
        if choice == "0":
            break
        if not choice.isdigit() or not 1 <= int(choice) <= len(MENU):
            print("메뉴에 있는 번호를 입력해 주세요.")
            continue
        item = MENU[int(choice) - 1]
        count_text = input(f"{item.name} 수량: ").strip()
        try:
            count = int(count_text)
        except ValueError:
            print("수량은 숫자로 입력해 주세요.")
            continue
        if count <= 0:
            print("수량은 1 이상이어야 합니다.")
            continue
        order.add(item, count)
        print(f"{item.name} {count}개를 담았습니다. 현재 합계 {order.total():,}원")
    return order


def save_log(order):
    now = datetime.now().strftime("%Y-%m-%d %H:%M")
    names = ", ".join(item.name for item in order.items)
    with open(LOG_FILE, "a", encoding="utf-8") as f:
        f.write(f"{now}\t{order.customer}\t{names}\t{order.total()}\n")


def main():
    total_sales = 0
    while True:
        order = take_order()
        if order.items:
            print(order.receipt())
            save_log(order)
            total_sales += order.total()
        answer = input("다음 손님을 받을까요? (y/n): ").strip().lower()
        if answer != "y":
            break
    print(f"오늘 총 매출: {total_sales:,}원")


if __name__ == "__main__":
    main()
```

실행 예(메뉴 반복 부분은 줄임):

```text
손님 이름: 홍길동
--- 메뉴 ---
1. 아메리카노 4,500원
2. 카페라테 5,000원
3. 치즈케이크 6,000원 → 4,800원 (20% 할인)
4. 크로아상 3,800원
0. 주문 완료
메뉴 번호: 1
아메리카노 수량: 2
아메리카노 2개를 담았습니다. 현재 합계 9,000원
(메뉴 반복)
메뉴 번호: 3
치즈케이크 수량: 1
치즈케이크 1개를 담았습니다. 현재 합계 13,800원
(메뉴 반복)
메뉴 번호: 0
=== 홍길동님 주문 ===
- 아메리카노 4,500원
- 아메리카노 4,500원
- 치즈케이크 6,000원 → 4,800원 (20% 할인)
합계: 13,800원
다음 손님을 받을까요? (y/n): n
오늘 총 매출: 13,800원
```

기록 파일 `cafe_sales.txt`에는 탭으로 구분된 줄이 쌓입니다.

```text
2026-12-15 10:30	홍길동	아메리카노, 아메리카노, 치즈케이크	13800
```

성적 관리와 비교해 보세요. 데이터 클래스, 검증 루프, 메뉴 루프, 파일 기록이라는 뼈대가 같습니다. 달라진 것은 주제뿐입니다. `Order.total()`이 할인 여부를 묻지 않는 다형성 덕분에, 새 할인 정책이 생겨도 주문 코드는 바뀌지 않습니다.

### 종합 예제 2. 가계부 지출 분석

이번에는 입력 루프 없이, 파일에 쌓인 기록을 분석하는 프로그램입니다. `expenses.csv`에 날짜·분류·금액이 있다고 가정합니다.

```text
date,category,amount
2026-12-01,식비,12000
2026-12-01,교통,3000
2026-12-02,식비,9000
2026-12-03,문화,15000
2026-12-05,식비,11000
2026-12-07,교통,3000
```

```python
import csv
from collections import defaultdict

totals = defaultdict(int)
count = 0
with open("expenses.csv", newline="", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for row in reader:
        try:
            amount = int(row["amount"])
        except ValueError:
            continue
        totals[row["category"]] += amount
        count += 1

grand_total = sum(totals.values())
print(f"총 {count}건, 합계 {grand_total:,}원")
for category, amount in sorted(totals.items(), key=lambda x: x[1], reverse=True):
    ratio = amount / grand_total * 100
    print(f"{category}: {amount:,}원 ({ratio:.1f}%)")
```

실행 결과:

```text
총 6건, 합계 53,000원
식비: 32,000원 (60.4%)
문화: 15,000원 (28.3%)
교통: 6,000원 (11.3%)
```

- `csv.DictReader`(12장)는 각 줄을 머리글 키를 가진 딕셔너리로 줍니다. 열 순서가 바뀌어도 코드가 깨지지 않습니다.
- `defaultdict(int)`는 없는 키를 0으로 시작해 주므로, 분류별 누적이 한 줄로 끝납니다. 7장의 `dict.get()` 패턴의 발전형입니다.
- 금액이 숫자가 아닌 줄은 건너뜁니다. 성적 관리의 깨진 줄 처리와 같은 원칙입니다.

여기에 월별 합계, 가장 큰 지출 찾기, 분류별 건수를 더하면 실용적인 가계부 분석기가 됩니다. 실습 문제 10에서 이어서 다룹니다.

## 실습 문제

> 정답과 해설은 장 끝에 있습니다. 학생 배포 시 정답 부분을 제외하세요. 문제 1~9는 성적 관리 프로그램의 확장, 10~11은 다른 주제 적용, 12는 오류 찾기·설계 문제입니다.

### 문제 1. 과학 과목 추가 (기초)

성적 관리 프로그램에 과학(`science`) 과목을 추가하세요. 상수, `Student` 속성, CSV 형식이 함께 바뀌어야 합니다. 기존 `grades.csv`를 불러올 때 어떤 문제가 생기는지도 적어 보세요.

### 문제 2. 이름 부분 검색 (기초)

14.12의 `search_students()`를 이용해 메뉴 3번 검색이 부분 일치로 동작하게 바꾸세요. 결과가 여러 명이면 모두 출력하고, 없으면 안내하세요.

### 문제 3. 등급별 명단 (기초)

평균 90 이상인 학생의 이름만, 그리고 평균 60 미만인 학생의 이름만 추려 출력하는 함수를 만드세요.

### 문제 4. 표 정렬 다듬기 (응용)

한글 이름의 표시 폭을 고려해, 이름 열이 일정하게 정렬되도록 `list_students()`를 고쳐 보세요. 힌트: 한글 한 글자는 영문 두 글자 폭으로 계산합니다.

### 문제 5. 정렬 기준 선택 (응용)

목록을 볼 때 이름순·평균순·수학 점수순 중 하나를 고를 수 있게 메뉴를 확장하세요.

### 문제 6. 보고서 파일 저장 (응용)

통계 내용을 화면 출력과 같은 형식으로 `report.txt`에 저장하는 기능을 추가하세요. 화면과 파일이 같은 내용을 쓰도록 코드를 어떻게 나눌지 생각해 보세요.

### 문제 7. 자동 저장 (응용)

추가·수정·삭제가 일어날 때마다 자동으로 저장하게 바꾸세요. 이 경우 `changed` 플래그는 여전히 필요한가요?

### 문제 8. 학번 도입 (심화)

`Student`에 학번(`student_id`)을 추가해 동명이인을 허용하세요. 중복 검사는 학번으로 하고, 검색은 이름 부분 일치로 여러 명을 보여 주며, 수정·삭제는 학번으로 대상을 정하게 설계하세요.

### 문제 9. JSON 저장으로 바꾸기 (심화)

저장·불러오기를 JSON 형식으로 바꾸세요. `Student`에 `to_dict()`와 `from_dict()`를 추가하는 방식이 좋습니다.

### 문제 10. 가계부 확장 (응용)

종합 예제 2에 월별 합계와 가장 큰 지출 한 건을 출력하는 기능을 추가하세요.

### 문제 11. 나만의 프로그램 설계 (심화)

도서관, 동아리 회원, 재고 관리 중 하나를 골라 기능 명세 표와 함수 목록 표를 먼저 작성한 뒤, 최소 기능(추가·목록·저장)까지 구현하세요.

### 문제 12. 오류 찾기 (심화)

아래 코드의 문제 3개를 찾고 고치세요.

```python
# 오류 예제: 아래 코드에서 문제 3개를 찾으세요
import csv

students = []
with open("grades.csv", encoding="utf-8") as f:
    for row in csv.reader(f):
        students.append(row)

students.sort(key=lambda row: row[1] + row[2] + row[3], reverse=True)
for row in students:
    print(row[0], (row[1] + row[2] + row[3]) / 3)
```

## 장 정리

| 단계 | 핵심 |
|---|---|
| 요구사항 명세 | 기능을 문장과 표로 먼저 적는다 |
| 데이터 설계 | 클래스(속성·메서드)와 리스트 구조를 정한다 |
| 파일 형식 설계 | 머리글 있는 CSV, 깨진 줄 처리 규칙 |
| 함수 목록 설계 | 기능 하나에 함수 하나, 반환값 약속 |
| 단계별 구현 | 실행 가능한 단위부터 만들고 바로 확인 |
| 입력 검증 | 길목 함수에서 검증, 안쪽은 믿고 쓴다 |
| CRUD | 추가·조회·수정·삭제가 관리 프로그램의 뼈대 |
| 통계 | `max/min(key=...)`, `Counter`, 과목 순회 |
| 메뉴 루프 | 문자열 비교 분기, 변경 플래그, 종료 확인 |
| 테스트 | 정상·경계·오류 시나리오를 표로 점검 |

이 장에서 만든 프로그램은 약 220줄입니다. 처음부터 220줄을 한 번에 쓰려 했다면 어디서부터 손대야 할지 막막했을 것입니다. 하지만 명세를 적고, 설계를 나누고, 한 단계씩 확인하면 각 단계는 앞 장에서 이미 해 본 일입니다. 큰 프로그램이란 작은 프로그램들의 조합이라는 것, 그것이 이 과정의 마지막 교훈입니다.

## 자기 점검 체크리스트

- [ ] 프로그램 요구사항을 기능 명세 표로 정리할 수 있다.
- [ ] 데이터 모델과 파일 형식을 코딩 전에 설계할 수 있다.
- [ ] 기능별 함수 목록과 반환값을 미리 정할 수 있다.
- [ ] 입력 검증 함수를 분리해 잘못된 입력을 막을 수 있다.
- [ ] 객체 리스트를 검색·정렬·집계할 수 있다.
- [ ] CSV 저장·불러오기와 깨진 줄 처리를 구현할 수 있다.
- [ ] 메뉴 루프와 변경 플래그로 전체 흐름을 제어할 수 있다.
- [ ] 정상·경계·오류 테스트 시나리오를 만들 수 있다.
- [ ] 완성한 프로그램의 확장 계획을 스스로 세울 수 있다.
- [ ] 같은 설계 방법으로 다른 주제의 프로그램을 시작할 수 있다.

## 과정을 마치며: 다음 단계

14개 장을 모두 마쳤습니다. 변수와 자료형에서 시작해 조건·반복·함수·모듈·예외·파일·클래스를 거쳐, 이제 파일에 저장되는 메뉴 프로그램까지 만들 수 있게 되었습니다. 다음으로 나아갈 방향을 몇 가지 제안합니다.

1. **작은 프로젝트 반복**: 실습 문제 11처럼 관심 있는 주제로 프로그램을 세 개쯤 만들어 보세요. 설계 표를 먼저 그리는 습관이 실력을 만듭니다.
2. **표준 라이브러리 탐험**: `pathlib`, `datetime`, `json`, `re`(정규표현식)를 공식 문서에서 찾아 써 보세요.
3. **외부 라이브러리**: 데이터 분석이면 `pandas`, 그래프면 `matplotlib`, 웹이면 `requests`부터 시작하면 좋습니다.
4. **코드 공유**: Git과 GitHub로 코드를 버전 관리하고 공유하는 법을 익히세요.
5. **알고리즘 기초**: 정렬·탐색의 원리를 배우면 프로그램의 성능을 생각할 수 있게 됩니다.

문법을 외우는 것보다, 만들고 싶은 것을 정하고 필요한 것을 찾아 쓰는 태도가 중요합니다. 여러분의 첫 프로그램이 이미 그 증거입니다.

## 실습 정답과 해설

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
