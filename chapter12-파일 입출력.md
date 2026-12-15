# 12장. 파일 입출력

> 지금까지 만든 프로그램에는 치명적인 약점이 하나 있습니다. 성적 분석 프로그램도, 카페 주문 프로그램도 종료되는 순간 변수에 담긴 값이 모두 사라집니다. 다음에 실행하면 처음부터 다시 입력해야 합니다. 이 장에서는 **파일 입출력**을 배웁니다. `open()`과 `with` 문으로 텍스트 파일을 쓰고 읽으면, 성적표·주문 내역·메모를 저장해 두었다가 다음 실행 때 다시 불러올 수 있습니다. 11장에서 예고한 `FileNotFoundError` 처리와, 파일을 안전하게 닫아 주는 `with` 문의 역할도 이 장에서 완성합니다.

- **강의 시간:** 1주 4시간 (50분 수업 + 10분 휴식 × 4교시 기준)
- **기준 버전:** Python 3.10 이상
- **준비물:** Python이 설치된 컴퓨터, 코드 편집기(VS Code 권장)
- **선수 지식:** 11장. 모듈과 예외 처리 입문 (`try-except`, `FileNotFoundError` 예고), 9장. 반복문, 7장. 딕셔너리, 4장. 문자열 (`split()`, `strip()`)

## 학습 목표

이 장을 마치면 다음을 할 수 있습니다.

1. 변수(메모리)와 파일의 차이를 설명하고, 왜 파일 저장이 필요한지 말할 수 있다.
2. `open()`의 열기 모드(`r`, `w`, `a`)를 구분하고, `w` 모드가 기존 내용을 지운다는 점을 설명할 수 있다.
3. `encoding="utf-8"`을 지정해 한글이 깨지지 않게 파일을 쓰고 읽을 수 있다.
4. `with` 문으로 파일을 열고, 블록이 끝나면 자동으로 닫히는 원리를 설명할 수 있다.
5. `write()`와 `writelines()`로 문자열과 목록을 파일에 저장할 수 있다.
6. `read()`, `readline()`, `readlines()`, `for` 순회 중 상황에 맞는 읽기 방법을 고를 수 있다.
7. 파일에서 읽은 문자열을 `strip()`, `split()`, `int()` 등으로 원하는 자료형으로 되돌릴 수 있다.
8. 파일 경로(상대 경로·절대 경로)를 이해하고, `pathlib`로 파일 존재 여부를 확인할 수 있다.
9. `csv` 모듈로 표 형태의 데이터를 저장하고 불러올 수 있다.
10. `FileNotFoundError` 등 파일 관련 예외를 `try-except`로 처리할 수 있다.

## 4시간 강의 흐름

| 교시 | 내용 | 핵심 활동 |
|---|---|---|
| 1교시 | 12.1 파일이란 무엇인가, 12.2 `open()`과 열기 모드, 12.3 `with` 문 | 첫 파일 만들고 탐색기에서 확인하기 |
| 2교시 | 12.4 파일에 쓰기, 12.5 파일에서 읽기 | 메모 저장하고 다시 불러오기 |
| 3교시 | 12.6 추가 모드와 덮어쓰기 주의, 12.7 경로와 `pathlib`, 12.8 구조 있는 데이터 저장 | 성적 데이터를 파일로 주고받기 |
| 4교시 | 12.9 CSV 파일, 12.10 파일 예외 처리, 12.11 실전 패턴, 12.12 흔한 오류, 종합 예제·실습 | 성적표 저장·불러오기 완성 |

> **강의 운영 팁:** 이 장은 코드 실행 결과가 화면이 아니라 **파일**로 남는 첫 장입니다. 예제를 실행한 뒤에는 반드시 탐색기(파일 관리자)에서 파일이 생겼는지, 메모장으로 열어 내용이 맞는지 함께 확인하세요. "코드는 돌아갔는데 파일이 어디 있지?"라는 질문이 가장 많이 나오는 장이므로, 작업 폴더(현재 폴더)가 어디인지 12.7에서 확실히 짚어 주세요. 또 `w` 모드가 기존 파일을 지운다는 점은 실습 파일로 직접 지워 보며 체감시키는 편이 빠릅니다. 중요한 파일로는 절대 시연하지 마세요.

---

## 12.1 파일이란 무엇인가

### 프로그램이 끝나면 사라지는 값

지금까지의 프로그램은 값을 변수에 담았습니다. 변수는 컴퓨터의 **메모리(RAM)**에 저장되는데, 메모리는 프로그램이 종료되면 그 프로그램이 쓰던 공간을 반납합니다. 그래서 카페 프로그램에서 받은 주문 내역도, 성적 분석 결과도 프로그램을 끄는 순간 사라졌습니다.

**파일(file)**은 하드디스크나 SSD 같은 저장 장치에 이름 붙여 보관하는 데이터입니다. 프로그램이 종료되어도, 컴퓨터를 껐다 켜도 파일은 그대로 남습니다. 파일에 저장하면 다음이 가능해집니다.

1. **다음 실행 때 이어서 쓰기**: 어제 입력한 성적표를 오늘 불러와 분석합니다.
2. **다른 프로그램과 주고받기**: 내 프로그램이 만든 파일을 엑셀이나 메모장에서 엽니다.
3. **많은 데이터 다루기**: 학생 1,000명의 점수를 코드에 적는 대신 파일에서 읽습니다.

### 텍스트 파일과 바이너리 파일

파일은 크게 두 종류로 나눌 수 있습니다.

| 종류 | 내용 | 예 |
|---|---|---|
| 텍스트 파일 | 사람이 읽을 수 있는 문자 | `.txt`, `.csv`, `.py`, `.md` |
| 바이너리 파일 | 문자가 아닌 바이트 데이터 | `.jpg`, `.png`, `.mp3`, `.zip` |

이 장에서는 텍스트 파일만 다룹니다. 바이너리 파일은 모드에 `b`를 붙여(`"rb"`, `"wb"`) 다루는데, 이미지·음성 처리는 이 과정의 범위를 넘습니다.

### 이번 장에서 만들 것

메모를 파일에 쓰고 다시 읽는 것부터 시작해, 성적 데이터를 저장했다가 불러와 평균을 구하고, 마지막에는 CSV 형식의 성적표를 저장·불러오는 프로그램까지 완성합니다. 종합 예제에서는 9~11장의 성적 분석·카페 프로그램에 "저장" 기능을 붙입니다.

## 12.2 `open()`과 열기 모드

### 기본 형태

파일을 다루는 첫 단계는 `open()`으로 파일을 여는 것입니다.

```text
파일객체 = open("파일이름", "모드", encoding="utf-8")
```

- 첫 번째 인자: 파일 이름(또는 경로)
- 두 번째 인자: **열기 모드** — 읽을 것인지, 쓸 것인지
- `encoding="utf-8"`: 문자를 어떤 규칙으로 저장·해석할지 (아래에서 설명)

`open()`은 파일 자체가 아니라, 파일을 읽고 쓰는 통로인 **파일 객체**를 반환합니다. 다 쓴 뒤에는 `close()`로 닫아야 합니다. 닫지 않으면 쓴 내용이 파일에 완전히 기록되지 않을 수 있고, 다른 프로그램이 파일을 열지 못할 수도 있습니다.

### 열기 모드 세 가지

