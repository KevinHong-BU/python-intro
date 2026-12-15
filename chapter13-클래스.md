# 13장. 클래스

> 지금까지 학생 한 명은 딕셔너리로, 성적 계산은 함수로, 저장은 파일로 처리했습니다. 그런데 학생이 늘어나면 "이름·점수라는 데이터"와 "평균을 구하고 출력하는 동작"이 코드 곳곳에 흩어집니다. 이 장에서는 데이터와 동작을 하나로 묶는 **클래스(class)**를 배웁니다. 클래스로 `Student`, `BankAccount`, `MenuItem` 같은 나만의 자료형을 만들면, 프로그램이 현실의 사물을 닮은 구조가 됩니다. 상속·오버라이딩·다형성까지 익히면 14장 종합 예제에서 완성형 프로그램을 만들 준비가 끝납니다.

- **강의 시간:** 1주 4시간 (50분 수업 + 10분 휴식 × 4교시 기준)
- **기준 버전:** Python 3.10 이상
- **준비물:** Python이 설치된 컴퓨터, 코드 편집기(VS Code 권장)
- **선수 지식:** 10장. 함수 (매개변수·반환값), 7장. 딕셔너리, 6장. 리스트, 12장. 파일 입출력 (종합 예제에서 연계)

## 학습 목표

이 장을 마치면 다음을 할 수 있습니다.

1. 클래스와 객체(인스턴스)의 관계를 "설계도"와 "실물"로 설명할 수 있다.
2. `class`로 클래스를 정의하고, `__init__`과 `self`의 역할을 설명할 수 있다.
3. 인스턴스 속성을 만들고, 점(`.`) 표기로 읽고 바꿀 수 있다.
4. 메서드를 정의해 객체가 스스로 동작하게 만들 수 있다.
5. `__str__`을 정의해 객체를 보기 좋게 출력할 수 있다.
6. 클래스 변수와 인스턴스 변수의 차이를 구분하고, 공유 함정을 피할 수 있다.
7. `_` 접두사와 `@property`로 캡슐화의 기본을 적용할 수 있다.
8. 상속으로 기존 클래스를 확장하고, 오버라이딩과 `super()`를 사용할 수 있다.
9. 다형성을 이용해 서로 다른 객체를 같은 방식으로 다룰 수 있다.
10. 객체들의 리스트와 객체 간 협력으로 작은 프로그램을 설계할 수 있다.

## 4시간 강의 흐름

| 교시 | 내용 | 핵심 활동 |
|---|---|---|
| 1교시 | 13.1 왜 클래스인가, 13.2 클래스와 객체, 13.3 `__init__`과 `self` | 첫 `Student` 클래스 만들기 |
| 2교시 | 13.4 속성, 13.5 메서드, 13.6 `__str__`, 13.7 클래스 변수 | 성적 계산을 메서드로 옮기기 |
| 3교시 | 13.8 캡슐화, 13.9 상속, 13.10 오버라이딩과 `super()`, 13.11 다형성 | `Person`을 상속한 `Student` 만들기 |
| 4교시 | 13.12 객체들의 리스트와 협력, 13.13 실전 패턴, 13.14 흔한 오류, 종합 예제·실습 | 성적 관리·카페 주문 프로그램 완성 |

> **강의 운영 팁:** 클래스는 문법보다 개념이 먼저입니다. `self`를 처음부터 깊이 파고들면 학생이 길을 잃습니다. "메서드를 호출한 객체 자신이 자동으로 들어오는 자리"라고만 소개하고, 13.3의 풀어 쓴 호출 예제로 한 번만 확인시켜 주세요. 또 이 장은 앞 장들의 예제(학생·카페·계좌)를 객체로 다시 만드는 장입니다. "딕셔너리 버전과 무엇이 달라졌는가"를 계속 비교하면 효과가 큽니다.

---

## 13.1 왜 클래스인가

### 딕셔너리로 학생을 표현하면

7장에서는 학생 한 명을 딕셔너리로 표현했습니다.

```python
student = {"name": "홍길동", "korean": 90, "english": 85, "math": 88}

def average(student):
    total = student["korean"] + student["english"] + student["math"]
    return total / 3

print(student["name"], f"{average(student):.1f}")
```

실행 결과:

```text
홍길동 87.7
```

잘 동작합니다. 하지만 학생이 많아지고 기능이 늘면 불편이 쌓입니다.

1. **키 오타를 잡아 주지 않습니다.** `student["nmae"]`라고 써도 실행 전까지 모릅니다.
2. **데이터와 동작이 떨어져 있습니다.** `average()`가 어느 데이터용 함수인지 코드만 봐서는 알기 어렵습니다.
3. **규칙을 강제할 수 없습니다.** 점수에 `-50`이나 `"구십"`을 넣어도 막을 곳이 없습니다.
4. **형식이 제각각이 됩니다.** 누구는 `"name"`, 누구는 `"이름"` 키를 쓰기 시작합니다.

### 데이터와 동작을 하나로

**클래스**는 관련된 데이터(속성)와 동작(메서드)을 하나로 묶어, 새로운 자료형을 만드는 문법입니다. 학생 클래스를 만들면 이렇게 쓸 수 있게 됩니다. 아직 문법을 배우지 않았으니, 모양만 먼저 보세요.

```python
class Student:
    def __init__(self, name, korean, english, math):
        self.name = name
        self.korean = korean
        self.english = english
        self.math = math

    def average(self):
        return (self.korean + self.english + self.math) / 3


hong = Student("홍길동", 90, 85, 88)
print(hong.name, f"{hong.average():.1f}")
```

실행 결과:

```text
홍길동 87.7
```

`hong.average()`처럼 "홍길동아, 네 평균을 알려 줘"라고 묻는 모양입니다. 데이터가 어디 있는지 찾을 필요 없이, 객체가 자기 데이터를 스스로 다룹니다.

### 이미 써 온 클래스

사실 여러분은 클래스를 계속 써 왔습니다. `int`, `str`, `list`, `dict`가 모두 클래스이고, `"hello".upper()`, `[1, 2].append(3)`처럼 값에 점(`.`)을 찍어 메서드를 호출해 왔습니다. 이 장은 그 구조를 직접 만드는 법을 배우는 것입니다. `type()`으로 확인해 봅시다.

```python
print(type(42))
print(type("hello"))
print(type([1, 2, 3]))
print(type(hong))
```

실행 결과:

```text
<class 'int'>
<class 'str'>
<class 'list'>
<class 'Student'>
```

마지막 줄처럼, 내가 만든 `Student`도 `int`와 나란히 자료형이 되었습니다. 이런 프로그래밍 방식을 **객체 지향 프로그래밍(OOP, Object-Oriented Programming)**이라고 합니다.

## 13.2 클래스와 객체

### 설계도와 실물

클래스와 객체의 관계는 **붕어빵 틀과 붕어빵**에 비유하곤 합니다.

