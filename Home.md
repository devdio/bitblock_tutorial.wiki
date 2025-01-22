# 비트블록(Bitblock)용 파이썬 라이브러리 (pyblebb)

1. 비트블록 : 비트블록 보드이 기본 기능에 대한 설명
2. 비비카 : 비트블록용 RC-Car 기능에 대한 설명 
3. 확장보드 : 확장보드의 포트를 사용하는 기능에 대한 설명 

> 오른쪽 사이드바(Pages)에서 페이지를 선택하세요.
  
## VSCode 에서의 실행  
VSCode에서는 모든 기능의 테스트를 완료했다.

1.라이브러리 설치 
```python
pip install pyblebb 
```
2. 코드
```
from bitblock import *

# MAC 주소가 "48:27:E2:38:39:81" 의 경우 
# "39:81"만 입력하거나,  
# "48:27:E2:38:39:81" 전체를 입력 가능) 
# address = '48:27:E2:38:39:81
address = '39:81' 

board = Bitblock(address)
ret = board.connect()

rccar = board.rccar_init()

for i in range(10):
    rccar.move_forward(100)
    wait(1000)
    rccar.stop()
    rccar.move_backward(100)
    wait(1000)
    rccar.stop()
```

## 쥬피터 노트북에서 실행 
코랩이나 클라우드 환경의 쥬피터 노트북에서는 실행할 수 없다. 로컬PC의 쥬피터노트북의 환경에서 실행하는 경우 아래와 같은 방법으로 실행할 수 있지만, 모든 기능이 완벽히 동작하는 것을 보증할 수 없다.

1. 라이브러리 설치 
```python
!pip install pyblebb 
```
2. 쥬피터 노트북에서 다음과 같이 실행한다.
- 라이브러리 임포트  
```python
from bitblock import *
```
- 비트블록 보드와 연결
```python
address = '39:81'
board = Bitblock(address)
ret = board.connect()

- 실행 코드 
```python
rccar = board.rccar_init()

for i in range(10):
    rccar.move_forward(100)
    wait(1000)
    rccar.stop()
    rccar.move_backward(100)
    wait(1000)
    rccar.stop()
```
