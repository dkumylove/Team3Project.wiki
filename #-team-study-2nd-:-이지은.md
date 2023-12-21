# team study 2nd : 이지은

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
#### 인스턴스 변수(instance variable) = 객체 변수
- 선언위치 : 클래스 영역
- 생성 시기 : 인스턴스가 생성 되었을때
- 클래스 내에 선언된 변수
- 객체 생성 시마다 매번 새로운 변수가 생성됨
- 클래스 변수와 달리 공유되지 않음
- 같은 클래스내에서 호출 가능하다.
- 인스턴스 변수는 클래스영역 내에 선언되며 클래스의 인스턴스(객체)를 생성할 때 만들어진다.
- 인스턴스 변수의 값을 읽어오거나 저장하기 위해서는 먼저 인스턴스(객체)를 생성해야한다. 즉, **객체화를 시켜서 호출해야지만 사용이 가능**하다
- 각 인스턴스(객체)마다 독립적인 저장공간을 가지므로 서로 다른 값을 가질 수 있다. (힙영역)
- 고유한 상태를 유지해야하는 경우, 인스턴스 변수로 선언한다.

#### 클래스 변수(정적 변수) = static변수
- 선언 위치 : 클래스 영역
- 선언 방법 : 인스턴스 변수 앞에 static
- 생성 시기 : 클래스가 메모리에 올라갈 때
- 다른 클래스에서도 호출이 가능하다.
- 클래스 변수는 모든 인스턴스(객체)가 공통된 저장공간(변수)을 공유하게 된다. 그래서 클래스 변수를 공유 변수(shared variable)라고도 부르기도 한다. (데이터영역)
- 변수 앞에 **static 키워드를 붙여 선언**하고, 객체화를 시키지 않고도 사용이 가능하다.
- 클래스가 여러 번 생성되어도 Static 변수는 처음 딱 한 번만 생성됨
- 동일한 클래스의 모든 객체들에 의해서 공유됨
- 인스턴스(객체)를 생성하지 않고 언제라도 바로 사용할 수 있다는 특징이 있으며 '클래스이름.클래스변수' 와 같은 형식으로 사용할 수 있다.
- 한 클래스의 모든 인스턴스들이 공통적인 값을 유지해야하는 속성의 경우, 클래스 변수로 선언해야 한다.
- 클래스가 메모리에 로딩(Loading) 될때, 생성되어 프로그램이 종료때 까지 유지되며 public을 앞에 붙이면 같은 프로그램내에서 어디서나 접근할수 잇는 전역변수(global variable)의 성격을 갖는다.

<img src="https://postfiles.pstatic.net/MjAyMzEyMTlfNTcg/MDAxNzAyOTc1NjMzNTMz.z5GK0m7bYxyr_K1g4O6w-IrOP05oYUzVGYl1qwtSzwAg.eXugSvXPbibvt3zUA5lFD36wRc7C_KLvJsJh_n4UbSIg.PNG.dkumylove/image.png?type=w773" />

---

### 3) 메서드
- 필드를 읽고 수정하는 역할
- 다른 객체를 생성해서 다양한 기능을 수행
- 객체간의 데이터를 전달하는 수단
- 외부(호출한곳)로부터 매개값을 받아 실행에 이용
- 실행 후 결과 값을 외부(호출한 곳)로 리턴할 (돌려줄) 수 도 있다
- 객체의 동작에 해당하는 중괄호{ } 블록
- 메소드 호출시 중괄호 블록에 있는 모든 코드들이 일괄적으로 실행
<br>

- 구성요소
   - 리턴타입 : 메소드가 리턴하는 결과의 타입을 표시
   - 메소드이름 : 메소드의 기능이 드러나도록 식별자 규칙에 맞게 이름을 지어줌(동사형이름)
   - 매개변수선언 : 메소드를 실행할 떄 필요한 데이터를 받기 위한 변수 선언
   - 메소드실행블록 : 실행할 코드를 작성