- **클래스(class)**: 설계도·틀. "학생이란 이름과 세 과목 점수를 갖고, 평균을 구할 수 있는 것"이라는 정의입니다.
- **객체(object) / 인스턴스(instance)**: 설계도로 실제로 만든 것. 홍길동, 김철수 각각이 `Student`의 인스턴스입니다.

틀 하나로 붕어빵을 여러 개 찍듯, 클래스 하나로 객체를 원하는 만큼 만들 수 있습니다. 각 객체는 자기만의 속성값을 가집니다.

### 클래스 정의의 기본 형태

```text
class 클래스이름:
    def 메서드이름(self, ...):
        ...
```

규칙은 다음과 같습니다.

- `class` 키워드 뒤에 클래스 이름을 적고 콜론(`:`)을 붙입니다.
- 클래스 이름은 **대문자로 시작하는 단어들을 붙인 형태**(`Student`, `BankAccount`, `MenuItem`)가 관례입니다. 이를 파스칼 표기법(PascalCase)이라 합니다. 변수·함수의 snake_case와 구분됩니다.
- 클래스 안에 들여써서 정의한 함수는 **메서드(method)**라고 부릅니다.
- 메서드의 첫 번째 매개변수는 관례적으로 `self`라고 적습니다. 이유는 13.3에서 설명합니다.

### 가장 단순한 클래스

아무것도 없는 클래스부터 만들어 봅시다. 빈 블록에는 8장에서 배운 `pass`를 넣습니다.

```python
class Dog:
    pass


dog1 = Dog()
dog2 = Dog()
print(type(dog1))
print(dog1 is dog2)
```

실행 결과:

```text
<class 'Dog'>
False
```

`Dog()`라고 클래스 이름을 함수처럼 호출하면 새 객체가 만들어집니다. `dog1`과 `dog2`는 같은 클래스로 만들었지만 서로 다른 객체입니다(`is`가 `False`).

### 객체인지 확인하기: `isinstance()`

값이 특정 클래스의 인스턴스인지 확인할 때는 `isinstance()`를 씁니다.

```python
print(isinstance(dog1, Dog))
print(isinstance(dog1, Student))
print(isinstance(42, int))
print(isinstance("hello", (str, int)))
```

실행 결과:

```text
True
False
True
True
```

마지막 줄처럼 튜플로 여러 클래스를 한 번에 검사할 수도 있습니다. 상속을 배운 뒤에는 `isinstance()`가 더 중요해집니다. 자식 클래스의 객체는 부모 클래스의 인스턴스로도 인정되기 때문입니다(13.9).

## 13.3 `__init__`과 `self`

### 객체가 태어날 때 실행되는 메서드

객체를 만들 때 이름·점수 같은 초기값을 넣어 주고 싶습니다. 그 역할을 하는 특별한 메서드가 **`__init__`**입니다. 앞뒤로 밑줄이 두 개씩 붙은 이름은 파이썬이 정해 둔 특별한 메서드라는 표시입니다.

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score


hong = Student("홍길동", 90)
kim = Student("김철수", 85)
print(hong.name, hong.score)
print(kim.name, kim.score)
```

실행 결과:

```text
홍길동 90
김철수 85
```

동작 순서는 이렇습니다.

1. `Student("홍길동", 90)`을 호출하면 빈 객체가 먼저 만들어집니다.
2. 그 객체가 `self` 자리에, `"홍길동"`이 `name`에, `90`이 `score`에 들어간 채로 `__init__`이 자동 호출됩니다.
3. `self.name = name`은 "이 객체의 `name` 속성에 값을 저장하라"는 뜻입니다.

`__init__`은 직접 호출하지 않습니다. 객체를 만들면 파이썬이 알아서 불러 줍니다. 흔히 "생성자"라고 부르지만, 정확히는 만들어진 객체를 초기화하는 메서드입니다.

### `self`는 "호출한 객체 자신"

메서드를 호출할 때 `self`에 해당하는 인자는 적지 않습니다. 파이썬이 호출한 객체를 자동으로 넣어 줍니다.

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def introduce(self):
        print(f"저는 {self.name}이고, 점수는 {self.score}점입니다.")


hong = Student("홍길동", 90)
kim = Student("김철수", 85)
hong.introduce()
kim.introduce()
Student.introduce(hong)
```

실행 결과:

```text
저는 홍길동이고, 점수는 90점입니다.
저는 김철수이고, 점수는 85점입니다.
저는 홍길동이고, 점수는 90점입니다.
```

마지막 줄이 핵심입니다. `hong.introduce()`는 사실 `Student.introduce(hong)`을 줄여 쓴 것이고, 점 앞의 객체가 `self`로 들어갑니다. 그래서 같은 메서드라도 `hong`이 부르면 홍길동의 데이터로, `kim`이 부르면 김철수의 데이터로 동작합니다.

`self`라는 이름 자체는 관례일 뿐이지만, 전 세계 파이썬 코드가 이 이름을 쓰므로 반드시 지키세요. 그리고 메서드를 정의할 때 `self`를 빼먹으면 오류가 발생합니다(13.14).

### 기본값이 있는 `__init__`

함수처럼 매개변수에 기본값을 줄 수 있습니다(10장).

```python
class Student:
    def __init__(self, name, score=0):
        self.name = name
        self.score = score


new_student = Student("이영희")
print(new_student.name, new_student.score)
```

실행 결과:

```text
이영희 0
```

단, 10장에서 배운 가변 기본값 함정은 여기서도 그대로입니다. `def __init__(self, scores=[])`처럼 리스트를 기본값으로 두면 모든 객체가 같은 리스트를 공유합니다. `None`으로 받고 안에서 새로 만드세요(13.14에서 다시 다룹니다).

## 13.4 속성: 객체가 가진 데이터

### 속성의 읽기와 바꾸기

객체 안에 저장된 값을 **속성(attribute)**이라고 합니다. 점(`.`) 표기로 읽고 바꿉니다.

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score


