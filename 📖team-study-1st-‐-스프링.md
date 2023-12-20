# team study 1st - 스프링
🗓️ 스터디 기간 : 12/10 ~ 12/15

---
## 스프링

### 1) DI란?
- Dependency Injection : 의존주입
- **의존(Dependency)**
   - 협동, 상호작용 
   - 객체 간의 의존을 의미
   - 변경에 의해 영향을 받는 관계를 의미
- 객체 간의 결합을 느슨하게 만들고 코드의 **유연성**과 **재사용성**을 높이는 핵심 개념<br>
- 의존하는 객체를 직접 생성하는 대신 의존 객체를 전달 받는 방식
- DI를 통해 객체 간의 관계를 동적으로 주입하여 유연성을 확보
- 객체 조립기 = 컨테이너
   - 객체를 생성하고 의존 객체를 주입하는 기능을 제공
   - 특정 객체가 필요한 곳에 객체를 제공


---


### 2) 스프링 DI(Dependency Injection - 의존주입)
소프트웨어 공학에서 사용되는 디자인패턴중 하나이고, 의존성 주입을 자동으로 처리하는 방식
> - 캡슐화 전략패턴 : 변화에 닫혀있고, 확장에는 열린 구조
> - 개방-폐쇄 원칙(OCP, Open-Closed Principle) 확장에는 열려있고, 수정, 변경에는 닫혀있다.
> - 구성품으로 추가되는 것이 가장좋음 → 이로서 서로의 관계성을 높이며 서로 의존하게 됨 → 통제가능하게 됨

<BR>

**DI(의존주입)3가지 방식 : 필드, SETTER, 생성자**<BR>

<img src="https://blogfiles.pstatic.net/MjAyMzEyMTNfMjg3/MDAxNzAyNDA1MTcwMzM3.MbIPEb7YUawbwVLumN_bUK7Vi3srUZqAzscyi6pEmkog.qpywnAEIMB9xaj6gtHwyVhObYoy3uvifrnxlleA29pIg.PNG.dkumylove/image.png" width="70%" >

**1. 필드 방식**
```java
@Autowired
private MemberDao memberDao;
```
   - 필드에 직접 의존성을 주입하는 방식
   - 스프링에서 권장하지 않는 방식
   - 테스트와 유지보수의 어려줌
   - 가끔 특별한 상황에서 사용한다.

**2. SETTER 주입**
```java
public class ListService {
    private MemberDao memberDao;

    @Autowired
    public void setMemberDao(MemberDao memberDao){
        this.memberDao = memberDao;
    }
```
   - 세터 메서드를 통해 의존성을 주입하는 방식
   - 세터 메소드가 호출된 후에 의존성이 주입된다.
   - 선택, 변경 가능성이 있는 의존관계에 사용되며 스프링빈을 선택적으로 등록이 가능

**3. 생성자 주입**
```java
@Bean
public MemberDao memberDao() {
	return new MemberDao();
}
```
```java
public class JoinService {
    private MemberDao memberDao;

    // 생성자를 통한 의존객체 주입 받음
    public JoinService(MemberDao memberDao){
        // 주입받은 객체를 필드에 할당
        this.memberDao = memberDao;
    }
}
```
   - 객체의 생성자를 통해 의존성을 주입하는 방식
   - 생성자를 통해 의존 객체를 주입받아 필드에 할당
   - 클래스가 인스턴스화될 때 필요한 의존성이 주입되므로 객체가 항상 유효한 상태로 생성됨
   - 객체가 생성될 때 의존성이 주입된다.
   - 객체 간의 의존성을 외부에서 주입하여 객체 간의 결합도를 낮추는 것을 목표로 하며, 이는 코드의 재사용성을 높이고 유지보수를 용이하게 만드는 데 도움이 됨
   - 생성자 호출시점에 딱 1번만 호출되는 것을 보장하며 불변, 필수 의존관계에 사용


---


