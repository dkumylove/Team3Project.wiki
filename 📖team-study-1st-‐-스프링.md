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
- 객체 조립기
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
```
@Autowired
private MemberDao memberDao;
```
   - 필드에 직접 의존성을 주입하는 방식
   - 스프링에서 권장하지 않는 방식
   - 테스트와 유지보수의 어려줌
   - 가끔 특별한 상황에서 사용한다.

**2. SETTER 주입**
```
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
```
@Bean
public MemberDao memberDao() {
	return new MemberDao();
}
```
```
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


---

### 4) 컴포넌트 스캔


---

### 5) 빈라이프사이클 
- 객체 또는 컴포넌트의 생명주기를 나타내는 용어
- 객체지향 프로그래밍과 프레임워크 기반 개발에서 주로 사용 됨
- 스프링 컨테이너는 빈 객체의 라이프사이클을 관리함

> 객체 생성 -> 의존 설정 -> 초기화 -> 소멸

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