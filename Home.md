# Bitblock 파이썬 라이브러리 (pyBitblock)

## 설치
```bash
pip install pyBitblock
```
## BLE 장치 검색
비트블록을 연결하기 위해서는 비트블록의 BLE주소를 알아야 한다. 주변의 BLE 장치를 검색해서 주소를 알 수 있다.  
- 코드
```python
from bitblock import *

ble_list()
```
  
검색된 결과는 rssi의 내림차순으로 표시된다. 보통 가장 위에 표시되는 `BitBlock MINI`의 `address`가 가장 가까이에 있는 비트블록일 가능성이 크다.  
- 결과
```bash
name(BitBlock MINI), address(48:27:E2:38:39:81), rssi(-56)
name(None), address(1F:58:88:6B:72:78), rssi(-58)
name(None), address(53:2B:B3:60:68:6C), rssi(-68)
name(TY), address(84:E3:42:B1:D2:46), rssi(-80)
name(None), address(50:9D:FD:2D:0B:5F), rssi(-90)
name(None), address(48:9D:5A:ED:A5:29), rssi(-94)
name(None), address(1D:D2:AD:3E:30:93), rssi(-94)
name(None), address(76:83:52:22:DA:12), rssi(-96)
```
  
## 보드와 연결
bitblock 라이브러리를 import한 후 보드를 연결한다.  
- 코드 
```python
from bitblock import *

address = '48:27:E2:38:39:81'
board = Bitblock(address)
ret = board.connect()
```
board.connect() 반환값이 `True`이면 연결 성공, `False`이면 주소를 가진 BLE를 찾지 못했거나 연결 실패이다.  

## Display 기능
비트블록의 매트릭스LED(Matrix LED)를 `Display`라고한다. 디스플레이에 관련된 함수는 `board.display` 에 포함되어 있다.

### 컬러 변경  
```python
board.display.color("#00FF00")    # 문자열
board.display.color([0, 255, 0])  # 리스트
board.display.color((0, 255, 0))  # 튜플
```
- 코드 
```python
from bitblock import *

address = '48:27:E2:38:39:81'
board = Bitblock(address)
print(board.connect())

board.display.color('#00FF00')
```
### 심볼 표시
디스플레이에 간단한 심볼을 표시한다.
```
symbol = [0b11110, 0b10101,0b10101,0b10101,0b10101]
board.display.symbol(symbol, '#00FF00')
```  
심볼은 5개의 요소로 구성되고, 하나의 요소는 한 행의 LED를 표시한다. `1`은 LED를 `On`하고 `0`은 LED를 `Off`한다. 각 요소의 `0b`는 파이썬의 이진수 표기법을 나타낸다.
- 코드
```python
from bitblock import *

address = '48:27:E2:38:39:81'
board = Bitblock(address)
print(board.connect())

symbol = [0b11110, 0b10101,0b10101,0b10101,0b10101]
board.display.symbol(symbol, '#00FF00')
```

### 디스플레이 지우기
디스플레이의 모든 LED를 Off시켜서 지운다.
```
board.display.clear()
```
- 코드
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

for i in range(5):
    board.display.color('#00FF00')
    wait(500)    # 500ms 기다리기  
    board.display.clear()
    wait(500)
```
0.5초마다 초록불로 On/Off 하는 코드이다. wait()함수는 밀리초 단위로 설정할 수 있다. 

### 한 줄 켜기 
디스플레이의 한 행을 설정한 패턴을 표시한다. 

```python
symbol = 0b11111
board.display.row(1, symbol, '#00FF00')
```
2진수로 표시된 심볼을 디스플레이의 1번째 라인에 초록색으로 표시한다.  디스플레이는 0행부터 시작된다.
- 코드 
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

symbol = 0b11111
board.display.row(1, symbol, '#00FF00')
```
- 예제  
  
한 행씩 반복해서 표시하는 코드를 아래와 같이 작성할 수 있다.
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

for i in range(5):
    for j in range(5):
        board.display.clear()                       # 이전 줄을 끕니다.
        board.display.row(j, 0b11111, '#00FF00')     # i번째 줄을 표시합니다.
        wait(500)  # 각 줄을 0.5초 동안 표시합니다.
```

### 알파벳, 숫자 표시
```python
board.display.char(SYMBOL.CHAR_A, '#FF0000')
board.display.num(SYMBOL.NUM_3, '#FF00FF')
```
디스플레이에 설정 색상으로 알파벳과 숫자를 표시합니다. 알파벳은 `SYMBOL.CHAR_A` ~ `SYMBOL.CHAR_Z`, 숫자는 `SYMBOL.NUM_0` ~ `SYMBOL.NUM_9`까지 표시할 수 있다.

- 코드
```python 
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