hong = Student("홍길동", 90)
print(hong.score)
hong.score = 95
hong.score += 3
print(hong.score)
```

실행 결과:

```text
90
98
```

속성은 보통 변수처럼 대입하고 복합 대입 연산자도 쓸 수 있습니다. 단, 이렇게 밖에서 마음대로 바꿀 수 있다는 점이 13.8 캡슐화에서 다룰 문제이기도 합니다.

### 객체마다 따로인 속성

인스턴스 속성은 객체마다 독립적입니다. 한 객체를 바꿔도 다른 객체에 영향이 없습니다.

```python
kim = Student("김철수", 85)
hong.score = 100
print(hong.name, hong.score)
print(kim.name, kim.score)
```

실행 결과:

```text
홍길동 100
김철수 85
```

### 없는 속성과 동적 추가

정의하지 않은 속성을 읽으면 `AttributeError`가 발생합니다.

```python
# 오류 예제: 실행하면 AttributeError 발생
print(hong.grade)
```

```text
AttributeError: 'Student' object has no attribute 'grade'
```

반대로, 없는 속성에 대입하면 그 자리에서 새 속성이 생깁니다. 파이썬의 유연함이지만, 오타를 숨기는 함정이기도 합니다.

```python
hong.socre = 50
print(hong.score, hong.socre)
```

실행 결과:

```text
100 50
```

`score`를 바꾸려다 `socre`라는 새 속성을 만든 것입니다. 오류 없이 실행되므로 발견이 늦습니다. **속성은 `__init__`에서 모두 선언**하고, 밖에서 새 속성을 추가하지 않는 것이 원칙입니다.

### `__dict__`: 속성을 한눈에

객체의 속성은 내부적으로 딕셔너리에 저장되며, `__dict__`로 볼 수 있습니다. 디버깅할 때 유용합니다.

```python
print(hong.__dict__)
print(kim.__dict__)
```

실행 결과:

```text
{'name': '홍길동', 'score': 100, 'socre': 50}
{'name': '김철수', 'score': 85}
```

오타로 생긴 `socre`가 그대로 보입니다. "값이 안 바뀐다"는 버그를 만나면 `__dict__`부터 확인하세요.

## 13.5 메서드: 객체가 하는 동작

### 메서드의 종류

메서드는 객체의 동작입니다. 크게 두 부류로 나눌 수 있습니다.

- **값을 반환하는 메서드**: `average()`처럼 계산 결과를 돌려줍니다.
- **상태를 바꾸는 메서드**: `deposit()`처럼 객체의 속성을 변경합니다.

은행 계좌로 두 부류를 모두 만들어 봅시다.

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        self.balance += amount
        return self.balance

    def withdraw(self, amount):
        if amount > self.balance:
            print("잔액이 부족합니다.")
            return self.balance
        self.balance -= amount
        return self.balance


account = BankAccount("홍길동", 10000)
print(account.deposit(5000))
print(account.withdraw(3000))
print(account.withdraw(20000))
print(account.owner, account.balance)
```

실행 결과:

```text
15000
12000
잔액이 부족합니다.
12000
홍길동 12000
```

`withdraw()` 안에 "잔액보다 많이 출금할 수 없다"는 규칙이 들어갔습니다. 딕셔너리 버전에서는 이런 규칙을 넣을 곳이 없었지만, 클래스에서는 객체 스스로 규칙을 지킵니다. 이것이 클래스의 큰 장점입니다.

### 메서드 안에서 다른 메서드 호출

메서드 안에서 `self.메서드()`로 같은 객체의 다른 메서드를 부를 수 있습니다.

```python
class Student:
    def __init__(self, name, korean, english, math):
        self.name = name
        self.korean = korean
        self.english = english
        self.math = math

    def total(self):
        return self.korean + self.english + self.math

    def average(self):
        return self.total() / 3

    def grade(self):
        avg = self.average()
        if avg >= 90:
            return "A"
        elif avg >= 80:
            return "B"
        elif avg >= 70:
            return "C"
        else:
            return "D"


hong = Student("홍길동", 90, 85, 88)
print(hong.total(), f"{hong.average():.1f}", hong.grade())
```

실행 결과:

```text
263 87.7 B
```

`average()`가 `total()`을, `grade()`가 `average()`를 재사용합니다. 계산 규칙이 바뀌면 한 곳만 고치면 됩니다.

### `print`하는 메서드와 `return`하는 메서드

10장에서 배운 구분이 메서드에서도 중요합니다. `introduce()`처럼 출력만 하는 메서드는 결과를 다른 계산에 쓸 수 없습니다. **계산은 `return`, 출력은 호출하는 쪽**이 기본 원칙입니다. 위 `grade()`가 학점을 반환하므로, 출력 형식을 자유롭게 바꿀 수 있습니다.

## 13.6 `__str__`: 객체를 보기 좋게 출력하기

### 기본 출력의 문제

객체를 그냥 출력하면 알아보기 힘든 형태가 나옵니다.

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score


hong = Student("홍길동", 90)
print(hong)
```

실행 결과(주소는 실행할 때마다 다릅니다):

```text
<__main__.Student object at 0x000001A2B3C4D5E0>
```

클래스 이름과 메모리 주소만 보여 줍니다. 디버깅할 때도, 사용자에게 보여 줄 때도 쓸모가 없습니다.

### `__str__` 정의

**`__str__`** 메서드를 정의하면 `print()`와 `str()`이 그 반환값을 사용합니다. 반드시 문자열을 반환해야 합니다.

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def __str__(self):
        return f"{self.name}({self.score}점)"


hong = Student("홍길동", 90)
kim = Student("김철수", 85)
print(hong)
print(f"1등은 {hong}입니다.")
print([hong, kim])
```

실행 결과:

```text
홍길동(90점)
1등은 홍길동(90점)입니다.
[<__main__.Student object at 0x...>, <__main__.Student object at 0x...>]
```

f-string 안에서도 `__str__`이 쓰입니다. 그런데 리스트 안에 든 객체는 여전히 주소 형태로 나옵니다. 리스트는 원소를 `__repr__`이라는 또 다른 메서드로 표현하기 때문입니다.

### `__repr__`: 개발자용 표현

`__repr__`은 디버깅용으로, 객체를 다시 만들 수 있을 만큼 정확한 표현을 목표로 합니다. 관례는 `클래스이름(인자, ...)` 형태입니다.

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def __str__(self):
        return f"{self.name}({self.score}점)"

    def __repr__(self):
        return f"Student({self.name!r}, {self.score})"


hong = Student("홍길동", 90)
kim = Student("김철수", 85)
print(hong)
print(repr(hong))
print([hong, kim])
```

실행 결과:

```text
홍길동(90점)
Student('홍길동', 90)
[Student('홍길동', 90), Student('김철수', 85)]
```

`{self.name!r}`의 `!r`은 따옴표까지 포함해 표현하라는 표시입니다. 정리하면, **`__str__`은 사용자용, `__repr__`은 개발자용**입니다. 하나만 만든다면 `__repr__`을 만드는 편이 낫습니다. `__str__`이 없으면 `print()`가 `__repr__`을 대신 쓰기 때문입니다. 이 장의 이후 예제에서는 주로 `__str__`을 사용합니다.

## 13.7 클래스 변수와 인스턴스 변수

### 모든 객체가 공유하는 값

지금까지의 속성은 객체마다 따로였습니다. 그런데 "지금까지 만든 학생 수"나 "학교 이름"처럼 모든 객체가 공유해야 하는 값도 있습니다. 클래스 본문에 직접 적는 **클래스 변수**가 그 역할을 합니다.

```python
class Student:
    school = "파이썬고등학교"
    count = 0

    def __init__(self, name, score):
        self.name = name
        self.score = score
        Student.count += 1


