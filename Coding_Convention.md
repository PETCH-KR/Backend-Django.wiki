
`black` formatter 사용

```
black main.py
```

## 코딩 스타일

https://python-guide-kr.readthedocs.io/ko/latest/writing/style.html 참고

### 한 줄에 한 구문

```
if x == 1:
    print('one')

cond1 = <complex comparison>
cond2 = <other complex comparison>
if cond1 and cond2:
    # do something
```

### 언패킹

리스트나 튜플의 길이를 알고 있다면, 언패킹을 하면서 각 엘리먼트마다 이름을 붙여준다.

```
a,b = [1,2]
```

### 사용하지 않는 변수

__를 사용한다.

```
filename = 'foobar.txt'
basename, __, ext = filename.rpartition('.')
```