for i in range(5):
    board.display.char(SYMBOL.CHAR_A, '#FF0000')
    wait(500)
    board.display.num(SYMBOL.NUM_3, '#FF00FF')
    wait(500)
```

### LED 개별 표시
```python
board.display.xy(2, 2, '#ffFF00')
```
디스플레이는 5x5 매트릭스 LED이므로 특정 위치의 LED를 설정 색상으로 표시한다. `X`,`Y 좌표`는 `0 ~ 4` 까지 지정할 수 있다.

- 코드 
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

for i in range(5):
    board.display.xy(2, 2, '#00FF00')
    wait(500)
    board.display.xy(2, 2, '#000000')
    wait(500)
```
(2, 2)위치의 LED를 깜박거리는 코드이다.

### 효과 표시
디스플레이에 설정한 효과를 표시한다. 효과는 `0 ~ 2`까지 설정할 수 있다.
```python
board.display.effect(2)
```
- 코드

```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

for i in range(3):
    board.display.effect(i)
    wait(1000)
```

## 소리 내기 
### 삐 소리 내기
보드의 뒷면에 부착된 부저에서 짧은 `삐`소리를 낸다.
```python
board.beep()
```

- 코드
```python 
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

for i in range(10):
    board.beep()
    wait(200)
```

### 특정 음계
특정 음계를 설정한 시간만큼 소리를 낸다.
```python
board.note(NOTE.C4, 500)
```

- 코드
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

notes = [NOTE.C4, NOTE.D4, NOTE.E4, NOTE.F4, NOTE.G4, NOTE.A4]
for i in range(len(notes)):
    board.note(notes[i], 500)
```

### 멜로디 
비트블록에 포함된 멜로디를 연주한다. `0 ~ 4`까지 설정가능하다.
```python
board.melody(1)
```

- 코드 
비트블록에 포함된 모든 멜로디를 연주한다.
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

for i in range(5):
    board.melody(i)
    wait(200)
```

## 버튼 상태 확인 
```python
state = board.button()
```
비트블록에는 `A`, `B` 2개의 버튼이 있다. state는 버튼의 현재 상태를 튜플(tuple)형태로 반환된다. 

- 코드 
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

state = board.button()
print(state)
```

- 결과
```
(True, False)
``` 
결과는 A버튼이 눌러진 상태를 표시한다.

## 터치버튼 상태 확인 
비트블록에는 터치버튼 `P0`, `P1`, `P2`, 3개가 있다. 터치버튼의 현재 상태가 반환된다.  
  
```python
state = board.touch()
```
state는 현재 3개의 버튼의 상태를 튜플(tuple)형태로 반환된다.

- 코드  
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

state = board.touch()
print(state)
```
- 결과
```
(True, False, False)
```
결과는 P0가 터치된 상태이다. 

## 기울어짐 감지
비트블록은 보드의 왼쪽, 오른쪽, 위, 아래 4방향의 기울짐을 확인할 수 있다.
```python
state = board.tilt()
```
state는 4가지 방향의 기울기의 결과를 튜플(tuple)로 반환한다.

- 코드  
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

state = board.tilt()
print(state)
```
- 결과
```python
(True, False, False, False)
```
결과는 보드가 왼쪽으로 기울어진 상태를 표시한다.

## 밝기 센서 
비트블록에는 `1`,`2` 두개의 밝기 센서가 있다. 
```python
values = board.light()
```
2개의 밝기 센서의 현재 측정값을 튜플(tuple)형태 반환하다. 밝기센서의 측정값은 0 ~ 1023까지이다. 밝을수록 큰값, 작을수록 0에 가까운 값을 반환한다.

- 코드 
```python 
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

values = board.light()
print(values)
```

- 결과
```
(817, 819)
```

## 소리센서
비트블록의 뒷면에 있는 소리센서가 있으며, 주변의 소리의 크기를 반환한다. 크기는 `0 ~ 1023`범위이며, 소리가 클수록 큰값을 가진다.
```python
value = board.mic()
```
- 코드
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

for i in range(100):
    value = board.mic()
    print(value)
```
- 결과

```
38
31
38
31
37
38
41
35
```

## 서보 모터 
비트블록에는 서보모터의 커넥터가 있다. 이 서보모터를 `메인 서보모터`라고 하며, 핀 번호는 `board.pin.SERVO`로 설정한다.  
설정한 핀의 서보모터를 설정한 각도의 위치로 이동시킨다. 

```python
board.servo(board.pin.SERVO, 0)
wait(200)  # 서보모터가 물리적으로 동작하는 시간이 필요하다. 
```

- 코드
0도~ 180도를 10번 반복하는 코드이다.  

```
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

for i in range(10):
    board.servo(board.pin.SERVO, 0)
    wait(500)
    board.servo(board.pin.SERVO, 180)
    wait(500)
```