hong = Student("홍길동", 90)
kim = Student("김철수", 85)
print(hong.school, kim.school)
print(Student.count, hong.count)
```

실행 결과:

```text
파이썬고등학교 파이썬고등학교
2 2
```

- `school`, `count`는 클래스 변수로, 클래스 자체에 저장됩니다.
- `name`, `score`는 인스턴스 변수로, 객체마다 따로 저장됩니다.
- 클래스 변수는 `Student.count`처럼 클래스 이름으로 접근하는 것이 원칙입니다. `hong.count`로 읽을 수도 있지만, 이는 "객체에 없으면 클래스에서 찾는다"는 규칙 덕분입니다.

### 클래스 변수를 바꾸면

```python
Student.school = "코딩고등학교"
print(hong.school, kim.school)

hong.school = "전학간학교"
print(hong.school, kim.school, Student.school)
```

실행 결과:

```text
코딩고등학교 코딩고등학교
전학간학교 코딩고등학교 코딩고등학교
```

`Student.school`을 바꾸면 모든 객체에 반영됩니다. 반면 `hong.school = ...`은 클래스 변수를 바꾸는 것이 아니라, `hong` 객체에만 같은 이름의 인스턴스 변수를 새로 만듭니다. 이후 `hong.school`은 자기 것을 먼저 찾으므로 다르게 보입니다. 헷갈리기 쉬우니, **클래스 변수는 클래스 이름으로만 바꾸세요.**

### 공유 리스트 함정

클래스 변수에 리스트 같은 가변 객체를 두면 모든 객체가 같은 리스트를 공유합니다.

```python
class Student:
    subjects = []

    def __init__(self, name):
        self.name = name


hong = Student("홍길동")
kim = Student("김철수")
hong.subjects.append("수학")
print(hong.subjects, kim.subjects)
```

실행 결과:

```text
['수학'] ['수학']
```

김철수에게도 수학이 생겼습니다. 객체마다 따로 가져야 하는 리스트는 `__init__` 안에서 `self.subjects = []`로 만들어야 합니다. 10장의 가변 기본값 함정과 같은 뿌리입니다.

### 언제 무엇을 쓰는가

| 구분 | 저장 위치 | 예 |
|---|---|---|
| 인스턴스 변수 | 객체마다 | 이름, 점수, 잔액 |
| 클래스 변수 | 클래스에 하나 | 학교 이름, 만든 객체 수, 기본 할인율 |

"이 값이 객체마다 달라야 하는가?"를 물어 보세요. 그렇다면 인스턴스 변수입니다.

## 13.8 캡슐화: 속성을 보호하기

### 밖에서 마음대로 바꾸면

13.4에서 본 것처럼 속성은 밖에서 자유롭게 바꿀 수 있습니다. 문제는 규칙이 깨진다는 점입니다.

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance


account = BankAccount("홍길동", 10000)
account.balance = -50000
print(account.balance)
```

실행 결과:

```text
-50000
```

출금 메서드에는 잔액 검사를 넣었지만, 속성을 직접 대입하면 검사를 우회합니다. 객체 내부 데이터를 함부로 건드리지 못하게 감추고, 정해진 메서드로만 접근하게 하는 것을 **캡슐화(encapsulation)**라고 합니다.

### `_` 접두사: "내부용"이라는 약속

파이썬에는 자바 같은 접근 제한자가 없습니다. 대신 이름 앞에 밑줄 하나(`_`)를 붙여 "내부용이니 밖에서 건드리지 마세요"라는 약속을 표시합니다.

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
            return
        self._balance -= amount

    def get_balance(self):
        return self._balance


account = BankAccount("홍길동", 10000)
account.deposit(5000)
account.withdraw(20000)
account.withdraw(3000)
print(account.get_balance())
```

실행 결과:

```text
잔액이 부족합니다.
12000
```

`account._balance`로 여전히 접근할 수는 있지만, `_`를 본 프로그래머는 "약속을 어기는 것"임을 압니다. 파이썬의 캡슐화는 강제보다 약속에 가깝습니다.

### `__` 접두사와 이름 맹글링

밑줄 두 개(`__`)를 붙이면 파이썬이 이름을 `_클래스이름__속성`으로 바꿔 저장합니다. 이를 이름 맹글링(name mangling)이라 합니다.

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.__balance = balance

    def get_balance(self):
        return self.__balance


account = BankAccount("홍길동", 10000)
print(account.get_balance())
print(account.__dict__)
```

실행 결과:

```text
10000
{'owner': '홍길동', '_BankAccount__balance': 10000}
```

`account.__balance`로 접근하면 `AttributeError`가 발생합니다. 다만 완전한 비공개는 아니고, 상속 관계에서 이름 충돌을 피하는 용도가 본래 목적입니다. 입문 단계에서는 `_` 하나로 충분합니다.

### `@property`: 속성처럼 쓰는 메서드

`get_balance()`처럼 메서드로 읽는 방식은 안전하지만, `account.balance`라고 쓰는 편이 자연스럽습니다. **`@property`**를 쓰면 메서드를 속성처럼 호출할 수 있고, 대입할 때 검사도 넣을 수 있습니다.

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self._score = score

    @property
    def score(self):
        return self._score

    @score.setter
    def score(self, value):
        if not 0 <= value <= 100:
            print("점수는 0~100 사이여야 합니다.")
            return
        self._score = value


hong = Student("홍길동", 90)
print(hong.score)
hong.score = 95
print(hong.score)
hong.score = 150
print(hong.score)
```

실행 결과:

```text
90
95
점수는 0~100 사이여야 합니다.
95
```

- `@property`가 붙은 메서드는 괄호 없이 `hong.score`로 읽습니다.
- `@score.setter`가 붙은 메서드는 `hong.score = 95` 대입 때 호출되어 값을 검사합니다.
- 실제 값은 `_score`에 저장합니다. `self.score = value`라고 쓰면 setter가 자기 자신을 무한히 호출하므로 주의하세요.

계산으로 얻는 값도 property로 만들 수 있습니다. 평균처럼 저장하지 않고 그때그때 계산하는 값에 어울립니다.

```python
class Student:
    def __init__(self, name, korean, english, math):
        self.name = name
        self.korean = korean
        self.english = english
        self.math = math

    @property
    def average(self):
        return (self.korean + self.english + self.math) / 3


hong = Student("홍길동", 90, 85, 88)
print(f"{hong.average:.1f}")
hong.math = 100
print(f"{hong.average:.1f}")
```

실행 결과:

```text
87.7
91.7
```

setter가 없는 property에 대입하면 오류가 발생하므로, 읽기 전용 값으로도 쓸 수 있습니다. 다만 모든 속성에 property를 붙일 필요는 없습니다. **검사가 필요하거나 계산으로 얻는 값**에만 쓰세요.

## 13.9 상속: 기존 클래스를 확장하기

### 비슷한 클래스가 늘어날 때

학생, 교사, 직원은 모두 이름과 나이를 가집니다. 클래스마다 같은 코드를 복사하면, 수정할 때 모든 곳을 고쳐야 합니다. **상속(inheritance)**은 기존 클래스의 속성과 메서드를 물려받아 새 클래스를 만드는 문법입니다.

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def introduce(self):
        return f"저는 {self.name}({self.age}세)입니다."


class Student(Person):
    pass


hong = Student("홍길동", 20)
print(hong.introduce())
print(isinstance(hong, Student), isinstance(hong, Person))
```

