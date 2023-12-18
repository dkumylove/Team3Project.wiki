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
[김현교 정리 : AOP란 무엇일까](https://velog.io/@andan/%EC%95%8C%EC%93%B8%EC%8B%A0%EC%BD%94-AOP%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%BC%EA%B9%8C)