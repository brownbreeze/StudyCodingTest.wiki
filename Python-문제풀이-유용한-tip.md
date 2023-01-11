## 비트 연산
> - 참고 링크
>    - https://yiyj1030.tistory.com/267
>    - https://stackoverflow.com/questions/699866/python-int-to-binary-string
### 비트 표현 방법
- "{0:b}".format(x) or bin(x)
```python
>>> "{0:b}".format(37)
'100101'
>>> bin(13)
'0b1101'
```
- "{이진수 스트링}" or "0b{이진수 스트링}"
```python
a = "10111001"
print(int(a,2))
b = "0b10111001"
print(int(a,2))
# 결과물은 둘다 
>> 185
>> 185
```
### 비트연산
연산자 | 연산자의 기능
-- | --
& | 비트단위로 AND 연산을 한다.
\| | 비트단위로 OR 연산을 한다.
^ | 비트단위로 XOR 연산을 한다.
~ | 단항 연산자로서 피연자의 모든 비트를 반전시킨다.
"<<" | 피연산자의 비트 열을 왼쪽으로 이동시킨다.
">>" | 피연산자의 비트 열을 오른쪽으로 이동시킨다.