### 3) 의존성 자동 주입
- 의존 대상을 설정 코드에서 직접 주입하기 않고 스프링이 자동으로 의존하는 빈 객체를 주입해주는 기능
- 스프링에서 의존 자동 주입을 설정하려면 **@Autowired 애노테이션 방식**을 사용
- **@Autowired**
   - 스프링이 알아서 의존 객체를 찾아서 주입
   - 의존을 주입할 대상에 @Autowired 애노테이션을 붙이기만 하면 된다.
   - 필드에 @Autowired 애노테이션이 붙어 있으면 스프링이 해당 타입의 빈 객체를 찾아서 필드에 할당한다.
   - 설정 클래스에서 의존을 주입하지 않아도 된다.
   - @Autowired 애노테이션은 메서드에도 붙일 수 있다.
   - @Autowired 애노테이션을 필드나 세터 메서드에 붙이면 스프링은 타입이 일치하는 빈 객체를 찾아서 주입한다.


---


### 4) 컴포넌트 스캔
- 자동 주입과 함께 사용되는 추가 기능
- 스프링이 직접 클래스를 검색해서 빈으로 등록해주는 기능
- 설정 클래스에 빈으로 등록하지 않아도 원하는 클래스를 빈으로 등록할 수 있으므로 컴포넌트 스캔 기능을 사용하면 설정 코드가 크게 줄어든다
- **@Component**
   - 스프링으로 검색해서 빈으로 등록할 수 있으려면 클래스에 @Component 애노테이션을 붙여야 한다.
   - @Component 애노테이션은 해당 클래스를 스캔 대상으로 표시
```java
@Component
public class MemberDao {
	...
}
```
   - @Component 애노테이션 값을 주면 그 값을 빈 이름으로 사용
```java
@Component("infoPrinter")
public class MemberInfoPrinter {
	...
}
```
- **@ComponentScan**
   - @Component 애노테이션을 붙인 클래스를 스캔해서 스프링 빈으로 등록하려면 설정 클래스에 @ComponentScan 애노테이션을 적용해야 한다. 
```java
@Configuration
@ComponentScan(basePackages= {"spring"})
public class AppCtx {
	@Bean
	public MemberPrinter memberPrinter() {
		return new MemberPrinter();
	}
}
```
- 기본 스캔 대상
   - @Component 
   - @Service 
   - 특정 기능, 역활과 연관된 애노테이션
      - @Configuration : 설정 클래스임을 알려주는 애노테이션 
      - @Repository : 저장소
      - @Controller : WebMVC 프레임워크
      - @RestController WebMVC 프레임워크
      - @ControllerAdvice WebMVC 프레임워크
      - @RestControllerAdvice WebMVC 프레임워크
      - @Aspect : AOP 관련 

>- @Component : 개발자가 작성한 class를 기반으로 실행시점에 인스턴스 객체를 1회(싱글톤) 생성
>- @Controller, @Service, @Repository 는 모두 @Component 이며 실행시점에 자동으로 의존성을 주입
>- @Bean : 개발자가 작성한 method를 기반으로 메서드에서 반환하는 객체를 인스턴스 객체로 1회(싱글톤) 생성

---


### 5) 빈라이프사이클 
- 객체 또는 컴포넌트의 생명주기를 나타내는 용어
- 객체지향 프로그래밍과 프레임워크 기반 개발에서 주로 사용 됨
- 스프링 컨테이너는 빈 객체의 라이프사이클을 관리함

> **객체 생성 -> 의존 설정 -> 초기화 -> 소멸**

  1. 스프링 컨테이너를 초기화할 때 스프링 컨테이너는 가장 먼저 빈 객체를 생성하고 의존을 설정한다.
  2. 의존 자동 주입을 통한 의존 설정이 이 시점에 수행된다.
  3. 모든 의존 설정이 완료되면 빈 객체의 초기화를 수행한다.
      - 빈 객체를 초기화하기 위해 스프링은 빈 객체의 지정된 메서드를 호출한다.
  4. 스프링 컨테이너를 종료하면 스프링 컨테이너는 빈 객체의 소멸을 처리한다.
      - 이때에도 지정된 메서드를 호출한다.