<img src="https://postfiles.pstatic.net/MjAyMzA5MTdfMjc2/MDAxNjk0ODg5NTA0NjM3.YYgzj7YN-LY5QDKSRA0WmhExf3AxTuDdnQDVTHSjrVog.9cYb-RBi3RX3uGmv5wfMgM9jqHOf_6BtsTVrUrUlSgcg.PNG.dkumylove/image.png?type=w773" />

[클래스) 메소드(Method)](https://blog.naver.com/dkumylove/223213561198)

---

### 4) 접근제어자
- 접근을 제한 하기 위해 사용
   - 클래스와 인터페이스를 다른 패키지에서 사용하지 못하도록 막을 필요한 경우
   - 객체 생성을 막기 위해 생성자를 호출하지 못하게 하거나 필드나 메소드를 사용하지 못하도록 막아야 되는 경우
- 접근 제한자의 종류
   - public 접근 제한자 : 외부 클래스가 자유롭게 사용할 수 있도록 함
   - protected 접근 제한자 : 같은 패키지 또는 자식 클레스 에서 사용 할 수 있도록 함
   - degault 접근 제한자 : 같은 패키지에 소속된 클래스에서만 사용 할 수 있도록 함
   - private 접근 제한자 : 개인적인 것이라 외부에서 사용 될 수 없도록 함

<img src="https://postfiles.pstatic.net/MjAyMzEyMjBfMjkg/MDAxNzAzMDAxMDE0NTcy.s9dXGJIVSk-wG397nKYfelQy-tJQvT8zZa5HSf3SHFYg.UTpmtTUcxNqUWKwnvXK86EFEcEh-wQCjJ2XSiUyOqXMg.PNG.dkumylove/image.png?type=w773" />
<img src="https://postfiles.pstatic.net/MjAyMzA5MThfNDMg/MDAxNjk1MDMyMTI1ODYz.CQtdoYn7qczhw-wJukPsRBZeHsQvyIt0oG85Iqr3Hz4g.473OtrtVWRiNKdkoxByW-VXMAPd6p86e5NFC9KXvkHQg.PNG.dkumylove/image.png?type=w773" />

[클래스) 패키지와 접근 제한자](https://blog.naver.com/dkumylove/223214667151)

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
- 클래스 안에 정의된 클래스

#### 인스턴스 내부 클래스
- 인스턴스 자원 비슷한 성격 
- (멤버 변수, 인스턴스 메서드)
- 외부 클래스가 객체가 되어야만 객체를 생성할 수 있는 클래스  
   - 객체 생성과 상관 없는 자원(정적 변수, 정적 메서드는 정의 X - JDK15)
   - JDK16+, 정적 자원 정의 가능

#### 정적 내부 클래스 (static) 
- 내부 클래스에 static이 추가 된 형태 
- 정적 자원과 비슷한 성격 (정적 변수, 정적 메서드)
- 외부 클래스가 객체가 되는 조건과 상관 X
- 일반 클래스와 차이가 많이 없다.
- 외부 클래스의 인스턴스 자원 접근 X 

#### 지역 내부 클래스
- 메서드 내부에 정의된 클래스 
- 인터페이스, 추상 클래스 -> 객체가 될 수 있다!
- 객체가 되는 조건
   - 1) 메서드 내부(지역) : 실행 중에는 객체 생성 될 수 있다.
   - 2) 멤버 변수 
   - 3) 미 구현된 메서드의 구현체를 정의 함으로써
<br>

- 지역 내부에 정의된 클래스의 메서드에서 지역 변수를 사용 → 스택에서 제거 X → 지역변수를 상수화!(final) - 데이터 영역 

