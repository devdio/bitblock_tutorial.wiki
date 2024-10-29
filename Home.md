# Bitblock 파이썬 라이브러리 (pyBitblock)

### 설치
```bash
pip install pyBitblock
```
### BLE 장치 검색
비트블록을 연결하기 위해서는 비트블록의 BLE주소를 알아야 한다. 주변의 BLE 장치를 검색해서 주소를 알 수 있다.
```python
from bitblock import *

ble_list()
```