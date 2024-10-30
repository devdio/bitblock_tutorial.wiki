# 비트블록(Bitblock)용 파이썬 라이브러리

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
코랩이나 클라우드 환경의 쥬피터 노트북에서는 실행할 수 없다. 로컬PC에서 쥬피터노트북의 환경을 만들어서 실행하는 경우 아래와 같은 방법으로 실행할 수 있다. 모든 기능을 사용할 수 있을지에 대해서는 좀 더 테스트가 필요하다. 

1. `nest_asyncio` 라이브러리 설치 
```python
pip install pyblebb 
pip install nest_asyncio
```
2. 쥬피터 노트북에서 다음과 같이 실행한다.
- 라이브러리 임포트  
```python
from bitblock import *

# 쥬피터노트북에서는 아래의 코드가 필요하다.
import nest_asyncio
nest_asyncio.apply()
```
```python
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