​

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
#### 요청 매핑
- 사용자의 HTTP 요청이 어떤 컨트롤러 메서드와 연결되는지 결정하는 과정
- 각각의 URL이나 URL 패턴이 특정 컨트롤러 메서드와 매핑되어 어떤 로직을 수행할지를 정의
​
- @Controller 애노테이션을 사용한 컨트롤러 클래스를 이용해서 구현
- 요청 매핑 애노테이션을 사용해서 메서드가 처리할 요청 경로를 지정
- @GetMapping 
   - HTTP GET 메서드에 대한 요청을 처리하는 메서드를 지정
   - 데이터 조회와 관련된 작업에 사용
   - 특정 리소스의 상세 정보를 보여주는 페이지에 대한 요청을 처리할 때 활용
- @DeleteMapping
   - HTTP DELETE 메서드에 대한 요청을 처리하는 메서드를 지정
   - 데이터 삭제와 관련된 작업에 사용
   - 특정 리소스를 삭제하는 요청을 처리할 때 활용
- @PostMapping
   - HTTP POST 메서드에 대한 요청을 처리하는 메서드를 지정
   - 데이터 생성과 관련된 작업에 사용
   - 새로운 데이터를 추가하는 요청을 처리할 때 활용
- @PutMapping
   - HTTP PUT 메서드에 대한 요청을 처리하는 메서드를 지정
   - 데이터 갱신(전체 업데이트)과 관련된 작업에 사용
   - 특정 리소스의 전체 정보를 갱신하는 요청을 처리할 때 활용
- @PatchMapping
   - HTTP PATCH 메서드에 대한 요청을 처리하는 메서드를 지정
   - 부분적인 데이터 업데이트와 관련된 작업에 사용
   - 특정 리소스의 일부 정보만을 업데이트하는 요청을 처리할 때 활용
- 활용이유
   - 각 메서드가 어떤 종류의 HTTP 요청을 처리하는지 명시적으로 표현
   - 코드 가독성을 높아 유지보수에 용이
   - 개발할 시 클라이언트와의 명확한 커뮤니케이션을 도움
- 한가지 요청만가능
- spring 4.3
​
- 기존방식
- 세부적으로 사용할때 사용가능
- @RequestMapping : 모든 요청에 대한 매핑 (GET, POST ....)
  : 공통 URL 패턴 주로 정의 

```java
@Controller("adminMemberController") // 스프링은 빈의 이름을 클래스 명으로 사용하기 때문에 같은이름은 충동발생
@RequestMapping("/admin/member")
@RequiredArgsConstructor
public class MemberController {

    private final MemberDao memberDao;

    @GetMapping   // /admin/member 호출됨
    public  String index(@ModelAttribute MemberSearch search, Errors errors, Model model) {

        List<Member> members = memberDao.getList(search);
        model.addAttribute("members", members);

        members.forEach(System.out::println);

        return "admin/member/list";
    }
}
```
```java
 @PostMapping("/upload")
    public String uploadPs(@RequestParam("file") MultipartFile[] files) {

        for(MultipartFile file : files) {
            File uploadPath = new File("C:/app/spring/uploads/" + file.getOriginalFilename());

            try {
                file.transferTo(uploadPath);
            } catch (IOException e) {
                e.printStackTrace();
            }
        }
            return "file/upload";
    }
```
<br>

#### 메세지
- 텍스트 출력, 에러 메세지 처리 등과 관련된 텍스트 정보를 관리하는 데 사용
- Spring은 메세지를 관리하고 반환하기 위해 MessageSource 인터페이스를 제공
```properties
Required=필수입력항목

Required.userId=아이디를 입력하세요.
Required.userPw=비밀번호를 입력하세요.
Required.confirmPw=비밀번호를 확인하세요.
Required.userNm=회원명을 입력하세요.
Required.email=이메일을 입력하세요.
```
```java
@Bean
public MessageSource messageSource() {
     ResourceBundleMessageSource ms = new ResourceBundleMessageSource();
     ms.setDefaultEncoding("UTF-8");
     ms.setBasenames("messages.commons", "messages.validations");

     return ms;
}
```
- 다국어지원
   - 각 언어별로 다른 properties 파일을 생성하고 해당 파일에 메세지를 정의
      - messages_en.properties (영어)
      - messages_ko.properties (한국어)
