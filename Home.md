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