| 모드 | 이름 | 파일이 없으면 | 파일이 있으면 | 용도 |
|---|---|---|---|---|
| `"r"` | 읽기 (read) | 오류 발생 | 내용 그대로 읽음 | 저장된 데이터 불러오기 |
| `"w"` | 쓰기 (write) | 새로 만듦 | **기존 내용을 모두 지우고** 처음부터 씀 | 새로 저장하기 |
| `"a"` | 추가 (append) | 새로 만듦 | 기존 내용 뒤에 이어 씀 | 로그·기록 쌓기 |

모드를 생략하면 `"r"`이 기본값입니다. 그래도 이 장에서는 의도를 분명히 하기 위해 항상 모드를 적겠습니다.

가장 중요한 주의점은 `"w"` 모드입니다. 파일을 여는 순간 기존 내용이 지워집니다. 한 글자도 쓰지 않고 닫아도 파일은 빈 파일이 됩니다. 이 함정은 12.6에서 다시 다룹니다.

### 인코딩: 한글이 깨지는 이유

컴퓨터는 문자를 숫자로 저장합니다. 어떤 문자를 어떤 숫자로 바꿀지 정한 규칙이 **인코딩(encoding)**입니다. 전 세계 문자를 다룰 수 있는 표준이 **UTF-8**이고, 파이썬 소스 파일도 UTF-8을 씁니다.

문제는 `open()`의 기본 인코딩이 운영체제 설정을 따른다는 점입니다. 한국어 윈도우에서는 기본값이 `cp949`인 경우가 많아, UTF-8로 저장된 파일을 그냥 열면 한글이 깨지거나 `UnicodeDecodeError`가 발생합니다. 반대로 내 컴퓨터에서 잘 열리는 파일이 다른 컴퓨터에서 깨질 수도 있습니다.

해결책은 간단합니다. **파일을 열 때는 항상 `encoding="utf-8"`을 적으세요.** 쓰기와 읽기 양쪽에 같은 인코딩을 지정하면 어디서든 한글이 온전합니다.

### 첫 파일 만들기

```python
f = open("memo.txt", "w", encoding="utf-8")
f.write("오늘 배운 것: 파일 입출력\n")
f.write("내일 배울 것: 클래스\n")
f.close()
print("저장 완료")
```

실행 결과:

```text
저장 완료
```

화면에는 "저장 완료"만 나오지만, 프로그램 파일과 같은 폴더에 `memo.txt`가 생겼습니다. 메모장으로 열어 보면 두 줄이 들어 있습니다. `write()`는 문자열을 그대로 쓰며, 줄바꿈은 `\n`을 직접 넣어야 합니다. `print()`와 달리 자동으로 줄을 바꿔 주지 않습니다.

### 없는 파일 읽기

`"r"` 모드로 없는 파일을 열면 11장에서 예고한 `FileNotFoundError`가 발생합니다.

```python
# 오류 예제: 실행하면 FileNotFoundError 발생
f = open("없는파일.txt", "r", encoding="utf-8")
```

```text
FileNotFoundError: [Errno 2] No such file or directory: '없는파일.txt'
```

이 오류를 어떻게 부드럽게 처리하는지는 12.10에서 배웁니다.

## 12.3 `with` 문: 안전하게 열고 닫기

### `close()`를 빼먹으면

12.2의 코드는 `close()`를 직접 호출했습니다. 그런데 쓰는 도중 오류가 발생하면 `close()`까지 실행이 닿지 못해 파일이 열린 채 남습니다. 또 코드가 길어지면 `close()`를 빼먹기 쉽습니다.

11장에서 배운 `finally`로 감싸면 오류가 나도 닫을 수 있지만, 파일마다 이 구조를 쓰는 것은 번거롭습니다. 그래서 파이썬은 파일 전용 문법인 **`with` 문**을 제공합니다.

### `with` 문의 형태

```python
with open("memo.txt", "w", encoding="utf-8") as f:
    f.write("with 문으로 저장한 메모\n")
    f.write("블록이 끝나면 자동으로 닫힙니다.\n")

print("저장 완료")
```

실행 결과:

```text
저장 완료
```

동작 방식은 이렇습니다.

1. `open(...)`으로 파일을 열고, 파일 객체를 `as` 뒤의 변수 `f`에 담습니다.
2. 들여쓴 블록 안에서 `f`로 읽고 씁니다.
3. 블록이 끝나면 — 정상 종료든 오류 발생이든 — 파일이 **자동으로 닫힙니다**.

`close()`를 적을 필요가 없고, 빼먹을 수도 없습니다. **파일을 열 때는 항상 `with` 문을 쓰는 것이 원칙**입니다. 이 장의 이후 예제는 모두 `with` 문을 사용합니다.

### 블록 밖에서는 쓸 수 없다

블록을 벗어나면 파일은 이미 닫힌 상태입니다.

```python
with open("memo.txt", "r", encoding="utf-8") as f:
    content = f.read()

print(content)
```

실행 결과:

```text
with 문으로 저장한 메모
블록이 끝나면 자동으로 닫힙니다.

```

읽은 내용은 변수 `content`에 담아 두었으므로 블록 밖에서도 출력할 수 있습니다. 반대로 블록 밖에서 `f.read()`를 호출하면 닫힌 파일이라는 오류(`ValueError: I/O operation on closed file.`)가 발생합니다. **파일 작업은 블록 안에서, 결과 사용은 변수에 담아서 밖에서**가 기본 패턴입니다.

> 참고: `with` 문은 파일 외에도 "쓰고 나면 정리해야 하는 것"에 쓰이는 범용 문법입니다. 지금은 파일 전용으로 기억해도 충분합니다.

## 12.4 파일에 쓰기

### `write()`: 문자열 쓰기

`write(문자열)`은 문자열을 파일에 쓰고, 쓴 문자 수를 반환합니다. 숫자나 리스트는 쓸 수 없으므로 문자열로 바꿔야 합니다. f-string을 쓰면 변환과 서식을 한 번에 처리할 수 있습니다.

```python
name = "홍길동"
score = 95

with open("result.txt", "w", encoding="utf-8") as f:
    f.write(f"이름: {name}\n")
    f.write(f"점수: {score}점\n")
    f.write(f"평균: {score / 1:.1f}\n")

print("result.txt에 저장했습니다.")
```

실행 결과:

```text
result.txt에 저장했습니다.
```

`result.txt`의 내용:

```text
이름: 홍길동
점수: 95점
평균: 95.0
```

숫자를 그대로 쓰려고 하면 오류가 납니다.

```python
# 오류 예제: 실행하면 TypeError 발생
with open("result.txt", "w", encoding="utf-8") as f:
    f.write(95)
```

```text
TypeError: write() argument must be str, not int
```

### `writelines()`: 목록 한 번에 쓰기

문자열 목록이 있으면 `writelines()`로 한 번에 쓸 수 있습니다. 이름과 달리 줄바꿈을 넣어 주지는 않으므로, 각 문자열 끝에 `\n`이 있어야 합니다.

```python
menus = ["아메리카노\n", "카페라떼\n", "바닐라라떼\n"]

with open("menu.txt", "w", encoding="utf-8") as f:
    f.writelines(menus)

print("메뉴를 저장했습니다.")
```

목록의 원소에 `\n`이 없다면 컴프리헨션으로 붙여서 넘기면 됩니다.

```python
menus = ["아메리카노", "카페라떼", "바닐라라떼"]

with open("menu.txt", "w", encoding="utf-8") as f:
    f.writelines([menu + "\n" for menu in menus])
```

### 반복문으로 한 줄씩 쓰기

