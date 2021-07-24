
`black` formatter 사용

```
black main.py
```

Editor에서 자동으로 black 포맷팅 해줄 수 있음.

[공식문서 참고](https://black.readthedocs.io/en/stable/integrations/editors.html?highlight=Editor#editor-integration)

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

### 동일한 내용물을 가진 길이 N의 리스트 만들기

```
four_nones = [None] * 4
```

### 길이가 N인 리스트가 들어있는 리스트 만들기

```
four_lists = [[] for __ in range(4)]
```

### 리스트로 문자열 만들기

```
letters = ['s', 'p', 'a', 'm']
word = ''.join(letters)
```

### 조건문 

*Bad*

```
if attr == True:
    print('True!')

if attr == None:
    print('attr is None!')
```

*Good*
```
# Just check the value
if attr:
    print('attr is truthy!')

# or check for the opposite
if not attr:
    print('attr is falsey!')

# or, since None is considered false, explicitly check for it
if attr is None:
    print('attr is None!')
```

### 딕셔너리 value 접근
x in d 문법을 쓰거나, dict.get() 사용

```
d = {'hello': 'world'}

print(d.get('hello', 'default_value')) # prints 'world'
print(d.get('thingy', 'default_value')) # prints 'default_value'

# Or:
if 'hello' in d:
    print(d['hello'])
```

