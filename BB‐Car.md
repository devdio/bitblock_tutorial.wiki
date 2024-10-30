# BB-Car
비트블록과 연결해서 사용하는 RC-Car 모듈인 비비카(BB-Car)의 기능을 설명한다.  
   
## 초기화 
비비카(BB-Car)와 관련된 기능을 사용하기 위해서는 비비카 기능을 초기화해야 한다.  
  
```python
rccar = board.rccar_init()
``` 
반환되는 `rccar`는 BB-Car모듈을 동작시킬 수 있는 기능을 가지고 있다.

## 앞으로  이동
설정된 속도로 RCCar를 앞으로 이동시킨다. 이 함수를 실행하면 자동으로 멈추지는 않는다.  RCCar를 멈추기 위해서는 `stop()`함수를 사용한다.
```python
rccar.move_forward(100)
```

- 코드 
```python 
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

rccar = board.rccar_init()

rccar.move_forward(100)
wait(1000)
rccar.stop()
``` 
앞으로 이동한 1초 후에 멈춘다.

## 뒤로  이동
```python
rccar.move_backward(100)
```

- 코드
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

rccar = board.rccar_init()

rccar.move_backward(100)
wait(1000)
rccar.stop()
```

## 왼쪽 돌기
RC-Car를 왼쪽으로 돌게하기 위해서는 왼쪽 바퀴의 속도가 오른쪽 바퀴의 속도보다 느려야 한다. 
```python
rccar.turn_left(100)
```
왼쪽돌기에서 설정된 속도는 오른쪽 바퀴의 속도이며, 왼쪽 바퀴의 속도는 오른쪽 바퀴의 50%로 자동 설정된다.

- 코드
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

rccar = board.rccar_init()

rccar.turn_left(100)
wait(3000)
rccar.stop()
```

## 오른쪽 돌기
RC-Car를 오른쪽으로 돌게하기 위해서는 오른쪽 바퀴의 속도가 왼쪽 바퀴의 속도보다 느려야 한다. 
```python
rccar.turn_right(100)
```
- 코드

```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

rccar = board.rccar_init()

rccar.turn_right(100)
wait(3000)
rccar.stop()
```

## 왼쪽으로 제자리 돌기 
왼쪽으로 제자리 돌기 위해서는 같은 속도로 왼쪽과 오른쪽 바퀴의 회전을 반대로 해야한다.  
  
```python 
rccar.pivot_left(100)
```
설정된 속도로 왼쪽 바퀴는 역회전, 오른쪽 바퀴는 정회전으로 제자리 돌기를 한다.

- 코드 

```python 
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

rccar = board.rccar_init()

rccar.pivot_left(100)
wait(3000)
rccar.stop()
```
## 오른쪽으로 제자리 돌기 
오른쪽으로 제자리 돌기 위해서는 같은 속도로 왼쪽과 오른쪽 바퀴의 회전을 반대로 해야한다.
```python
rccar.pivot_right(100)
```  
설정된 속도로 오른쪽 바퀴는 역회전, 왼쪽 바퀴는 정회전으로 제자리 돌기를 한다.

- 코드  

```python 
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()
rccar = board.rccar_init()

rccar.pivot_right(100)
wait(3000)
rccar.stop()
```

## 좌우 바퀴의 속도와 방향을 설정해서 동작
```python
rccar.wheels(-100, 100)
```
wheels(left, right) 함수는 좌우 바퀴의 속도와 방향을 설정해서 RCCar를 디테일하게 조정할 수 있다.  속도값이 `음수`이면 역회전을 의미한다. 

- 코드  
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

rccar = board.rccar_init()

rccar.wheels(-100, 100)
wait(1000)
rccar.stop()
```

## 라인 센서
RC-Car에는 3개의 라인센서가 있다. 라인센서의 값을 튜플(tuple)로 반환한다.  

```python
state = rccar.line() 
```

- 코드 
```python 
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

rccar = board.rccar_init()

state = rccar.line() 
print(state)
```
- 결과

```
(61, 584, 59)
```
튜플의 반환값은 (left, center, right) 의 형태이다. 값은 현재 라인센서에서 측정한 값이다. 검은색 라인에 있을때 큰값, 흰색에 있을때는 작은 값을 가진다.

## 거리센서
RC-Car는 거리센서로 초음파 센서를 사용해서 거리를 측정한다. 반환값은 cm 단위이다. 
```
value = rccar.distance()
```
- 코드
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

rccar = board.rccar_init()

value = rccar.distance()
print(value)
```
- 결과
```
89
```

## RC-Car의 포트 
RC-Car의 버전에 따라서 RC-Car 뒷쪽의 포트 번호가 다르다. 이 점에 주의하자!  
>
> RC-Car 1.x 버전  
> P0, P3 포트 (P0:입력만 가능, P3:입출력 가능)   
>  
> RC-Car 2.x 버전  
> P3, P4 포트 (P3:입출력 가능, P3:입출력 가능)   
>  

### 서보 모터 
RC-Car의 포트이지만, 비트블록 메인보드의 P3에 연결되어 있어, board.servo()로 서보모터를 동작시킬수 있다.
```
board.servo(PIN.P3, 0)
```
- 코드
```python 
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

rccar = board.rccar_init()

for i in range(10):
    board.servo(PIN.P3, 0)
    wait(500)
    board.servo(PIN.P3, 180)
    wait(500)
```

### 입력 포트 
P3포트에 입력 센서를 연결해서 사용할 수 있다.

- 코드 
```python
from bitblock import *

board = Bitblock('48:27:E2:38:39:81')
board.connect()

rccar = board.rccar_init()

for i in range(10):
    print(board.analog_read(PIN.P3))
    wait(500)
```

