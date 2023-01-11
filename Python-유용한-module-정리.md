# Datatypes
- 날짜와 시간, 고정형 배열, 힙, 큐, 데크, 열거형과 같은 특수한 데이터형을 제공
## collections
- 컨테이너 데이터형
> - 참고 링크
>     - https://docs.python.org/ko/3/library/collections.html
>     - https://wikidocs.net/84392
>     - https://docs.python.org/ko/3/library/collections.html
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
# Functional
- 함수형 프로그래밍 스타일을 지원하는 함수 및 클래스와 콜러블에 대한 일반 연산 제공
## itertools
> - 참고 링크
>     - https://itholic.github.io/python-combination-permutation/
>     - https://docs.python.org/ko/3/library/itertools.html
- 효율적인 루핑을 위한 이터레이터를 만드는 함수
```
A,B,C 세 개의 문자가 있을 경우, 무작위로 뽑았을 때 순열과 조합은 어떻게 될까?
순열 : AB, AC, BA, BC, CA, CB(순서에 따라 유일성 인정)
조합 : AB, AC, BC 
```
- 위의 사례 코드
```python
import itertools
chars = ['A', 'B', 'C']
p = itertools.permutations(chars, 2)  # 순열
c = itertools.combinations(chars, 2)  # 조합

>>> print(list(p))
[('A', 'B'), ('A', 'C'), ('B', 'A'), ('B', 'C'), ('C', 'A'), ('C', 'B')]
>>> print(list(c))
[('A', 'B'), ('A', 'C'), ('B', 'C')]
```