실행 결과:

```text
저는 홍길동(20세)입니다.
True True
```

- `class Student(Person):`은 `Student`가 `Person`을 상속한다는 뜻입니다.
- 물려받는 쪽을 **자식 클래스(서브클래스)**, 물려주는 쪽을 **부모 클래스(슈퍼클래스)**라고 합니다.
- `Student`에는 아무것도 적지 않았지만 `Person`의 `__init__`과 `introduce()`를 그대로 쓸 수 있습니다.
- 자식 객체는 부모의 인스턴스로도 인정됩니다. "학생은 사람이다"라는 관계가 코드로 표현된 것입니다.

### 자식만의 속성 추가

학생에게는 학번과 점수가 더 필요합니다. 자식 클래스에 `__init__`을 새로 정의하되, 부모 부분은 `super()`로 부모에게 맡깁니다.

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def introduce(self):
        return f"저는 {self.name}({self.age}세)입니다."


class Student(Person):
    def __init__(self, name, age, student_id, score):
        super().__init__(name, age)
        self.student_id = student_id
        self.score = score


class Teacher(Person):
    def __init__(self, name, age, subject):
        super().__init__(name, age)
        self.subject = subject


hong = Student("홍길동", 20, "2026001", 90)
park = Teacher("박선생", 40, "수학")
print(hong.introduce(), hong.student_id, hong.score)
print(park.introduce(), park.subject)
```

실행 결과:

```text
저는 홍길동(20세)입니다. 2026001 90
저는 박선생(40세)입니다. 수학
```

`super().__init__(name, age)`는 부모의 `__init__`을 호출해 `name`과 `age`를 설정합니다. 이 줄을 빼먹으면 `hong.name`에 접근할 때 `AttributeError`가 발생합니다. 자식 `__init__`의 첫 줄에는 거의 항상 `super().__init__(...)`이 온다고 기억하세요.

## 13.10 오버라이딩과 `super()`

### 부모 메서드를 다시 정의하기

자식 클래스에서 부모와 같은 이름의 메서드를 정의하면, 자식의 메서드가 우선합니다. 이를 **오버라이딩(overriding, 재정의)**이라고 합니다.

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def introduce(self):
        return f"저는 {self.name}({self.age}세)입니다."


class Student(Person):
    def __init__(self, name, age, student_id):
        super().__init__(name, age)
        self.student_id = student_id

    def introduce(self):
        return f"저는 {self.name}({self.age}세), 학번 {self.student_id}입니다."


person = Person("김철수", 30)
hong = Student("홍길동", 20, "2026001")
print(person.introduce())
print(hong.introduce())
```

실행 결과:

```text
저는 김철수(30세)입니다.
저는 홍길동(20세), 학번 2026001입니다.
```

같은 `introduce()` 호출인데 객체의 실제 클래스에 따라 다른 메서드가 실행됩니다. 이것이 다음 절 다형성의 바탕입니다.

### `super()`로 부모 동작 재사용

부모 메서드를 완전히 버리지 않고, 결과를 받아 덧붙일 수도 있습니다.

```python
class Student(Person):
    def __init__(self, name, age, student_id):
        super().__init__(name, age)
        self.student_id = student_id

    def introduce(self):
        base = super().introduce()
        return f"{base} 학번은 {self.student_id}입니다."


hong = Student("홍길동", 20, "2026001")
print(hong.introduce())
```

실행 결과:

```text
저는 홍길동(20세)입니다. 학번은 2026001입니다.
```

`super().introduce()`는 부모 버전의 메서드를 호출합니다. 부모의 소개 문구가 바뀌어도 자식은 자동으로 따라갑니다.

### 상속을 쓸 때의 기준

상속은 "`A`는 `B`의 한 종류이다(is-a)" 관계일 때만 쓰세요.

- 학생은 사람이다 → 상속 적합
- 자동차는 엔진이다 → 부적합. 자동차가 엔진을 **가진다(has-a)** 관계이므로, 속성에 엔진 객체를 담는 방식(13.12)이 맞습니다.

억지로 상속하면 관계없는 기능까지 물려받아 코드가 꼬입니다. 애매하면 상속보다 조합(객체를 속성으로 담기)을 먼저 검토하세요.

## 13.11 다형성: 같은 호출, 다른 동작

### 도형들의 넓이

원, 사각형, 삼각형은 모두 "넓이를 구할 수 있다"는 공통점이 있지만 계산법은 다릅니다. 각 클래스가 같은 이름의 `area()` 메서드를 가지면, 호출하는 쪽은 종류를 몰라도 됩니다.

```python
import math


class Circle:
    def __init__(self, radius):
        self.radius = radius

    def area(self):
        return math.pi * self.radius ** 2


class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height


class Triangle:
    def __init__(self, base, height):
        self.base = base
        self.height = height

    def area(self):
        return self.base * self.height / 2


shapes = [Circle(5), Rectangle(4, 6), Triangle(10, 3)]
for shape in shapes:
    print(f"{type(shape).__name__}: {shape.area():.1f}")
print(f"합계: {sum(shape.area() for shape in shapes):.1f}")
```

실행 결과:

```text
Circle: 78.5
Rectangle: 24.0
Triangle: 15.0
합계: 117.5
```

이것이 **다형성(polymorphism)**입니다. 같은 `area()` 호출이 객체의 종류에 따라 다르게 동작합니다. 조건문으로 종류를 나눠 계산하던 방식과 비교해 보세요. 새 도형이 추가되어도 반복문 코드는 그대로이고, 클래스 하나만 추가하면 됩니다.

### 상속과 함께 쓰는 다형성

부모 클래스로 공통 틀을 정하고 자식이 각자 구현하면, 의도가 더 분명해집니다.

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


class Duck(Animal):
    def sound(self):
        return "꽥꽥"


animals = [Dog("바둑이"), Cat("나비"), Duck("도널드")]
for animal in animals:
    print(f"{animal.name}: {animal.sound()}")
```

실행 결과:

```text
바둑이: 멍멍
나비: 야옹
도널드: 꽥꽥
```

파이썬은 상속 관계가 없어도 같은 이름의 메서드만 있으면 다형성이 동작합니다(앞의 도형 예제). 이를 "오리처럼 걷고 오리처럼 울면 오리로 취급한다"는 뜻에서 덕 타이핑(duck typing)이라 부릅니다. 그래도 공통 부모를 두면 "이 메서드들을 반드시 가져야 한다"는 약속이 코드에 드러나므로, 설계가 커질수록 상속 쪽이 안전합니다.

## 13.12 객체들의 리스트와 객체 간 협력

### 객체를 리스트에 담기

실제 프로그램에서는 객체 하나가 아니라 객체들의 모음을 다룹니다. 리스트에 객체를 담으면 9장의 반복문 패턴이 그대로 적용됩니다.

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
]

for student in students:
    print(student)

average = sum(s.score for s in students) / len(students)
best = max(students, key=lambda s: s.score)
print(f"평균: {average:.1f}")
print(f"최고: {best}")
```