- 스프링이 빈의 라이프사이클을 관리함으로써, 개발자는 객체 생성, 초기화, 소멸과 같은 일반적인 작업을 처리하지 않아도 된다
- 스프링이 이러한 작업을 대신 처리한다.
- 이는 코드의 모듈성과 재사용성을 높이는 데 도움이 된다.


---


### 6) AOP 
> ## AOP란

* Aspect Oriented Programming의 약자
* 관점 지향 프로그래밍
* 흩어진 Aspect를 모듈화하기 위한 기술
* 핵심 기능과 횡단 관심사 사이의 결합을 줄이는 데 초점을 맞춤

> ## 관점 지향 프로그래밍

* 어떤 로직을 기준으로 핵심적인 관점, 부가적인 관점으로 나누어서 보고 그 관점을 기준으로 
각각 모듈화하겠다는 것
* 모듈화 : 어떤 공통된 로직이나 기능을 하나의 단위로 묶는 것
* 핵심적인 관점은 결국 우리가 적용하고자 하는 핵심 비즈니스 로직
* 부가적인 관점은 핵심 로직을 실행하기 위해서 행해지는 데이터베이스 연결, 로깅, 파일 입출력 등

> ## AOP의 목적

* OOP와 상반된 개념 같지만, 관점지향 프로그래밍은 객체지향 프로그래밍을 보완하기 위해 쓰임
* Aspect로 모듈화하고 핵심적인 비즈니스 로직에서 분리하여 재사용하겠다는 것

> ## AOP 주요 개념

* Aspect : 위의 사진에서 처럼 Aspect 안에 모듈화 시킨 것을 의미
* Advice : 실질적으로 어떤 일을 해야하는지를 담고 있음
* Pointcut : 어디에 적용해야 하는지에 대한 정보를 담음
* Target : Aspect를 적용하는 곳
* Join point : Advice가 적용될 위치, 끼어들 수 있는 지점. 메소드 진입 지점, 
생성자 호출 시점, 필드에서 값을 꺼내올 때 등 다양한 시점에 적용 가능 (여러가지 합류 지점임)

> ## AOP 적용 방식

### 컴파일 시점 적용

* 자바 파일을 클래스 파일로 만들 때 바이트코드를 조작하여 적용된 바이트코드를 생성
* 이 동작을 Aspect와 실제 코드를 연결하는 위빙이라고 함

### 클래스 로딩 시점 적용

* 컴파일은 원래 클래스 그대로 하고, 클래스를 로딩하는 시점에 끼워서 넣음

### 런타임 시점 적용

* 컴파일, 클래스 로딩, main() 메소드의 실행 이후에 자바가 제공하는 범위 내에 
부가 기능을 적용하는 방식
* 이미 런타임 중이라 코드를 조작하기 어려워 스프링, 컨테이너, DI, 빈 등 여러 개념과 기능을 총동원하여 프록시를 통해 부가 기능을 적용하는 방식
* 프록시는 메소드 실행 시점에서만 다음 타겟을 호출할 수 있기 때문에, 런타임 시점에 부가기능을 적용하는 방식은 메소드의 실행 지점으로 제한됨

> ## Spring AOP

* Spring AOP는 런타임 시점에 적용하는 방식을 사용
* 컴파일 시점과 클래스 로딩 시점에 적용하려면 별도의 컴파일러와 클래스로더 조작기를 써야하는데 이것을 정하고 사용 및 유지하는 과정이 매우 어렵고 복잡하기 때문
* 스프링 AOP는 프록시 객체를 자동으로 만들어줌
* 스프링 AOP는 프록시 기반의 AOP 구현체로 스프링 Bean에만 AOP적용이 가능

### 프록시 패턴

