# Class
 클래는 같은 기능을 하지만 서로 영향을 주지 않는 모듈을 만들고 싶을때 
함수마다 변수처럼 이용하고 싶을떄 
> 객체 변수로 만들어낸 함수
__init__
class Calculator:
    def __init__(self)
        self.result =0
    def add(self, num):
        self.result +=num
        result self.result

cal1=Calculator()
cal1.add(1) #self는 쓰는 것이 아님 
#init을 해주는 이유 

cal1은 만들어낸 객체

> 인스턴스 : 특정한 클래스를 강조해서 말하고 싶을떄 cal1은 객체이고 Calculator의 인스턴스이다 

변수에 클래스도 담을 수 있다

class는 ()넣고 싶으면 넣을 수 있음 ()안의 것은 오브젝트 위의 클래스 들어가는 (상속클래스명)

## 클래스와 생성자

## 클래스의 상속 
같은 디렉토리 안에서 파일을 주고 받는 

## 메소드 오버라이딩
부모의 함수를 가져와도 자식의 것을 사용 

## 진짜 중요한 인스턴스 변수와 클래스 변수 매우 중요 다시 강의 듣기 

## 클래스의 활용
def print_age(data) #클래스Data의 인스턴스인 data = Data()인 data를 의미