실행 결과:

```text
홍길동(90점)
김철수(85점)
이영희(95점)
박민수(72점)
평균: 85.5
최고: 이영희(95점)
```

10장에서 배운 `key=lambda ...`가 객체에도 그대로 쓰입니다. 정렬도 마찬가지입니다.

```python
students.sort(key=lambda s: s.score, reverse=True)
print([str(s) for s in students])
```

실행 결과:

```text
['이영희(95점)', '홍길동(90점)', '김철수(85점)', '박민수(72점)']
```

### 객체 안에 객체: 조합

객체의 속성에 다른 객체(또는 객체들의 리스트)를 담으면, 객체들이 협력하는 구조가 됩니다. 이를 **조합(composition)**이라고 합니다. 학급이 학생들을 가지는 관계가 대표적입니다.

```python
class Classroom:
    def __init__(self, name):
        self.name = name
        self.students = []

    def add(self, student):
        self.students.append(student)

    def average(self):
        if not self.students:
            return 0
        return sum(s.score for s in self.students) / len(self.students)

    def __str__(self):
        return f"{self.name} (학생 {len(self.students)}명, 평균 {self.average():.1f})"


room = Classroom("1학년 2반")
room.add(Student("홍길동", 90))
room.add(Student("김철수", 85))
print(room)
```

실행 결과:

```text
1학년 2반 (학생 2명, 평균 87.5)
```

`Classroom`은 평균 계산을 학생 객체들의 `score`에 맡기고, 자신은 모으고 관리하는 일에 집중합니다. 각 클래스가 자기 책임만 지는 것이 좋은 설계의 핵심입니다.

## 13.13 실전 패턴

### 패턴 1. 값 객체: 좌표·금액처럼 묶이는 값

함께 다녀야 하는 값들을 클래스로 묶으면 인자 전달이 깔끔해집니다.

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def distance_to(self, other):
        return ((self.x - other.x) ** 2 + (self.y - other.y) ** 2) ** 0.5

    def __str__(self):
        return f"({self.x}, {self.y})"


p1 = Point(0, 0)
p2 = Point(3, 4)
print(p1, p2, p1.distance_to(p2))
```

실행 결과:

```text
(0, 0) (3, 4) 5.0
```

### 패턴 2. 상태 관리: 할 일·주문 상태

객체가 자기 상태를 들고, 메서드로만 상태를 바꾸게 하면 규칙을 한곳에 모을 수 있습니다.

```python
class Todo:
    def __init__(self, title):
        self.title = title
        self.done = False

    def complete(self):
        self.done = True

    def __str__(self):
        mark = "x" if self.done else " "
        return f"[{mark}] {self.title}"


todos = [Todo("파이썬 복습"), Todo("운동하기")]
todos[0].complete()
for todo in todos:
    print(todo)
```

실행 결과:

```text
[x] 파이썬 복습
[ ] 운동하기
```

### 패턴 3. 카운터·누적기

13.7의 클래스 변수로 만든 객체 수를 세는 패턴입니다. 장바구니처럼 항목을 쌓는 객체에도 응용됩니다.

```python
class Cart:
    def __init__(self):
        self.items = []

    def add(self, name, price):
        self.items.append((name, price))

    def total(self):
        return sum(price for _, price in self.items)


cart = Cart()
cart.add("아메리카노", 4500)
cart.add("케이크", 6000)
print(f"총 {len(cart.items)}개, {cart.total():,}원")
```

실행 결과:

```text
총 2개, 10,500원
```

### 패턴 4. 딕셔너리에서 객체로, 객체에서 딕셔너리로

파일·JSON과 주고받을 때는 딕셔너리 형태가 필요합니다(12장). 변환 메서드를 두면 경계가 분명해집니다.

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def to_dict(self):
        return {"name": self.name, "score": self.score}

    @classmethod
    def from_dict(cls, data):
        return cls(data["name"], data["score"])


hong = Student.from_dict({"name": "홍길동", "score": 90})
print(hong.name, hong.score)
print(hong.to_dict())
```

실행 결과:

```text
홍길동 90
{'name': '홍길동', 'score': 90}
```

`@classmethod`는 객체가 아니라 클래스 자체를 받는 메서드입니다. 첫 매개변수 `cls`에 클래스가 들어오며, `cls(...)`로 객체를 만드는 "대안 생성자" 패턴에 자주 쓰입니다.

### 패턴 5. 비교와 정렬 기준 정하기

`key=lambda` 없이 객체끼리 직접 비교하게 하려면 `__lt__`(작다) 같은 비교 메서드를 정의합니다.

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def __lt__(self, other):
        return self.score < other.score

    def __str__(self):
        return f"{self.name}({self.score}점)"


students = [Student("홍길동", 90), Student("김철수", 85), Student("이영희", 95)]
print([str(s) for s in sorted(students)])
print(max(students))
```

실행 결과:

```text
['김철수(85점)', '홍길동(90점)', '이영희(95점)']
이영희(95점)
```

### 패턴 6. 같은 객체인지, 같은 값인지

객체 비교에서 `==`는 기본적으로 "같은 객체인가"를 봅니다. 값이 같으면 같다고 인정하려면 `__eq__`를 정의합니다.

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y


p1 = Point(1, 2)
p2 = Point(1, 2)
print(p1 == p2, p1 is p2)
```

실행 결과:

```text
True False
```

`==`(값이 같은가)와 `is`(같은 객체인가)의 구분은 3장에서 배운 것과 같습니다.

### 패턴 7. 정적 메서드: 클래스에 딸린 도구 함수

객체 상태와 무관하지만 클래스와 개념적으로 묶이는 함수는 `@staticmethod`로 둡니다.

```python
class Temperature:
    @staticmethod
    def celsius_to_fahrenheit(celsius):
        return celsius * 9 / 5 + 32


print(Temperature.celsius_to_fahrenheit(100))
print(Temperature.celsius_to_fahrenheit(0))
```

실행 결과:

```text
212.0
32.0
```

`self`도 `cls`도 받지 않으며, 객체를 만들지 않고 클래스 이름으로 호출합니다. 남용하면 그냥 모듈 함수와 다를 바 없으므로, 해당 클래스와 강하게 묶인 변환·검사에만 쓰세요.

## 13.14 흔한 오류 모음

### 오류 1. 메서드에 `self` 빼먹기

```python
# 오류 예제: 실행하면 TypeError 발생
class Student:
    def __init__(self, name):
        self.name = name

    def introduce():
        print("안녕하세요")


hong = Student("홍길동")
hong.introduce()
```

```text
TypeError: Student.introduce() takes 0 positional arguments but 1 was given
```

호출한 객체가 자동으로 들어가는데 받을 자리가 없다는 뜻입니다. 클래스 안 메서드의 첫 매개변수는 항상 `self`입니다(`@staticmethod`·`@classmethod` 제외).