데이터가 목록에 있으면 반복문이 가장 읽기 쉽습니다. 성적 목록을 한 줄에 하나씩 저장해 봅시다.

```python
scores = [88, 95, 72, 100, 64]

with open("scores.txt", "w", encoding="utf-8") as f:
    for score in scores:
        f.write(f"{score}\n")

print(f"{len(scores)}개의 점수를 저장했습니다.")
```

실행 결과:

```text
5개의 점수를 저장했습니다.
```

`scores.txt`에는 88, 95, 72, 100, 64가 한 줄씩 들어갑니다. 이 파일은 12.5에서 다시 읽어 평균을 구하는 데 사용합니다.

### `print()`로 파일에 쓰기

`print()`에 `file=` 인자를 주면 화면 대신 파일로 출력됩니다. 줄바꿈이 자동으로 붙고, 숫자도 그대로 넘길 수 있어 편리합니다.

```python
with open("report.txt", "w", encoding="utf-8") as f:
    print("성적 보고서", file=f)
    print("총점:", 419, file=f)
    print("평균:", 83.8, file=f)
```

`report.txt`의 내용:

```text
성적 보고서
총점: 419
평균: 83.8
```

다만 `print(..., file=f)`는 화면 출력 코드를 파일 출력으로 바꿀 때 유용하고, 데이터 저장에는 `write()`와 f-string 조합이 형식을 정확히 통제할 수 있어 더 자주 쓰입니다.

## 12.5 파일에서 읽기

읽기 방법은 네 가지가 있습니다. 파일 크기와 목적에 따라 고르면 됩니다.

| 방법 | 반환값 | 어울리는 상황 |
|---|---|---|
| `read()` | 파일 전체를 하나의 문자열로 | 짧은 파일, 전체를 한 번에 처리 |
| `readline()` | 한 줄 문자열 | 한 줄씩 직접 제어 |
| `readlines()` | 줄 문자열들의 리스트 | 줄 목록이 필요할 때 |
| `for line in f:` | 한 줄씩 순회 | 큰 파일, 줄 단위 처리 (가장 권장) |

### `read()`: 전체 읽기

```python
with open("memo.txt", "r", encoding="utf-8") as f:
    content = f.read()

print(content)
print(f"총 {len(content)}자")
```

실행 결과 (12.3에서 저장한 `memo.txt` 기준):

```text
with 문으로 저장한 메모
블록이 끝나면 자동으로 닫힙니다.

총 35자
```

줄바꿈 문자 `\n`도 글자 수에 포함됩니다. 파일이 아주 크면 전체를 메모리에 올리므로, 큰 파일에는 아래의 순회 방식이 안전합니다.

### 한 줄씩 순회하기 (가장 권장)

파일 객체는 반복문으로 한 줄씩 꺼낼 수 있습니다. 줄 끝의 `\n`은 `strip()`으로 제거하는 것이 습관입니다.

```python
with open("menu.txt", "r", encoding="utf-8") as f:
    for line in f:
        menu = line.strip()
        print(f"- {menu}")
```

실행 결과:

```text
- 아메리카노
- 카페라떼
- 바닐라라떼
```

`strip()`을 빼면 각 줄 끝에 원래 `\n`이 남아 있어, `print()`의 줄바꿈까지 겹쳐 빈 줄이 사이사이 끼어듭니다. **파일에서 읽은 줄은 먼저 `strip()`**이라고 기억하세요.

### `readlines()`: 리스트로 읽기

```python
with open("menu.txt", "r", encoding="utf-8") as f:
    lines = f.readlines()

print(lines)
menus = [line.strip() for line in lines]
print(menus)
```

실행 결과:

```text
['아메리카노\n', '카페라떼\n', '바닐라라떼\n']
['아메리카노', '카페라떼', '바닐라라떼']
```

각 원소에 `\n`이 붙어 있는 것을 확인할 수 있습니다. 줄 개수를 세거나 인덱스로 접근해야 할 때 유용합니다.

### `readline()`: 한 줄만 읽기

첫 줄만 필요하거나, 형식이 정해진 파일의 머리말을 먼저 읽을 때 씁니다.

```python
with open("menu.txt", "r", encoding="utf-8") as f:
    first = f.readline().strip()
    second = f.readline().strip()

print(f"첫 메뉴: {first}")
print(f"둘째 메뉴: {second}")
```

실행 결과:

```text
첫 메뉴: 아메리카노
둘째 메뉴: 카페라떼
```

파일 끝에 도달한 뒤 `readline()`을 또 호출하면 빈 문자열 `""`이 반환됩니다. 오류가 아니라는 점에 주의하세요.

### 읽은 값을 숫자로 되돌리기

파일에 저장되는 것은 전부 문자입니다. `scores.txt`의 `88`도 숫자 88이 아니라 문자열 `"88\n"`입니다. 계산하려면 `strip()` 후 `int()`로 변환해야 합니다.

```python
scores = []

with open("scores.txt", "r", encoding="utf-8") as f:
    for line in f:
        scores.append(int(line.strip()))

print(scores)
print(f"평균: {sum(scores) / len(scores):.1f}")
```

실행 결과:

```text
[88, 95, 72, 100, 64]
평균: 83.8
```

12.4에서 저장한 점수가 그대로 복원됐습니다. **쓸 때는 f-string으로 문자열로, 읽을 때는 `int()`·`float()`로 숫자로** — 이 왕복이 파일 입출력의 기본입니다.

빈 줄이 섞여 있을 수 있는 파일이라면, 변환 전에 빈 줄을 건너뛰는 방어가 필요합니다.

```python
scores = []

with open("scores.txt", "r", encoding="utf-8") as f:
    for line in f:
        text = line.strip()
        if text:  # 빈 줄 건너뛰기
            scores.append(int(text))

print(scores)
```

## 12.6 추가 모드와 덮어쓰기 주의

### `"a"` 모드: 뒤에 이어 쓰기

기록을 쌓아 가는 파일에는 추가 모드 `"a"`를 씁니다. 기존 내용은 그대로 두고 파일 끝부터 이어 씁니다.

```python
with open("log.txt", "w", encoding="utf-8") as f:
    f.write("프로그램 시작\n")

with open("log.txt", "a", encoding="utf-8") as f:
    f.write("주문 1건 처리\n")
    f.write("주문 2건 처리\n")

with open("log.txt", "r", encoding="utf-8") as f:
    print(f.read())
```

실행 결과:

```text
프로그램 시작
주문 1건 처리
주문 2건 처리

```

날짜·시각과 함께 기록하면 간단한 로그 파일이 됩니다. 11장에서 배운 `datetime`과 조합해 보세요.

```python
from datetime import datetime

now = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
with open("log.txt", "a", encoding="utf-8") as f:
    f.write(f"[{now}] 프로그램 종료\n")

print("로그를 기록했습니다.")
```

### `"w"` 모드의 위험성 재확인

같은 파일에 `"w"`로 다시 열면 이전 내용이 사라집니다.

```python
with open("log.txt", "w", encoding="utf-8") as f:
    f.write("새로 시작\n")

with open("log.txt", "r", encoding="utf-8") as f:
    print(f.read())
```

실행 결과:

```text
새로 시작

```

앞에서 쌓은 로그가 전부 지워졌습니다. 그래서 모드를 고를 때는 이렇게 판단합니다.

- 매번 새로 저장하는 데이터(성적표, 설정) → `"w"`
- 계속 쌓이는 기록(로그, 주문 내역, 일기) → `"a"`
- 읽기만 할 때 → `"r"`

