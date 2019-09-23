# 집합 자료형
1. 순서가 없고 
2. 중복을 허용하지않는다 -> index가 없다  
```s1=set("Hello")```
s1의 결과 {'e', 'l', 'o', 'h'}

>교집합: s1&s2 //s1.intersection(s2)

>합집합: s1|s2 //s1.union(s2)

>차집합: s1-s2 //s1.difference(s2)

>원소 1개 추가 하기
s1.add(3) //원소 3 추가

>원소 여러개 추가
s1.update([4,5,6]) //4, 5, 6 추가

# Bool 자료형
True or False 가 변수가 됨
빈 값은 False
Bool의 사용은?
```a=[1, 2, 3, 4]
while a:
... a.pop()
...
```
하나씩 꺼내고 나면 a는 비어있게 된다 --> False가 된다 

```
if[1, 2, 3]:
    print("참")
else:
    print("거짓")
```
bool('python') //빈값이 아니므로 결과는 True

# 변수란?
자료형의 값을 저장하는 공간
객체들을 저장하고 가리키는 것
'=' 기호 사용

> a=3

* 3이라는 값을 가지는 정수 자료형(객체)이 자동으로 메모리에 생성

* 변수 a는 객체가 저장된 메모리의 위치를 가리키는 레퍼런스

* a라는 변수는 3이라는 정수형 객체를 가리키고 있다

* a의 위치가 궁금 하다면 // id(a)

> b = a[:] 

a 리스트값 전체를 b에 복사 
> from copy import copy

> b = copy(a) // b = a[:] 와 동일

 a is b 는 False가 나옴 

> 여러 변수

a = b = 3