* 프록시 객체는 객체를 감싸고 있는 객체로 감싼 객체와 타입이 동일
* 프록시 객체가 객체를 감싸서 client의 요청을 처리하게 하는 패턴
* 접근 제어, 부가 기능 추가 등의 이유로 사용
* 원래 객체와 같은 interface를 구현해줘야 하고 객체를 주입받아 interface의 메소드들을 위임받아 사용하고 코드를 추가 해 줌

#### 문제점

이렇게 해주면 원래 코드에 손을 쓰지 않고도 기능을 추가 할 수는 있지만 , 
프록시 객체에 중복코드가 발생할 수 있고 다른 클래스에서도 동일한 기능을 사용하기 위해 
매번 코딩을 해줘야하는 부분에서 효율적이지 못함

#### 그래서

![](https://velog.velcdn.com/images/andan/post/0ee7a6ab-e1fe-415f-ab5c-6fd6f91cab7e/image.png)

이렇게 Spring AOP를 사용함

> ## 예시

![](https://velog.velcdn.com/images/andan/post/5e63a239-d4ba-470a-aaa6-2628dfdc3cf9/image.png)

### 문제점

* 위의 A, B, C 클래스에서 동일한 색깔의 선들의 의미는 클래스들에 나타나는 비슷한(중복되는) 메소드, 필드, 코드들이 나타난다는 것
* 이러한 경우 만약 클래스 A에 주황색 부분을 수정해야 한다면 B, C 클래스들에 주황색 부분에 해당하는 곳을 찾아가 전부 코드를 수정해야 함
* SOLID 원칙도 위배하며 유지보수도 쉽지 않을 것
* 이런식으로 반복되는 코드를 흩어진 관심사 라고 함

### 해결방안

* 흩어진 관심사를 AOP는 Aspect를 이용해서 해결
* 흩어져 있는 부분들을 Aspect를 이용해서 모듈화 시킴
* 개발자가 모듈화 시킨 Aspect를 사진에서 위에 클래스에 어느 곳에 사용해야 하는지만 정의해주면 됨

> ## 구현 방법

### Maven

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

### Gradle

```
implementation 'org.springframework.boot:spring-boot-starter-aop'
```

* Spring에서 AOP를 사용하기 위해서는 spring-starter-aop 의존성을 추가해야 함

> ## 예제

* 모든 메소드의 호출 시간을 측정할 때 많이 사용

아래 MemberService1 클래스의 메소드들의 호출 시간을 측정하려면

![](https://velog.velcdn.com/images/andan/post/2d234217-e3ef-455c-9d74-1ce33110c33b/image.png)

이렇게 하나씩 try-finally로 묶어줘야 함

![](https://velog.velcdn.com/images/andan/post/4c97fd20-103c-4831-bb72-ae252eaac2fe/image.png)![](https://velog.velcdn.com/images/andan/post/41911d79-4b94-44a3-b942-0b64cbdaa938/image.png)

### 문제점

* 회원가입, 회원 조회에 시간을 측정하는 기능은 핵심 관심 사항이 아님
* 시간을 측정하는 로직은 공통 관심 사항임
* 시간을 측정하는 로직과 핵심 비즈니스의 로직이 섞여서 유지보수가 어려움
* 시간을 측정하는 로직을 별도의 공통 로직으로 만들기 매우 어려움

#### 하지만 @Aspect로 묶어준다면 

![](https://velog.velcdn.com/images/andan/post/de736c9d-8a04-4e75-b4af-a7a66230ad92/image.png)

### 해결방안

* 회원가입, 회원 조회등 핵심 관심사항과 시간을 측정하는 공통 관심 사항을 분리함
* 시간을 측정하는 로직을 별도의 공통 로직으로 만듬
* 핵심 관심 사항을 깔끔하게 유지 가능
* 변경이 필요하면 이 로직만 변경하면 됨
* 원하는 적용 대상을 선택 가능

> ## 결론

* 스프링 AOP는 소프트웨어 개발에서 유용한 패러다임 중 하나로, 모듈화와 유연성을 높여줌
* 다양한 기능을 분리하고 관리할 수 있는 AOP의 장점은 개발에서 매우 유용하게 사용 가능