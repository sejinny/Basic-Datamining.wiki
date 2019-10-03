# Function 함수
종류: 사용자 정의, 내장, 외장 함수
def 함수이름(매개변수):
    <수행문장>
    ...
    return 반환할 값
ex>
def sum(a, b):
    return a+b
>sum(b=1, a=10) #값을 지정하는 경우 위치가 바뀌어도 가능함
def sum(a=1, b=10): 
    return a+b
>sum(a=2) #default가 있는경우 하나만 써도 가능

## 입력값이 여러개인 경우
def magic(*args, **kwargs):
    print "unnamed args", args
    print "keyword args:", kwargs

magic(1,2, key="word", key2="word2")
 # *하나는 tuple/ **두개는 dic형태

## return 값이 여러개인 경우 -> return 값이 tuple형식으로 저장됨 but 각각 저장하고 싶다면 아래와 같이
def sumNmul(a,b):
    return a+b, a*b

- tuple로 반환
result = sumNmul(6,6)
result = (12, 36)

- 각각 저장
re1, re2 = sumNmul(6,6)

### 함수안에 저장되는 변수는 함수를 나가면 사라짐
### 함수안에 변수값을 변경하고 싶으면
1. return에 변수 넣어줌
2. global 사용
a = 1
def fun():
    global a 
    a = a+1
이러면 a를 밖에서 호출해도 1이 아닌 2가 된다.

## return 에 바로 조건문 사용 가능
def ge(listA):
    return sum(listA)/len(listA) if len(listA)>0 \
    else float('nan')

### numpy 모듈 이용해서 가능
import numpy as np
li= [2,3,4,5]
np.mean(li) #numpy모듈이용하면 mean함수로 바로 평균값 출력

## lambda
func(lambda x: x+3) #함수를 따로 선언하지 않고 함수 안에 들어갈 수 식을 lambda로 선언해줌
func(3)을 하면 x대신 3이 들어가고 6을 return함

### 함수 속 함수
def mul2(num):
    return 2*num

def aFun(bFun):
    return bFun(2)

>>> aFun(mul2) #4


### 함수의 파라메타에 default값을 정할 수 있음
def my_func(mes="Hello"):
    return mes 
my_func()하면 default인 Hello를 return함