### 오류 2. 속성 앞에 `self.` 빼먹기

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        score = score

    def show(self):
        print(self.name)


hong = Student("홍길동", 90)
hong.show()
print(hong.__dict__)
```

실행 결과:

```text
홍길동
{'name': '홍길동'}
```

`score = score`는 지역 변수에 자기 자신을 대입할 뿐, 속성이 만들어지지 않습니다. 오류 없이 실행되므로 더 위험합니다. `__init__`에서는 모든 속성에 `self.`가 붙었는지 확인하세요.

### 오류 3. 클래스와 객체 혼동

```python
# 오류 예제: 실행하면 TypeError 발생
class Student:
    def __init__(self, name):
        self.name = name


print(Student.name)
```

```text
AttributeError: type object 'Student' has no attribute 'name'
```

`name`은 객체마다 있는 인스턴스 속성이라 클래스 자체에는 없습니다. 먼저 `hong = Student("홍길동")`으로 객체를 만들어야 합니다. 반대로 메서드를 클래스에서 부를 때는 객체를 인자로 넘겨야 합니다(13.3).

### 오류 4. 가변 기본값 공유

```python
class Student:
    def __init__(self, name, subjects=[]):
        self.name = name
        self.subjects = subjects


hong = Student("홍길동")
kim = Student("김철수")
hong.subjects.append("수학")
print(kim.subjects)
```

실행 결과:

```text
['수학']
```

10장에서 배운 함정이 `__init__`에서도 그대로입니다. `subjects=None`으로 받고 `self.subjects = subjects if subjects is not None else []`로 새로 만드세요.

### 오류 5. `super().__init__()` 빼먹기

```python
# 오류 예제: 실행하면 AttributeError 발생
class Person:
    def __init__(self, name):
        self.name = name


class Student(Person):
    def __init__(self, name, score):
        self.score = score


hong = Student("홍길동", 90)
print(hong.name)
```

```text
AttributeError: 'Student' object has no attribute 'name'
```

자식 `__init__`이 부모 `__init__`을 자동으로 불러 주지 않습니다. 자식 `__init__` 첫 줄에 `super().__init__(name)`을 넣으세요.

### 오류 6. `__str__`에서 문자열 아닌 값 반환

```python
# 오류 예제: 실행하면 TypeError 발생
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def __str__(self):
        return self.score


hong = Student("홍길동", 90)
print(hong)
```

```text
TypeError: __str__ returned non-string (type int)
```

`__str__`과 `__repr__`은 반드시 문자열을 반환해야 합니다. f-string으로 감싸세요.

### 오류 7. 객체 복사는 참조 복사

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score


hong = Student("홍길동", 90)
alias = hong
alias.score = 50
print(hong.score, hong is alias)
```

실행 결과:

```text
50 True
```

6장에서 배운 리스트 별칭과 같습니다. 객체를 대입하면 같은 객체를 가리키는 이름이 하나 더 생길 뿐입니다. 진짜 복사본이 필요하면 새 객체를 만들거나 `copy` 모듈의 `copy.copy()`를 쓰세요.

## 종합 예제: 클래스로 다시 만드는 프로그램

### 종합 예제 1. 학생 성적 관리 (파일 저장 연계)

9~12장에서 만든 성적 프로그램을 `Student` 클래스 중심으로 다시 만듭니다. 점수 검사는 property로, 저장은 12장의 CSV로 처리합니다.

```python
import csv


class Student:
    def __init__(self, name, korean, english, math):
        self.name = name
        self.korean = korean
        self.english = english
        self.math = math

    @property
    def total(self):
        return self.korean + self.english + self.math

    @property
    def average(self):
        return self.total / 3

    @property
    def grade(self):
        if self.average >= 90:
            return "A"
        elif self.average >= 80:
            return "B"
        elif self.average >= 70:
            return "C"
        else:
            return "D"

    def to_row(self):
        return [self.name, self.korean, self.english, self.math]

    def __str__(self):
        return (f"{self.name}: 총점 {self.total}, "
                f"평균 {self.average:.1f}, 학점 {self.grade}")


students = [
    Student("홍길동", 90, 85, 88),
    Student("김철수", 95, 92, 87),
    Student("이영희", 78, 84, 80),
]

students.sort(key=lambda s: s.average, reverse=True)
for rank, student in enumerate(students, start=1):
    print(f"{rank}위 {student}")

with open("students.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["이름", "국어", "영어", "수학"])
    for student in students:
        writer.writerow(student.to_row())

loaded = []
with open("students.csv", "r", encoding="utf-8", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        loaded.append(Student(row["이름"], int(row["국어"]),
                              int(row["영어"]), int(row["수학"])))

print(f"불러온 학생 {len(loaded)}명, "
      f"전체 평균 {sum(s.average for s in loaded) / len(loaded):.1f}")
```

실행 결과:

```text
1위 김철수: 총점 274, 평균 91.3, 학점 A
2위 홍길동: 총점 263, 평균 87.7, 학점 B
3위 이영희: 총점 242, 평균 80.7, 학점 B
불러온 학생 3명, 전체 평균 86.6
```

딕셔너리 버전과 비교해 보세요. 총점·평균·학점 계산이 `Student` 안에 모였고, 파일 변환은 `to_row()`와 생성자가 맡습니다. 계산 규칙이 바뀌면 클래스 한 곳만 고치면 됩니다.

### 종합 예제 2. 카페 주문 관리 (상속·다형성·조합)

메뉴 항목을 클래스로 만들고, 할인 메뉴는 상속으로 확장합니다. 주문(`Order`)은 항목들을 담는 조합 구조입니다.

```python
class MenuItem:
    def __init__(self, name, price):
        self.name = name
        self.price = price

    def final_price(self):
        return self.price

    def __str__(self):
        return f"{self.name} {self.final_price():,}원"


class DiscountItem(MenuItem):
    def __init__(self, name, price, rate):
        super().__init__(name, price)
        self.rate = rate

    def final_price(self):
        return int(self.price * (1 - self.rate))

    def __str__(self):
        return (f"{self.name} {self.price:,}원 → "
                f"{self.final_price():,}원 ({int(self.rate * 100)}% 할인)")


class Order:
    def __init__(self, customer):
        self.customer = customer
        self.items = []

    def add(self, item, count=1):
        for _ in range(count):
            self.items.append(item)

    def total(self):
        return sum(item.final_price() for item in self.items)

    def receipt(self):
        lines = [f"=== {self.customer}님 주문 ==="]
        for item in self.items:
            lines.append(f"- {item}")
        lines.append(f"합계: {self.total():,}원")
        return "\n".join(lines)


order = Order("홍길동")
order.add(MenuItem("아메리카노", 4500), 2)
order.add(DiscountItem("치즈케이크", 6000, 0.2))
order.add(MenuItem("카페라테", 5000))
print(order.receipt())
```

실행 결과:

