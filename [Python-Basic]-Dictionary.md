# Dictionary
* 대응관계를 나타낼 수 있다
* 연관 배열 또는 해시
* Key를 통해 Value를 얻음
## 선언 방식 
> {Key1:Value1, Key2:Value2, ...}
## 추가
a = {1: 'a'}

a[2] = 'b'

a['name'] = 'c'

a[3] = [1, 2, 3]

결과 >>>{1: 'a', 2: 'b', 'name': 'c', 3: [1, 2, 3]}
## 요소 삭제
> del dic[key값]

del a[1]

결과 >>> {2: 'b', 'name': 'c', 3: [1, 2, 3]}
## Key들로 List만들기 
> dic.keys()

a.keys()

for문에 바로 사용 가능 

결과 >>>dic_keys([2, 'name', 3])
> list(dic.keys())

리스트로 만들어줌
## Value  리스트 만들기
>a.values()

## Key, Value 쌍 얻기
> a.items()
[( , ), ( , ),...]

## 삭제 
> a.clear()

## Key로 Value 얻기
> dic.get('key값')

결과 >> value

## dictionary안에 있니? 없니?
> 'key이름' in dic

> 'key이름' not in dic

결과는 True or False

## 정렬하기 
> 다시

# Dictionary 와 내장 함수
## defaultdict 함수
ex)단어 빈도수 새기 

단어 key로 빈도수 value
```
document1=["count"] 
word_counts1 = {} 
for word1 in document1: 
    if word1 in word_counts1: 
        word_counts1[word1] += 1 
    else:
        word_counts1[word1] = 1
word_counts1 
```

 