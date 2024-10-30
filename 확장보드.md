# 확장보드
비트블록의 포트를 확장하는 확장보드의 기능을 설명한다.

## 핀 설명 
확장보드에서 사용할 수 있는 핀은 PIN 클래스를 사용할 수 있다.

|핀|기능||
|------|---|---|
|PIN.P0|터치핀|아날로그 입력핀으로 사용 가능|
|PIN.P1|터치핀|아날로그 입력핀으로 사용 가능|
|PIN.P2|터치핀|아날로그 입력핀으로 사용 가능|
|~ PIN.P3|아날로그 입출력, 디지털 입출력||
|~ PIN.P4|아날로그 입출력, 디지털 입출력||
|~ PIN.P7|아날로그 입출력, 디지털 입출력||
|PIN.P11|디지털 입출력||
|PIN.P12|디지털 입출력 ||
|PIN.SERVO|메인보드의 서보모터||
|PIN.DCMOTOR|메인보드의 DC모터||

## 아날로그 입력핀 
아날로그 입력 부품(센서류)를 연결해서 값을 측정한다. 측정된 값은 일반적으로 `0 ~ 1023`의 범위를 가진다.

- 코드 
```python 
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

for i in range(50):
    val = board.analog_read(PIN.P3)
    print(val)
```

## 아날로그 출력
LED의 밝기 조절 또는 DC모터의 속도 제어 등을 할 수 있다. 설정 할 수 있는 값은 `0 ~ 255`범위의 값이다. 

- 코드 

```python

from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

for i in range(50):
    board.analog_write(PIN.P3, i*5)
    wait(500)
```

## 디지털 입력
버튼과 같은 2가지 입력만이 있는 부품을 연결해서 사용할 수 있는 핀이다.

- 코드  
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

while True:
    state = board.digital_read(PIN.P3)
    print(state)
```

- 결과
```
0
0
1
1
1
0
0
```

## 디지털 출력 
LED를 끄고 켜는 2가지의 상태를 제어하는 경우에 사용할 수 있는 핀이다.

- 코드 
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

while True:
    board.digital_write(PIN.P3, 1)
    wait(500)
    board.digital_write(PIN.P3, 0)
    wait(500)
```

