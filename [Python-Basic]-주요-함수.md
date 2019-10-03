# 주요 함수 설명
- sorted
– enumerate
– zip and argument unpacking
– lambda Expressions

## sorted vs sort
x = [4, 3, 1, 2]
x.sort() #[1,2,3,4] x 자체를 sorting하는 것
print(x) #[1,2,3,4]
y=x.sort() 
print(y) #None 반환 값이 없다!! 즉, x.sort()는 x자체를 sorting

x = [4, 3, 1, 2]
sorted(x) #[1,2,3,4]
X #[4,3,1,2]
y=sorted(x) #[1,2,3,4] 반환값이 있다!!
print(y) #[1,2,3,4] 즉, sorted(x)는 x는 그대로! sorting된 list를 반환하는 것 뿐!

## 내림차순 sorting
x1=[-4,1,-2,3]
z=sorted(x1, key=abs, reverse=True) # key = abs는 절대값을 기준(key)으로 라는 말!, reverse=True는 내림차순으로!
print(z) # [-4,3,-2,1]

my_lists = [[1,2,3,4], [4,3,2,3], [2,4,1,1], [1,2,4,2]]
sorted(my_lists, key=lambda x:x[3]) # lambda를 기준으로 3번째 원소가 기준
