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