실수로 지우는 사고를 막으려면, 중요한 파일은 쓰기 전에 존재 여부를 확인하거나(12.7), 백업 복사본을 만드는 습관이 좋습니다.

### 모드 조합 맛보기

모드 뒤에 `+`를 붙이면 읽기와 쓰기를 함께 할 수 있습니다(`"r+"`, `"w+"`). 다만 파일 위치(커서) 관리가 필요해 초보 단계에서는 자주 쓰지 않습니다. **읽을 때는 `"r"`로 열고, 쓸 때는 `"w"`나 `"a"`로 여는** 분리된 방식이 단순하고 안전합니다. 내용을 고쳐야 할 때는 "읽어서 → 수정해서 → 다시 쓰기"의 3단계로 처리합니다(12.11 패턴 5).

## 12.7 경로와 `pathlib` 맛보기

### 파일은 어디에 생기는가

지금까지 파일 이름만 적었는데, 파일은 **현재 작업 폴더(current working directory)**에 만들어졌습니다. 보통은 실행하는 `.py` 파일이 있는 폴더와 같지만, 편집기 설정에 따라 다를 수 있습니다. "파일이 안 보여요"의 대부분은 작업 폴더가 예상과 다른 경우입니다.

파일의 위치를 나타내는 문자열을 **경로(path)**라고 합니다.

| 종류 | 예 | 의미 |
|---|---|---|
| 상대 경로 | `"memo.txt"` | 현재 작업 폴더 기준 |
| 상대 경로 | `"data/memo.txt"` | 현재 폴더 아래 `data` 폴더 안 |
| 상대 경로 | `"../memo.txt"` | 한 단계 위 폴더 |
| 절대 경로 | `"C:/Users/student/memo.txt"` | 드라이브부터 전체 위치 (윈도우) |
| 절대 경로 | `"/home/student/memo.txt"` | 루트부터 전체 위치 (맥·리눅스) |

