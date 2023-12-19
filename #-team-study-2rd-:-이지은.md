# team study 2rd : 이지은

🗓️ 스터디 기간 : 12/18~12/24

---
## 자바
### 1) 클래스와 객체
#### 클래스(Class) : 설계도
- 객체를 만들어 내기 위한 설계도
- 연관되어 있는 변수와 메서드의 집합
- 클래스만가지고 객체라고 할수 없다
- 코드 덩어리에 불과 / 설계도

#### 객체(Object) : 설계도를 통해 만들어진 실
- 구현할 대상
- 클래스에 선언된 모양 그대로 생성된 실체
- 클래스의 인스턴스(instance) 라고도 부름
- 객체는 모든 인스턴스를 대표하는 포괄적인 의미
- 객체지향프로그래밍(Object-Oriented Programming, oop)의 관점에서 클래스의 타입으로 선언되었을 때 ‘객체’라고 부름

#### 클래스(Class) VS 객체(Object)
- 클래스 : 설계도, 객체 :‘설계도로 구현한 모든 대상을 의미
<br>

#### 인스턴스(Instance) : 객체가 생성되고 메모리에 할당된 실체
- 설계도를 바탕으로 구현된 구체적인 실체
- 객체를 실체화 =>  ‘인스턴스’라고 부름
- 실체화된 인스턴스는 메모리에 할당됨
- 인스턴스는 객체에 포함된다고 볼 수 있다.
- 객체지향프로그램의 관점에서 객체가 메모리에 할당되어 실제 사용될 때 ‘인스턴스’라고 부른다.
- 실행 프로세스는 프로그램의 인스턴스다.
- 인스턴스라는 용어는 반드시 클래스와 객체 사이의 관계로 한정지어서 사용할 필요는 없다.
- 인스턴스는 어떤 원본(추상적인 개념)으로부터 ‘생성된 복제본’을 의미한다.

#### 객체(Object) VS 인스턴스(Instance)
- 클래스의 타입으로 선언되었을 때 객체, 그 객체가 메모리에 할당되어 실제 사용될 때 인스턴스

---

### 2) 인스턴스 변수와 정적 변수

---

### 3) 메서드

---

### 4) 접근제어자

---

### 5) 상속과 다형성
#### 상속
- **상속(inheritance)** : 부모가 자식에게 물려주는 행위
- 자식은 상속을 통해 부모가 물려준 것을 자연스럽게 이용
- 객체 지향 프로그래밍에서도 상속이 이루어짐
- 부모 클래스 = 상위 클래스 : 일반적인 개념 
- 자식 클래스 = 하위 클래스, 파생 클래스 : 구체적인 개념
- 부모 클래스의 필드와 메소드를 자식 클래스에서 사용 할 수 있도록 한다
- 이미 잘 개발된 클래스를 **재사용**
- 중복되는 코드를 줄여준다
- 부모 클래스의 수정으로 자식 클래스들도 수정 됨
- 유지 보수 시간의 초소화 가능

<img src="https://postfiles.pstatic.net/MjAyMzEyMDZfMjIg/MDAxNzAxODA0MjY0ODY0.8K43xgxMBr-CmXf4eYEL9qEuTm6Dr6GsegSJHqRVcz8g.6YRy8fXE0IOkKIi83_Vx8xnMp4e3JkPgnnEpOetuKz8g.PNG.dkumylove/image.png?type=w773" width="60%"/>

- 클래스 상속 문법
   - 자바 문법으로 상속을 구현할 때는 **extends** 예약어를 사용
   - 이때 사용하는 extends 예약어는 연장, 확장하가의 의미
   - A가 가지고 있는 속성이나 기능을 추가로 확장하여 B클래스를 구현한다는 뜻
   - 일반적인 클래스 A에서 더 구체적인 클래스 B가 구현
   - 아래 코드는 **B클래스가 A 클래스를 상속받는다**라고 말한다.
```java
class B extends A {
}
class 하위클래스 extends 상위클래스 {
}
```

- **super**
   - 부모클래스를 부르는 예약어
   - this와 비슷 : 대상(상위 클래스)
   - 모든 메서드의 지역 변수 
   - super : 현재 생성된 상위 객체의 주소 값이 있는 지역변수 : 상위클래스 객체의 참조변수
   - super() : 상위클래스의 생성자 메서드 

#### **다형성**
- 객체 사용 방법은 동일하지만 실행결과가 다양하게 나오는 성질
- 하나의 코드가 여러 자료형으로 구현되어 실행되는 것
- 다형성을 구현하는 기술
   - 메소드 재정의
      - @Overriding
      - 부모 메소드를 자식 클래스에서 다시 정의 하는 것
   - 타입변환
      - 다운 캐스팅과 instanceof
         - instanceof → 객체의 출처를 체크 
         - 참조 변수 instanceof 클래스 →  클래스로 부터 유래된 객체

