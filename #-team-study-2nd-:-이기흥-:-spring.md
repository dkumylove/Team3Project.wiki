# team study 2nd : 이기흥

## 2) MyBatis와 스프링 연동
### MyBatis 란?
- 객체지향언어인 자바의 관계형 데이터베이스 프로그래밍을 <br>
좀 더 쉽게 구현할 수 있도록 도와 주는 개발 프레임워크 <br>

- 자바는 JDBC API를 제공해 주지만, 이런 JDBC를 이용하면 <br>
한 개의 클래스에 반복된 코드가 존재 하기 때문에, <br>
한 파일에 Java 언어와 SQL 언어가 섞여 있어서 재사용성 등이 안 좋아지는 단점이 발생함 <br>
- MyBatis는 이러한 JDBC의 단점들을 개선했으며, <br>
개발자가 작성한 SQL 명령어와 자바 객체를 매핑해 주는 기능을 제공하고, <br>
기존에 사용하던 SQL 명령어를 재사용이 가능하게 해 줌. <br>

### 사용목적 :
데이터베이스 쿼리와 프로그래밍 언어를 분리해서 유지보수성과 <br>
생산성을 높이는 것 <br>

### MyBatis 관련 라이브러리 추가
 - spring-jdbc/ spring-tx : <br>
스프링에서 데이터베이스 처리와 트랜잭션 처리 <br>
- mybatis/mybatis-spring <br>
MyBatis와 스프링 연동용 라이브러리 <br>

- SqlSessionFactoryBean을 이용해서 <br>
SqlSession을 사용해 보는 테스트는 기존의 MemberMapper.Test 클래스에 추가해서 확인 <br>

_테스트하는 코드는  src/test/java 하위 폴더에 생성해야함 _

SqlSessionFactory를 이용해서 코드를 작성해도 직접 Connection을 얻어서 JDBC 코딩이 가능하지만, <br>
 좀 더 편하게 작업하기 위해서는 SQL을 어떻게 처리할 것인지를 별도의 설정을 분리해 주고, <br>
자동으로 처리되는 방식을 이용하는 것이 좋습니다. <br>
이를 위해서는 MyBatis의 Mapper를 작성해 줘야 함 <br>

- Mapper 인터페이스를 만들고 <br>
MemberMapper 인터페이스에 MyBatis 어노테이션을 이용해 SQL을 메서드에 추가 <br>

### Mapper 설정 : 
Mapper 작성했다면 <br>
MyBatis가 동작할 때 Mapper를 인식할 수 있도록  <br>
클래스 선언부에 mybatis-spring에서 사용하는 @MapperScan를 이용해서 처리 <br>
(DBConfig 선언부) <br>

MemberMapper.xml <br>
MyBatis를 이용해서 SQL을 처리할 때 <br>
어노테이션을 이용하는 방식이 압도적으로 편리하기는 하지만, <br>
SQL이 복잡하거나 길어지는 경우에는 어노테이션 보다는 <br>
 XML을 이용하는 방식을 더 선호하게 됨 <br>

google에 mybatis 검색해서 나오는 사이트 <br>
- 시작하기 - 매핑된 SQL 구문 살펴보기 설정 복사 <br>
- SQL문 <br>

최종확인은 MemberMapper.Test 클래스에서 <br>
테스트 작업 <br>

마지막으로 slf4j 설정 <br>
slf4j-api <br>
logback-classic <br>
의존성 추가하고 <br>
logback.xml에 로거 설정 <br>

**slf4j를 설정하는 이유는 <br>**
**파라미터에 값이 들어갔는지 안들어갔는지 <br>**
**콘솔창에서 확인할 수 있음 <br>**
**LEVEL을 Trace로 설정하면 정보가 더 자세히 나옴 <br>**