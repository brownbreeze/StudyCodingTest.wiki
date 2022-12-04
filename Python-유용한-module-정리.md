## collections
> - 참고 링크
>     - https://docs.python.org/ko/3/library/collections.html
>     - https://wikidocs.net/84392
### Counter
- 해시 가능한 객체를 세는 데 사용하는 딕셔너리 서브 클래스 
```python
portfolio = [
    ('GOOG', 100, 490.1),
    ('IBM', 50, 91.1),
    ('CAT', 150, 83.44),
    ('IBM', 100, 45.23),
    ('GOOG', 75, 572.45),
    ('AA', 50, 23.15)
]
```
```python
from collections import Counter
total_shares = Counter()
for name, shares, price in portfolio:
    total_shares[name] += shares

total_shares['IBM']     # 150
```
### defaultdict
- 누락된 값을 제공하기 위해 팩토리 함수를 호출하는 딕셔너리 서브 클래스 
```python
from collections import defaultdict
holdings = defaultdict(list)
for name, shares, price in portfolio:
    holdings[name].append((shares, price))
holdings['IBM'] # [ (50, 91.1), (100, 45.23) ]
```
### deque
- 양쪽 끝에서 빠르게 추가와 삭제를 할 수 있는 리스트류 컨테이너
- 예시 설명 : 마지막 N개의 이력을 유지하고 싶다.
```python
from collections import deque

history = deque(maxlen=N)
with open(filename) as f:
    for line in f:
        history.append(line)
        ...
```