```text
=== 홍길동님 주문 ===
- 아메리카노 4,500원
- 아메리카노 4,500원
- 치즈케이크 6,000원 → 4,800원 (20% 할인)
- 카페라테 5,000원
합계: 18,800원
```

`Order.total()`은 항목이 일반 메뉴인지 할인 메뉴인지 묻지 않습니다. 각 객체가 자기 `final_price()`로 답하는 다형성 덕분입니다. 새 할인 정책이 생겨도 `Order` 코드는 바뀌지 않습니다.

## 실습 문제

> 정답과 해설은 장 끝에 있습니다. 학생 배포 시 정답 부분을 제외하세요.

### 문제 1. 책 클래스 (기초)

제목(`title`), 저자(`author`), 가격(`price`)을 속성으로 갖는 `Book` 클래스를 만들고, 객체 두 개를 만들어 정보를 출력하세요.

### 문제 2. 직사각형 (기초)

가로(`width`), 세로(`height`)를 받아 넓이(`area()`)와 둘레(`perimeter()`)를 반환하는 `Rectangle` 클래스를 만드세요. 가로 4, 세로 6인 객체로 확인하세요.

### 문제 3. `__str__` 적용 (기초)

문제 1의 `Book`에 `__str__`을 추가해 `print(book)`이 `제목 - 저자 (가격원)` 형태로 출력되게 하세요. 가격은 천 단위 쉼표를 넣으세요.

### 문제 4. 계좌 이체 (응용)

13.8의 `BankAccount`(`_balance`, `deposit()`, `withdraw()`, `get_balance()`)에 다른 계좌로 돈을 보내는 `transfer(other, amount)` 메서드를 추가하세요. 잔액이 부족하면 이체하지 않고 메시지를 출력해야 합니다.

### 문제 5. 클래스 변수로 세기 (응용)

`Car` 클래스를 만들고, 만든 자동차 수를 클래스 변수 `count`로 세세요. 자동차 3대를 만든 뒤 `Car.count`가 3인지 확인하세요.

### 문제 6. property로 검사하기 (응용)

`Person` 클래스의 나이(`age`)를 property로 만들어, 0 미만이거나 150을 넘는 값을 대입하면 거부하고 기존 값을 유지하게 하세요.

### 문제 7. 상속으로 확장하기 (응용)

이름(`name`)과 소리(`sound()`)를 가진 `Animal` 클래스를 만들고, 이를 상속한 `Dog`와 `Cat`이 각자 다른 소리를 내게 하세요. 객체들을 리스트에 담아 반복문으로 출력하세요.

### 문제 8. 직원과 관리자 (응용)

이름과 기본급을 가진 `Employee` 클래스에 급여를 반환하는 `pay()`를 만들고, 이를 상속한 `Manager`는 기본급에 보너스 20%를 더해 반환하게 오버라이딩하세요. `super()`를 활용하세요.

### 문제 9. 객체 리스트 분석 (응용)

`Student`(이름, 점수) 객체 5개를 리스트에 담고, 평균 점수, 최고 점수 학생, 80점 이상인 학생 수를 구하세요.

### 문제 10. 도서관 관리 (심화)

`Book`(제목, 저자, 대출 여부)과 `Library`(책 목록, `add()`, `borrow(title)`, `available()` 대출 가능한 책 제목 목록)를 만들어, 대출과 반납(`return_book(title)`)이 동작하게 하세요. 이미 대출 중인 책은 빌릴 수 없어야 합니다.

### 문제 11. 파일 저장 연계 (심화)

문제 9의 학생 목록을 12장의 방식으로 `students.txt`에 `이름,점수` 형식으로 저장하고, 다시 읽어 `Student` 객체 목록으로 복원한 뒤 출력하세요.

### 문제 12. 오류 찾기 (심화)

아래 코드의 문제 3개를 찾고 고치세요.

```python
# 오류 예제: 아래 코드에서 문제 3개를 찾으세요
class Student:
    subjects = []

    def __init__(self, name, score):
        self.name = name
        score = score

    def introduce():
        print(f"저는 {self.name}입니다.")


hong = Student("홍길동", 90)
hong.subjects.append("수학")
kim = Student("김철수", 85)
print(kim.subjects)
hong.introduce()
```

## 장 정리

| 개념 | 핵심 |
|---|---|
| 클래스 / 객체 | 설계도와 실물. `Student(...)`로 객체 생성 |
| `__init__` / `self` | 객체 초기화 메서드. `self`는 호출한 객체 자신 |
| 속성 / 메서드 | 객체의 데이터와 동작. 점(`.`) 표기로 접근 |
| `__str__` / `__repr__` | 사용자용 / 개발자용 문자열 표현. 반드시 문자열 반환 |
| 클래스 변수 | 모든 객체가 공유. 클래스 이름으로 접근·변경 |
| 캡슐화 | `_` 접두사 약속, `@property`로 검사·계산 |
| 상속 / `super()` | 부모의 기능을 물려받고, 부모 메서드는 `super()`로 호출 |
| 오버라이딩 | 자식이 부모 메서드를 다시 정의 |
| 다형성 | 같은 호출이 객체 종류에 따라 다르게 동작 |
| 조합 | 객체를 속성으로 담아 협력. has-a 관계 |

클래스는 새 문법 덩어리라기보다, 지금까지 배운 변수·함수·딕셔너리를 "데이터와 동작을 함께 묶는" 방식으로 재배열한 것입니다. 딕셔너리로 표현하던 대상이 눈에 보이면, 클래스로 만들 수 있는지 먼저 떠올려 보세요.

## 자기 점검 체크리스트

- [ ] 클래스와 객체의 차이를 붕어빵 틀 비유 없이도 설명할 수 있다.
- [ ] `hong.introduce()`에서 `self`에 무엇이 들어가는지 말할 수 있다.
- [ ] 속성은 `__init__`에서 모두 선언해야 하는 이유를 설명할 수 있다.
- [ ] `__str__`을 정의해 객체를 보기 좋게 출력할 수 있다.
- [ ] 클래스 변수와 인스턴스 변수를 구분하고, 공유 리스트 함정을 피할 수 있다.
- [ ] `@property`로 값 검사를 넣을 수 있다.
- [ ] 자식 `__init__`에서 `super().__init__()`이 필요한 이유를 설명할 수 있다.
- [ ] 오버라이딩과 다형성의 관계를 예로 설명할 수 있다.
- [ ] 상속(is-a)과 조합(has-a) 중 어느 쪽이 맞는지 판단할 수 있다.
- [ ] 객체 리스트를 정렬·검색·집계할 수 있다.

## 다음 장 예고

14장에서는 지금까지 배운 모든 것을 모아 종합 예제를 완성합니다. 입력·조건·반복·함수·모듈·예외·파일·클래스를 하나의 프로그램으로 엮어, 성적 관리 프로그램과 카페 주문 프로그램을 최종 형태로 만듭니다. 이 장의 `Student`와 `Order` 클래스가 그 뼈대가 됩니다.

## 실습 정답과 해설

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