---

### 6) 메서드 재정의
#### 메소드 재정의(Overriding)☆☆☆
- 부모 메소드를 자식 클래스에서 다시 정의 하는 것
- 다형성에서 가장 중요하다

#### 메소드 재정의 방법
- 부모의 메소드와 동일한 시그너처(리턴 타입, 메소드 이름, 매개 변수 목록)를 가져야 함
- **접근 제한을 더 강하게 재정의 할 수 없다**
   - 부모 메소드 public 접근제한 => 자식 메소드 defult, private접근제한 수정 x
   - 부모 메소드 defult 접근제한 => 자식 메소드 defult, public접근제한 수정 o
- 새로운 **예외(Exception)를 throws 할 수 없다**
- ​메소드 재정의되면, 부모 객체 메소드는 숨겨짐
   - 자식 객체에서 메소드 호출 → 재정의된 자식 메소드 호출

#### 부모 메소드 호출 
- **super**
   - 부모클래스를 부르는 예약어
   - this와 비슷 : 대상(상위 클래스)
   - 모든 메서드의 지역 변수 
   - super : 현재 생성된 상위 객체의 주소 값이 있는 지역변수 : 상위클래스 객체의 참조변수
   - super() : 상위클래스의 생성자 메서드 
- 다운 캐스팅과 instanceof
   - instanceof → 객체의 출처를 체크 
   - 참조 변수 instanceof 클래스 →  클래스로 부터 유래된 객체

---

### 7) 추상클래스/인터페이스
#### 추상클래스
- 추상적 → 정해지지 않은
   - 메서드의 구현 내용이 정해지지 않은 
   - 공통적인
- 구제적 → 정해진 
- **구체적인 않은 클래스** 라는 뜻 
- 구현체가 없는 메서드가 포함된 클래스 : 추상메서드 
- 설계의 틀 
- 추상 클래스 : **abstract 예약어**가 필요 
- 완전히 구현된 인스턴스 메서드 정의 가능 : 하위 클래스의 공통기능
- 다형성, 오버라이딩해서 사용
- 추상클래스는 다형성에 많이 사용
- 인스턴스로 생성할 수 없다.
- **다중 상속 불가능** → 한번말 상속받을 수 있다.
- **추상클래스의 목적** : 공통적인 기능을 하는 객체들의 추숭화로 객체를 생성하는 것이 아닌 상속을 위한 슈퍼 클래스로 활용
- 추상메서드와 인스턴스메서드(공통기능 : 완전히 구현되어있음) 존재

​<img src="https://postfiles.pstatic.net/MjAyMzA5MjFfNjMg/MDAxNjk1MjkxMjIwMjM2.FT70QQfMnIRLgxVgDgOQAiYXvCjkcc8sXpDgSnREfEkg.klVq1lzOTQe62TxM5TdqsDYESLz52ZsCLCmpQEIfkUMg.PNG.dkumylove/image.png?type=w773" width="60%"/>


#### 인터페이스
- API(Application Programming Interface)
- 클래스 혹은 프로그램이 제공하는 기능을 명시적으로 선언하는 역할
- 설계 목적인 특수한 용도의 클래스
- 추상메서드와 상수로만 이루어져있다.
- 추상 메서드만 정의
- 구현된 코드가 없기 때문에 인스턴스를 생성할 수 없다.
- 객체의 사용방법을 정의한 타입
- 개발 코드와 객체가 서로 통신하는 접점 역할

​<img src="https://blogfiles.pstatic.net/MjAyMzA5MjJfOTcg/MDAxNjk1MzQ1NDAwNDEz.5BtFG9qzJwg4e88waE2YtmKuGT_OOx72XmWHSFlMjeYg.vpprY8uYn0bSAPki3R4sq2MiQRn2ByxzETw-FCnbc74g.PNG.dkumylove/image.png?type=w1" width="80%"/>

​<img src="https://postfiles.pstatic.net/MjAyMzEyMTlfMTk3/MDAxNzAyOTgwMTYyMjMw.dOicnty3B3B0GxqUHDzob8qDPgkbHwLFDTauZuzqz_8g.tH54dR-zp0CuycOX4eO90LuePGnSTvXA_LycKCwRiqwg.PNG.dkumylove/image.png?type=w773" width="110%"/>



---

### 8) 내부 클래스

---

## 스프링 복습
### 1) JdbcTemplate

---

### 2) MyBatis와 스프링 연동

---

### 3) 스프링 웹 MVC - 설정, 프레임워크 동작방식

---

### 4) 타임리프

---

### 5) 스프링 웹MVC - 요청 매핑, 메세지, 커맨드객체 검증