<br>

#### 커맨드객체 검증
- **커맨드 객체**
   - 데이터를 담는 객체
   - 요청 데이터의 이름과 동일한 getter, setter가 정의된 객체
   - 요청 메서드의 매개변수로 정의만하면 알아서 주입(HandlerAdapater 에서 컨트롤러빈을 실행할때 주입)


   - 요청 데이터의 이름에 해당하는 값이 여러개 인 경우  
   - 자료형 배열 또는 컬렉션(List, Set ...)

> 참고) HttpServletRequest <br>
> String[] getParameterValues()

- 중첩된 커맨드 객체 : 커맨드 객체안에 커맨드 객체
   - th:field - 입력 형태에 따라 value, cheoked, selelcted를 알아서 선택하거나 값을 입력
- @ModelAttribute : 현재 컨트롤러 모든 URL에 공유할 데이터 설정시 사용
<br>

- **커맨드 객체 검증**
   - 폼에 입력한 값을 검증하지 않으면 잘못된 값이 시스템에 입력되어 어플리케이션이 비정상 동작할 수 있다. 
   - 에러 메시지를 제대로 보여주지 않으면 사용자는 서비스를 제대로 이용할 수 없게 된다.
​
1) Validator 인터페이스
   - 보통은 통일성을 위해 틀(인터페이스를 만듬)
   - 스프링이 기본적으로 가지고 있음

2) Errors
   - reject ("에러코드") - 메시지 코드로 에러코드가 등록됨 경우 -> 출력
   - reject ("에러코드", "기본메시지") - 에러코드가 메세지로 등록되지 않은 경우 기본메시지
   - ---- 특정 필드에 해당하는 에러메세지 처리---
   - rejectValue("필드명", "에러코드");
   - rejectValue("필드명", "에러코드", "기본메세지");
   - boolean hasErrors() : reject 또는 rejectValue가 한개라도 호출 되면 -> true
   - 에러출력 - > #fieldsd .errors("필드명")

```java
 if(!StringUtils.hasText(userId)){
            errors.rejectValue("userId", "Required", "아이디를 입력하세요");
 }
```

3) ValidationUtils
   - .rejectIfEmpty
   - .rejectIfEmptyOrWhtespace(...)

​<br>

- **글로벌 범위 Validator와 컨트롤러 범위 Validator**

1) 글로벌 범위 Validator 설정과 @Valid 애노테이션
   - WebMvcConfigurer의 getValidalor() 

2) @InitBinder 애노테이션을 이용한 컨트롤러 범위 Validator
   - @InitBinder
      - @Controller나 @ControllerAdvice가 붙은 클래스는 @InitBinder가 붙은 메소드를 가질 수 있다. 이는 WebDataBinder라는 인스턴스를 초기화하는 메소드

```java
protected void InitBinder(WebDataBinder binder) {
   binder.setValidator(new RegisterRequestValidator());
}
```

3) 컨트롤러 범위 Validator > 글로벌 범위 Validator
   - ​Bean Validation의 주요 애노테이션
<img src="https://postfiles.pstatic.net/MjAyMzEyMjJfMyAg/MDAxNzAzMTg5NTM1Mzgx.Ll9rIHEZ0cSWUX17vUyBwLyCk0LMpe5KP-vlVS4nClQg.ShhTFl3I5UdeupWrJhm66TAdMiB-B9OsaUcUYA1u-3Ug.PNG.dkumylove/image.png?type=w773" />

<img src="https://postfiles.pstatic.net/MjAyMzEyMjJfMjA2/MDAxNzAzMTg5NTQ3NDU3.5eDxPXAiGRH2ZtnqryqRd1BHhTIdwsS3bw6CFIhURXsg.QBgcwehDlKvgGvtF79W3E3jwlJEQgzT17mLtPFNtt_cg.PNG.dkumylove/image.png?type=w773" />