경로 구분자는 운영체제마다 다릅니다(윈도우는 `\`, 맥·리눅스는 `/`). 파이썬에서는 윈도우에서도 `/`를 쓸 수 있으니, 문자열 안에서는 `/`로 통일하는 편이 편합니다. `\`를 쓰려면 `"C:\\Users\\..."`처럼 이스케이프해야 하는 번거로움도 피할 수 있습니다.

### 하위 폴더에 저장하기

폴더가 이미 있으면 경로에 폴더 이름을 붙이면 됩니다.

```python
# data 폴더가 미리 있어야 합니다
with open("data/scores.txt", "w", encoding="utf-8") as f:
    f.write("88\n95\n")

print("data 폴더에 저장했습니다.")
```

폴더가 없으면 `FileNotFoundError`가 발생합니다. `open()`은 파일은 만들어 주지만 폴더까지 만들어 주지는 않습니다.

### `pathlib`: 경로를 객체로 다루기

11장에서 예고한 `pathlib` 모듈을 쓰면 경로 확인과 폴더 만들기를 깔끔하게 할 수 있습니다.

```python
from pathlib import Path

path = Path("memo.txt")
print(path.exists())   # 파일이 있는가?
print(path.name)       # 파일 이름
print(path.suffix)     # 확장자
```

실행 결과 (`memo.txt`가 있는 경우):

```text
True
memo.txt
.txt
```

폴더를 만들고 그 안에 저장하는 코드는 이렇습니다.

```python
from pathlib import Path

folder = Path("data")
folder.mkdir(exist_ok=True)  # 이미 있어도 오류 없음

path = folder / "scores.txt"  # / 연산자로 경로 연결
with open(path, "w", encoding="utf-8") as f:
    f.write("88\n95\n72\n")

print(f"{path}에 저장했습니다.")
```

실행 결과:

```text
data/scores.txt에 저장했습니다.
```

`folder / "scores.txt"`처럼 `/` 연산자로 경로를 잇는 것이 `pathlib`의 특징입니다. 운영체제에 맞는 구분자는 알아서 처리됩니다. `open()`은 문자열 경로와 `Path` 객체를 모두 받습니다.

덮어쓰기 전에 확인하는 방어 코드도 만들 수 있습니다.

```python
from pathlib import Path

path = Path("important.txt")
if path.exists():
    print("이미 있는 파일입니다. 덮어쓰지 않습니다.")
else:
    with open(path, "w", encoding="utf-8") as f:
        f.write("중요한 내용\n")
    print("새로 저장했습니다.")
```

## 12.8 구조 있는 데이터 저장하기

### 한 줄에 한 사람: 구분자로 나누기

실제 데이터는 값 하나가 아니라 이름·점수처럼 여러 값이 묶인 레코드입니다. 한 줄에 한 사람을 적고, 값 사이를 쉼표 같은 **구분자**로 나누는 방식이 기본입니다.

```python
students = [
    ("홍길동", 88),
    ("김철수", 95),
    ("이영희", 72),
]

with open("students.txt", "w", encoding="utf-8") as f:
    for name, score in students:
        f.write(f"{name},{score}\n")

print("학생 정보를 저장했습니다.")
```

`students.txt`의 내용:

```text
홍길동,88
김철수,95
이영희,72
```

### 불러와서 딕셔너리 목록으로 복원하기

읽을 때는 4장에서 배운 `split(",")`으로 나누고, 점수는 `int()`로 되돌립니다.

```python
students = []

with open("students.txt", "r", encoding="utf-8") as f:
    for line in f:
        name, score = line.strip().split(",")
        students.append({"이름": name, "점수": int(score)})

for student in students:
    print(student)

average = sum(s["점수"] for s in students) / len(students)
print(f"평균: {average:.1f}")
```

실행 결과:

```text
{'이름': '홍길동', '점수': 88}
{'이름': '김철수', '점수': 95}
{'이름': '이영희', '점수': 72}
평균: 85.0
```

7장에서 배운 "딕셔너리 목록" 구조가 파일에서 그대로 복원됐습니다. 저장 형식을 정할 때의 원칙은 두 가지입니다.

1. **쓸 때 정한 형식을 읽을 때 똑같이 해석한다.** 구분자, 순서, 자료형 변환을 양쪽에서 맞춥니다.
2. **구분자가 데이터 안에 들어가지 않게 한다.** 이름에 쉼표가 들어가면 `split(",")`이 깨집니다. 이 문제를 해결하는 표준 도구가 12.9의 `csv` 모듈입니다.

### 여러 과목 점수 저장하기

값이 많아져도 원리는 같습니다.

```python
records = [
    ("홍길동", 88, 92, 79),
    ("김철수", 95, 88, 91),
]

with open("grades.txt", "w", encoding="utf-8") as f:
    for name, korean, english, math in records:
        f.write(f"{name},{korean},{english},{math}\n")

with open("grades.txt", "r", encoding="utf-8") as f:
    for line in f:
        parts = line.strip().split(",")
        name = parts[0]
        scores = [int(p) for p in parts[1:]]
        print(f"{name}: 총점 {sum(scores)}, 평균 {sum(scores) / len(scores):.1f}")
```

실행 결과:

```text
홍길동: 총점 259, 평균 86.3
김철수: 총점 274, 평균 91.3
```

### JSON 맛보기

딕셔너리·리스트 구조를 그대로 저장하고 싶을 때는 **JSON** 형식이 널리 쓰입니다. 표준 모듈 `json`이 변환을 맡습니다.

```python
import json

data = {"이름": "홍길동", "점수": [88, 92, 79], "합격": True}

with open("student.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)

with open("student.json", "r", encoding="utf-8") as f:
    loaded = json.load(f)

print(loaded)
print(loaded["점수"])
```

실행 결과:

```text
{'이름': '홍길동', '점수': [88, 92, 79], '합격': True}
[88, 92, 79]
```

`ensure_ascii=False`를 주면 한글이 깨지지 않고 그대로 저장됩니다. 숫자·불리언·리스트·딕셔너리가 자료형 그대로 복원되는 것이 JSON의 장점입니다. 설정 파일이나 프로그램끼리 주고받는 데이터에 자주 쓰이며, 자세한 활용은 이후 과정에서 다룹니다.

## 12.9 CSV 파일

### CSV란 무엇인가

**CSV(Comma-Separated Values)**는 값을 쉼표로 구분한 표 형태의 텍스트 파일입니다. 엑셀에서도 열 수 있어, 성적표·주문 내역 같은 표 데이터를 주고받는 표준 형식으로 널리 쓰입니다. 12.8에서 손으로 만든 `students.txt`가 사실 CSV와 같은 모양입니다.

차이는 `csv` 모듈이 다음을 대신 처리해 준다는 점입니다.

- 값 안에 쉼표나 따옴표가 있어도 안전하게 감싸서 저장
- 머리말(헤더) 행을 딕셔너리 키로 활용

### `csv.writer`로 쓰기

```python
import csv

rows = [
    ["이름", "국어", "영어", "수학"],
    ["홍길동", 88, 92, 79],
    ["김철수", 95, 88, 91],
    ["이영희", 72, 85, 90],
]

with open("grades.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerows(rows)

print("grades.csv를 저장했습니다.")
```

CSV 파일을 열 때는 `newline=""`를 함께 적는 것이 `csv` 모듈의 규칙입니다. 빼먹으면 윈도우에서 빈 줄이 사이사이 끼어들 수 있습니다. 파일 내용은 이렇습니다.

```text
이름,국어,영어,수학
홍길동,88,92,79
김철수,95,88,91
이영희,72,85,90
```

한 행씩 쓰려면 `writerow()`를 반복하면 됩니다.

### `csv.reader`로 읽기

```python
import csv

with open("grades.csv", "r", encoding="utf-8", newline="") as f:
    reader = csv.reader(f)
    header = next(reader)  # 머리말 행 건너뛰기
    print("머리말:", header)
    for row in reader:
        name = row[0]
        scores = [int(value) for value in row[1:]]
        print(f"{name}: 평균 {sum(scores) / len(scores):.1f}")
```

실행 결과:

```text
머리말: ['이름', '국어', '영어', '수학']
홍길동: 평균 86.3
김철수: 평균 91.3
이영희: 평균 82.3
```

읽어 온 값은 전부 문자열이므로, 숫자는 `int()`로 변환해야 합니다. CSV도 결국 텍스트 파일이라는 점을 잊지 마세요.

### `DictReader`로 딕셔너리로 읽기

머리말이 있는 CSV는 `DictReader`로 읽으면 각 행이 딕셔너리가 되어 열 이름으로 접근할 수 있습니다.

```python
import csv

with open("grades.csv", "r", encoding="utf-8", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        total = int(row["국어"]) + int(row["영어"]) + int(row["수학"])
        print(f"{row['이름']}: 총점 {total}")
```

실행 결과:

```text
홍길동: 총점 259
김철수: 총점 274
이영희: 총점 247
```

열 순서가 바뀌어도 이름으로 찾으니 안전합니다. 반대로 쓸 때는 `DictWriter`가 있으며, 종합 예제에서 사용합니다.

> 엑셀에서 한글 CSV가 깨져 보인다면 인코딩 문제입니다. 엑셀 전용으로는 `encoding="utf-8-sig"`로 저장하면 한글이 정상 표시됩니다. 프로그램끼리 주고받을 때는 일반 `utf-8`을 쓰세요.

## 12.10 파일 예외 처리

파일 작업은 실패할 수 있는 대표적인 작업입니다. 파일이 없을 수도, 폴더가 없을 수도, 인코딩이 다를 수도 있습니다. 11장에서 배운 `try-except`를 파일에 적용합니다.

### 자주 만나는 파일 예외

| 예외 | 상황 |
|---|---|
| `FileNotFoundError` | 읽으려는 파일이 없음, 저장할 폴더가 없음 |
| `PermissionError` | 권한이 없거나, 다른 프로그램이 파일을 열고 있음 |
| `IsADirectoryError` | 폴더를 파일처럼 열려고 함 |
| `UnicodeDecodeError` | 인코딩이 맞지 않아 문자로 해석 실패 |

### 없는 파일 부드럽게 처리하기

처음 실행할 때는 저장 파일이 없는 것이 정상입니다. 오류로 죽는 대신 빈 데이터로 시작하게 만들면 프로그램이 매끄럽습니다.

```python
def load_scores(filename):
    """파일에서 점수 목록을 읽는다. 파일이 없으면 빈 목록을 반환한다."""
    try:
        with open(filename, "r", encoding="utf-8") as f:
            return [int(line.strip()) for line in f if line.strip()]
    except FileNotFoundError:
        print(f"{filename} 파일이 없어 빈 목록으로 시작합니다.")
        return []

scores = load_scores("scores.txt")
print(scores)
missing = load_scores("아직없는파일.txt")
print(missing)
```

실행 결과:

```text
[88, 95, 72, 100, 64]
아직없는파일.txt 파일이 없어 빈 목록으로 시작합니다.
[]
```

### 인코딩 오류 처리하기

다른 인코딩으로 저장된 파일을 UTF-8로 읽으면 `UnicodeDecodeError`가 발생합니다. 이 예외는 `ValueError`의 하위 종류라서, 따로 잡으려면 이름을 명시합니다.

```python
# cp949로 저장된 파일을 만드는 예제 (시연용)
with open("old.txt", "w", encoding="cp949") as f:
    f.write("옛날 인코딩으로 저장된 파일\n")

try:
    with open("old.txt", "r", encoding="utf-8") as f:
        print(f.read())
except UnicodeDecodeError:
    print("인코딩이 맞지 않습니다. 파일의 저장 형식을 확인하세요.")
```

실행 결과:

```text
인코딩이 맞지 않습니다. 파일의 저장 형식을 확인하세요.
```

근본 해결책은 처음부터 양쪽 모두 `encoding="utf-8"`로 통일하는 것입니다. 예외 처리는 그래도 실패했을 때의 안전망입니다.

### 데이터 형식이 깨진 경우

파일 내용은 사람이 메모장으로 고칠 수도 있어서, 숫자가 있어야 할 자리에 문자가 들어 있을 수 있습니다. 변환 실패(`ValueError`)까지 함께 대비하면 더 튼튼해집니다.

```python
def load_scores_safe(filename):
    scores = []
    try:
        with open(filename, "r", encoding="utf-8") as f:
            for line in f:
                text = line.strip()
                if not text:
                    continue
                try:
                    scores.append(int(text))
                except ValueError:
                    print(f"숫자가 아닌 줄을 건너뜁니다: {text}")
    except FileNotFoundError:
        print(f"{filename} 파일이 없습니다.")
    return scores

with open("mixed.txt", "w", encoding="utf-8") as f:
    f.write("88\n결석\n95\n")

print(load_scores_safe("mixed.txt"))
```

실행 결과:

```text
숫자가 아닌 줄을 건너뜁니다: 결석
[88, 95]
```

파일 전체를 여는 실패와 한 줄 변환 실패를 따로 처리하는 구조입니다. 11장에서 배운 "짧은 `try` 원칙"이 여기서도 적용됩니다.

## 12.11 실전 패턴

### 패턴 1: 저장하고 불러오는 함수 쌍 만들기

파일 입출력은 함수로 감싸면 프로그램 구조가 깔끔해집니다. 저장 함수와 불러오기 함수를 쌍으로 만드세요.

```python
def save_scores(filename, scores):
    with open(filename, "w", encoding="utf-8") as f:
        for score in scores:
            f.write(f"{score}\n")

def load_scores(filename):
    try:
        with open(filename, "r", encoding="utf-8") as f:
            return [int(line.strip()) for line in f if line.strip()]
    except FileNotFoundError:
        return []

save_scores("scores.txt", [88, 95, 72, 100, 64])
print(load_scores("scores.txt"))
```

실행 결과:

```text
[88, 95, 72, 100, 64]
```

### 패턴 2: 한 줄 메모 추가하기 (일기장)

`"a"` 모드와 날짜를 조합하면 간단한 기록 프로그램이 됩니다.

```python
from datetime import date

def add_diary(text):
    today = date.today().isoformat()
    with open("diary.txt", "a", encoding="utf-8") as f:
        f.write(f"{today} {text}\n")

add_diary("파일 입출력을 배웠다.")
add_diary("with 문이 편하다.")

with open("diary.txt", "r", encoding="utf-8") as f:
    print(f.read())
```

실행 결과 (날짜는 실행한 날 기준):

```text
2026-12-15 파일 입출력을 배웠다.
2026-12-15 with 문이 편하다.

```

### 패턴 3: 단어 개수 세기

파일 전체를 읽어 단어로 나누면 간단한 텍스트 분석이 됩니다.

```python
from collections import Counter

with open("memo.txt", "w", encoding="utf-8") as f:
    f.write("파이썬 파일 입출력 파이썬 반복문 파일\n")

with open("memo.txt", "r", encoding="utf-8") as f:
    words = f.read().split()

counter = Counter(words)
for word, count in counter.most_common():
    print(f"{word}: {count}")
```

실행 결과:

```text
파이썬: 2
파일: 2
입출력: 1
반복문: 1
```

11장에서 배운 `Counter`와 파일 읽기의 조합입니다.

### 패턴 4: 조건에 맞는 줄만 골라 저장하기

읽으면서 거르고, 결과를 새 파일에 쓰는 패턴입니다.

```python
passed = []

with open("students.txt", "r", encoding="utf-8") as f:
    for line in f:
        name, score = line.strip().split(",")
        if int(score) >= 80:
            passed.append(f"{name},{score}")

with open("passed.txt", "w", encoding="utf-8") as f:
    for record in passed:
        f.write(record + "\n")

print(f"합격자 {len(passed)}명을 passed.txt에 저장했습니다.")
```

실행 결과 (`students.txt`에 홍길동 88, 김철수 95, 이영희 72가 있는 경우):

```text
합격자 2명을 passed.txt에 저장했습니다.
```

### 패턴 5: 파일 내용 수정하기 (읽기 → 수정 → 다시 쓰기)

파일 중간만 고치는 기능은 없습니다. 전체를 읽어 메모리에서 수정한 뒤, `"w"` 모드로 다시 쓰는 것이 표준 방법입니다.

```python
with open("menu.txt", "r", encoding="utf-8") as f:
    menus = [line.strip() for line in f]

menus = ["아이스아메리카노" if menu == "아메리카노" else menu for menu in menus]
menus.append("녹차라떼")

with open("menu.txt", "w", encoding="utf-8") as f:
    for menu in menus:
        f.write(menu + "\n")

print(menus)
```

실행 결과:

```text
['아이스아메리카노', '카페라떼', '바닐라라떼', '녹차라떼']
```

### 패턴 6: 설정 파일 읽고 쓰기

`키=값` 형식으로 설정을 저장하면 다음 실행 때 이어서 쓸 수 있습니다.

```python
def save_settings(settings):
    with open("settings.txt", "w", encoding="utf-8") as f:
        for key, value in settings.items():
            f.write(f"{key}={value}\n")

def load_settings():
    settings = {}
    try:
        with open("settings.txt", "r", encoding="utf-8") as f:
            for line in f:
                key, value = line.strip().split("=", 1)
                settings[key] = value
    except FileNotFoundError:
        pass  # 설정 파일이 없으면 빈 딕셔너리 반환
    return settings

save_settings({"사용자": "홍길동", "테마": "어두움", "언어": "한국어"})
print(load_settings())
```

실행 결과:

```text
{'사용자': '홍길동', '테마': '어두움', '언어': '한국어'}
```

`split("=", 1)`은 첫 번째 `=`에서만 나누라는 뜻이라, 값 안에 `=`가 있어도 안전합니다.

### 패턴 7: 백업 복사본 만들기

덮어쓰기 전에 복사본을 남기면 실수를 되돌릴 수 있습니다. `shutil` 모듈의 `copy()`가 파일 복사를 맡습니다.

```python
import shutil
from pathlib import Path

source = Path("students.txt")
if source.exists():
    shutil.copy(source, "students_backup.txt")
    print("백업을 만들었습니다.")
else:
    print("백업할 파일이 없습니다.")
```

실행 결과:

```text
백업을 만들었습니다.
```

## 12.12 흔한 오류 모음

### 오류 1: `close()` 빼먹기 / `with` 없이 열기 (오류 없이 틀림)

```python
# 나쁜 예: 닫는 것을 잊기 쉽고, 오류 시 파일이 열린 채 남음
f = open("memo.txt", "w", encoding="utf-8")
f.write("메모\n")
# close() 없음
```

프로그램이 종료되면 결국 닫히지만, 그 전까지 쓴 내용이 파일에 반영되지 않을 수 있습니다. 항상 `with` 문을 쓰세요.

### 오류 2: `"w"` 모드로 기존 파일 지우기 (오류 없이 틀림)

```python
# 나쁜 예: 기록을 쌓으려 했는데 매번 지워짐
with open("diary.txt", "w", encoding="utf-8") as f:
    f.write("오늘의 일기\n")
```

일기·로그처럼 쌓는 파일은 `"a"` 모드여야 합니다. 모드를 고르기 전에 "새로 쓸 것인가, 이어 쓸 것인가"를 먼저 정하세요.

### 오류 3: 인코딩 생략으로 한글 깨짐

```python
# 나쁜 예: 운영체제 기본 인코딩에 맡김
with open("memo.txt", "r") as f:
    print(f.read())
```

한국어 윈도우에서는 `cp949`로 읽으려다 UTF-8 파일이 깨지거나 오류가 납니다. 읽기와 쓰기 모두 `encoding="utf-8"`을 명시하세요.

### 오류 4: 줄바꿈 `\n` 빼먹기 (오류 없이 틀림)

```python
# 나쁜 예: 모든 값이 한 줄에 붙어 버림
with open("scores.txt", "w", encoding="utf-8") as f:
    for score in [88, 95, 72]:
        f.write(f"{score}")
```

파일 내용은 `889572`가 됩니다. `write()`는 줄바꿈을 넣어 주지 않으므로 `\n`을 직접 붙여야 합니다.

### 오류 5: 읽은 줄의 `\n`을 지우지 않기 (오류 없이 틀림)

```python
# 나쁜 예: 이름 뒤에 줄바꿈이 붙은 채 비교
with open("menu.txt", "r", encoding="utf-8") as f:
    for line in f:
        if line == "카페라떼":  # 실제로는 "카페라떼\n"이라 일치하지 않음
            print("찾았습니다")
```

비교·변환 전에 `line.strip()`으로 다듬는 습관이 필요합니다. `int("88\n")`은 다행히 동작하지만, 문자열 비교는 그렇지 않습니다.

### 오류 6: 숫자를 문자열로 바꾸지 않고 쓰기 (`TypeError`)

```python
# 오류 예제: 실행하면 TypeError 발생
with open("scores.txt", "w", encoding="utf-8") as f:
    f.write(88)
```

`write()`는 문자열만 받습니다. f-string(`f"{score}\n"`)이나 `str()`로 변환하세요. 반대로 읽은 값은 문자열이므로 계산 전에 `int()`·`float()`로 되돌려야 합니다.

### 오류 7: 작업 폴더 착각으로 파일 못 찾기 (`FileNotFoundError`)

파일이 분명히 있는데 `FileNotFoundError`가 난다면, 대개 현재 작업 폴더가 예상과 다릅니다. 아래 코드로 작업 폴더를 확인하세요.

```python
from pathlib import Path

print(Path.cwd())
```

편집기에서 파일을 실행할 때 작업 폴더는 보통 열린 폴더(워크스페이스)입니다. 데이터 파일은 그 폴더 안에 두거나, `data/scores.txt`처럼 경로를 정확히 적으세요.

### 오류를 고치는 순서

1. traceback 맨 아래 줄에서 예외 종류를 확인합니다.
2. `FileNotFoundError`면 파일 이름 오타와 작업 폴더(`Path.cwd()`)를 확인합니다.
3. 한글이 깨지면 읽기와 쓰기 양쪽의 `encoding="utf-8"`을 확인합니다.
4. 내용이 한 줄로 붙었으면 `\n`을, 비교가 안 되면 `strip()`을 확인합니다.
5. 내용이 사라졌으면 `"w"`와 `"a"`를 혼동하지 않았는지 확인합니다.

## 종합 예제: 저장되는 프로그램 만들기

### 종합 예제 1. 성적표 저장·불러오기 (CSV)

학생별 과목 점수를 CSV 파일에 저장하고, 다시 불러와 평균과 학점을 계산하는 프로그램입니다. 파일이 없으면 기본 데이터로 시작합니다.

```python
import csv
from pathlib import Path

FILENAME = "report_card.csv"
FIELDNAMES = ["이름", "국어", "영어", "수학"]


def save_grades(students):
    """학생 목록(딕셔너리 리스트)을 CSV 파일에 저장한다."""
    with open(FILENAME, "w", encoding="utf-8", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=FIELDNAMES)
        writer.writeheader()
        writer.writerows(students)


def load_grades():
    """CSV 파일에서 학생 목록을 불러온다. 파일이 없으면 빈 목록을 반환한다."""
    if not Path(FILENAME).exists():
        return []
    students = []
    with open(FILENAME, "r", encoding="utf-8", newline="") as f:
        reader = csv.DictReader(f)
        for row in reader:
            students.append({
                "이름": row["이름"],
                "국어": int(row["국어"]),
                "영어": int(row["영어"]),
                "수학": int(row["수학"]),
            })
    return students


def grade_of(average):
    if average >= 90:
        return "A"
    if average >= 80:
        return "B"
    if average >= 70:
        return "C"
    return "F"


def main():
    students = load_grades()
    if not students:
        print("저장된 성적표가 없어 기본 데이터로 시작합니다.")
        students = [
            {"이름": "홍길동", "국어": 88, "영어": 92, "수학": 79},
            {"이름": "김철수", "국어": 95, "영어": 88, "수학": 91},
            {"이름": "이영희", "국어": 72, "영어": 85, "수학": 90},
        ]
        save_grades(students)
        print(f"{FILENAME}에 성적표를 저장했습니다.")

    for student in students:
        scores = [student["국어"], student["영어"], student["수학"]]
        average = sum(scores) / len(scores)
        print(f"{student['이름']}: 평균 {average:.1f} ({grade_of(average)})")


if __name__ == "__main__":
    main()
```

첫 실행 결과 (`report_card.csv`가 없을 때):

```text
저장된 성적표가 없어 기본 데이터로 시작합니다.
report_card.csv에 성적표를 저장했습니다.
홍길동: 평균 86.3 (B)
김철수: 평균 91.3 (A)
이영희: 평균 82.3 (B)
```

두 번째 실행에서는 저장된 파일을 불러오므로 앞의 두 줄 없이 성적만 출력됩니다. 메모장이나 엑셀로 `report_card.csv`를 열어 점수를 고친 뒤 다시 실행하면, 고친 값이 반영되는 것을 확인할 수 있습니다. **프로그램 밖에서 데이터를 고칠 수 있다**는 것이 파일 저장의 큰 장점입니다.

### 종합 예제 2. 카페 주문 내역 기록과 매출 집계

11장 카페 프로그램에 주문 내역 저장을 붙입니다. 주문할 때마다 파일에 한 줄씩 추가(`"a"` 모드)하고, 프로그램이 끝나면 파일을 다시 읽어 총매출을 집계합니다.

```python
from datetime import datetime

MENU = {
    "아메리카노": 4500,
    "카페라떼": 5000,
    "바닐라라떼": 5500,
}
LOG_FILE = "orders.txt"


def record_order(menu_name, price):
    """주문 한 건을 파일 끝에 기록한다."""
    now = datetime.now().strftime("%Y-%m-%d %H:%M")
    with open(LOG_FILE, "a", encoding="utf-8") as f:
        f.write(f"{now},{menu_name},{price}\n")


def total_sales():
    """주문 기록 파일을 읽어 총매출과 주문 건수를 반환한다."""
    total = 0
    count = 0
    try:
        with open(LOG_FILE, "r", encoding="utf-8") as f:
            for line in f:
                parts = line.strip().split(",")
                if len(parts) != 3:
                    continue
                total += int(parts[2])
                count += 1
    except FileNotFoundError:
        return 0, 0
    return total, count


def main():
    orders = ["아메리카노", "카페라떼", "아메리카노", "없는메뉴"]
    for menu_name in orders:
        try:
            price = MENU[menu_name]
        except KeyError:
            print(f"{menu_name}: 메뉴에 없습니다.")
            continue
        record_order(menu_name, price)
        print(f"{menu_name} {price:,}원 주문 완료")

    total, count = total_sales()
    print(f"누적 주문 {count}건, 총매출 {total:,}원")


if __name__ == "__main__":
    main()
```

첫 실행 결과:

```text
아메리카노 4,500원 주문 완료
카페라떼 5,000원 주문 완료
아메리카노 4,500원 주문 완료
없는메뉴: 메뉴에 없습니다.
누적 주문 3건, 총매출 14,000원
```

`orders.txt`에는 시각, 메뉴, 가격이 쉼표로 구분되어 한 줄씩 쌓입니다.

```text
2026-12-15 10:30,아메리카노,4500
2026-12-15 10:30,카페라떼,5000
2026-12-15 10:30,아메리카노,4500
```

다시 실행하면 주문 3건이 더 쌓여 누적 6건, 총매출 28,000원이 됩니다. 프로그램을 껐다 켜도 기록이 이어지는 것 — 이것이 파일 입출력을 배운 이유입니다. 실제 주문 프로그램에서는 `orders` 목록 대신 `input()`으로 메뉴를 받으면 됩니다.

## 실습 문제

### 기본 실습

**문제 1.** `with` 문을 사용해 `hello.txt` 파일에 "안녕하세요"와 "파이썬 파일 입출력"을 각각 한 줄씩 쓰고, 다시 읽어 화면에 출력하세요. 인코딩은 UTF-8로 지정하세요.

**문제 2.** 이름 목록 `["홍길동", "김철수", "이영희"]`를 `names.txt`에 한 줄에 한 명씩 저장한 뒤, 파일을 읽어 번호를 붙여 `1. 홍길동` 형태로 출력하세요. (힌트: `enumerate()`)

**문제 3.** `numbers.txt`에 1부터 10까지의 숫자를 한 줄에 하나씩 저장하고, 다시 읽어 합계와 평균을 출력하세요.

**문제 4.** `diary.txt`에 `"a"` 모드로 "오늘 파일 입출력을 배웠다."를 한 줄 추가하는 코드를 작성하고, 두 번 실행했을 때 파일 내용이 어떻게 되는지 확인하세요. `"w"` 모드로 바꾸면 무엇이 달라지는지도 설명하세요.

**문제 5.** 아래 파일 내용을 읽어 메뉴와 가격을 분리해 출력하세요. 먼저 `menu_price.txt`를 만드는 코드부터 작성하세요.

```text
아메리카노,4500
카페라떼,5000
바닐라라떼,5500
```

출력 예: `아메리카노: 4,500원`

**문제 6.** 존재하지 않는 파일 `no_file.txt`를 읽으려고 시도하되, `FileNotFoundError`를 처리해 "파일이 없습니다."라고 출력하고 프로그램이 정상 종료되게 하세요.

**문제 7.** `pathlib`의 `Path`를 사용해 `memo.txt` 파일이 있는지 확인하고, 있으면 "파일이 있습니다.", 없으면 "파일이 없습니다."를 출력하세요.

### 응용 실습

**문제 8.** 학생 이름과 점수를 입력받아(예: `홍길동 88`) `students.txt`에 `이름,점수` 형식으로 추가 저장하는 프로그램을 만드세요. 이름을 입력하지 않고 엔터만 치면 종료하고, 지금까지 저장된 전체 목록과 평균을 출력하세요.

**문제 9.** `report_card.csv` 파일을 `csv.DictReader`로 읽어, 평균이 85점 이상인 학생의 이름만 출력하세요. 파일은 종합 예제 1을 실행해 만든 것을 사용하세요.

**문제 10.** 텍스트 파일 `article.txt`를 읽어 전체 글자 수(공백 제외), 단어 수, 줄 수를 출력하세요. 파일 내용은 자유롭게 작성하세요.

### 도전 실습

**문제 11.** 단어장 프로그램을 만드세요. `words.txt`에 `영어단어,뜻` 형식으로 단어를 저장합니다. 기능을 함수로 나누어 구현하세요.

- `add_word(word, meaning)`: 파일 끝에 단어 추가
- `load_words()`: 파일에서 딕셔너리로 불러오기 (파일이 없으면 빈 딕셔너리)
- `quiz()`: 불러온 단어 중 하나를 무작위로 골라 뜻을 묻고, 정답 여부를 출력 (`random` 모듈 사용)

**문제 12.** 아래 코드에서 문제 3개를 찾고, 올바르게 고치세요.

```python
# 오류 예제: 아래 코드에서 문제 3개를 찾으세요
f = open("scores.txt", "w")
for score in [88, 95, 72]:
    f.write(score)

with open("scores.txt", "r") as f:
    for line in f:
        if line == "88":
            print("88점을 찾았습니다")
```

## 장 정리

- 변수는 메모리에 있어 프로그램이 끝나면 사라지지만, 파일은 저장 장치에 남아 다음 실행에서도 쓸 수 있습니다.
- `open("파일이름", "모드", encoding="utf-8")`으로 파일을 엽니다. 모드는 읽기 `"r"`, 쓰기 `"w"`, 추가 `"a"` 세 가지가 기본입니다.
- `"w"` 모드는 여는 순간 기존 내용을 지웁니다. 쌓이는 기록은 `"a"` 모드를 쓰세요.
- 한글 깨짐을 막으려면 읽기와 쓰기 모두 `encoding="utf-8"`을 명시합니다.
- 파일은 항상 `with` 문으로 여세요. 블록이 끝나면 오류가 나도 자동으로 닫힙니다.
- `write()`는 문자열만 받으며 줄바꿈을 넣어 주지 않습니다. f-string과 `\n`을 함께 쓰세요.
- 읽기는 `read()`(전체), `readlines()`(리스트), `for line in f:`(한 줄씩 순회) 중 고릅니다. 큰 파일은 순회가 안전합니다.
- 읽은 줄에는 `\n`이 붙어 있으므로 `strip()`으로 다듬고, 숫자는 `int()`·`float()`로 되돌립니다.
- 한 줄에 한 레코드, 값은 구분자로 나누는 형식이 기본입니다. 쓸 때와 읽을 때의 형식을 똑같이 맞추세요.
- 경로를 잘못 알면 파일을 못 찾습니다. `Path.cwd()`로 작업 폴더를, `Path.exists()`로 존재 여부를 확인하세요.
- 표 데이터는 `csv` 모듈로 저장·불러오고, 열 때는 `newline=""`를 함께 적습니다. 읽은 값은 전부 문자열입니다.
- 구조를 그대로 저장하고 싶으면 `json` 모듈이 편리합니다.
- 파일이 없는 것은 처음 실행 때 정상적인 상황입니다. `FileNotFoundError`를 처리해 빈 데이터로 시작하게 만드세요.
- 파일 내용 수정은 "읽기 → 메모리에서 수정 → 다시 쓰기"의 3단계로 합니다.

## 자기 점검 체크리스트

- [ ] 변수와 파일의 차이를 설명할 수 있다.
- [ ] `"r"`, `"w"`, `"a"` 모드의 차이를 설명할 수 있다.
- [ ] `encoding="utf-8"`을 왜 적는지 설명할 수 있다.
- [ ] `with` 문으로 파일을 쓰고 읽을 수 있다.
- [ ] `write()`에 `\n`을 붙여야 하는 이유를 설명할 수 있다.
- [ ] `read()`, `readlines()`, 순회 읽기를 구분해 쓸 수 있다.
- [ ] 읽은 줄을 `strip()`하고 숫자로 변환할 수 있다.
- [ ] 구분자로 나눈 레코드를 저장하고 딕셔너리 목록으로 복원할 수 있다.
- [ ] `Path.cwd()`와 `Path.exists()`로 경로 문제를 확인할 수 있다.
- [ ] `csv` 모듈로 표 데이터를 저장하고 불러올 수 있다.
- [ ] `FileNotFoundError`를 처리해 파일이 없어도 동작하는 프로그램을 만들 수 있다.
- [ ] 저장 함수와 불러오기 함수를 쌍으로 설계할 수 있다.

## 다음 장 예고

13장에서는 **클래스**를 배웁니다. 지금까지 학생 한 명은 딕셔너리로, 학생 목록은 리스트로 표현했습니다. 데이터가 커지면 "이름과 점수와 학점 계산이 한 묶음"이라는 구조를 코드로 표현하고 싶어집니다. 클래스는 데이터(속성)와 동작(메서드)을 하나로 묶는 설계도이며, 이 장에서 파일로 저장하던 딕셔너리 레코드가 객체로 발전합니다.

## 실습 정답과 해설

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
