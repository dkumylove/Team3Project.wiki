# team study 2nd : 이다은
### 1. 자바

1) 클래스와 객체
- 클래스란 ?
객체를 생성하기 위한 템플릿 혹은 설계도로서 속성과 메서드의 집합을 의미한다.

- 객체란 ?
객체는 상태와 행위를 가지며 식별가능한 모든 것을 의미한다. new 생성자 메서드를 통해 메모리에 필요한 공간이 생기며 단순한 설계도에 불과했던 클래스가 실제 힙 영역에 생성된 것을 인스턴스라고 표현한다.

2) 인스턴스 변수와 정적 변수
- 인스턴스 변수
인스턴스 마다 새로 생성되는 변수로서 객체의 상태를 나타낸다.

- 정적 변수(static)
모든 인스턴스에서 공유되는 변수

3) 메서드
동작을 정의하는 함수이며, 반환값을 가질 수도 있고 매개변수로 입력값을 받을 수 있다.

4) 접근제어자
- private : 해당 클래스 내부에서만 접근할 수 있으며, 멤버 변수에 직접 접근을 막기위해 사용하기도 한다.
- public : 모든 클래스에서 접근 가능
- default : 같은 패키지 내에서 접근 가능
- protected : 다른 패키지에서는 상속한 클래스에서 접근 가능하고, 그 외에 default와 범위가 같다.


5) 상속과 다형성
- 상속은 기존 클래스의 특성과 행위를 새로운 클래스에서 재사용하는 메커니즘입니다. 부모 클래스(또는 상위 클래스, 기본 클래스)에서 정의된 속성과 메서드를 자식 클래스(또는 하위 클래스, 파생 클래스)에서 상속받아 사용할 수 있습니다.
- 다형성은 같은 이름의 메서드나 연산자가 다양한 객체에서 다르게 동작하는 능력을 의미합니다. 다형성은 코드의 유연성과 확장성을 증가시키며, 동일한 인터페이스를 통해 다양한 객체를 처리할 수 있도록 합니다.

6) 메서드 재정의
메서드 재정의는 상위 클래스(부모 클래스)에 정의된 메서드를 다시 정의하는 것으로 이름, 매개변수, 반환타입을 동일하게 다시 정의한다. `@Override` 


메서드 오버로딩은 같은 클래스 내에서 메서드의 이름은 같지만, 매개변수의 개수, 타입, 순서가 다르게 정의되는 것을 말한다.


7) 추상클래스/인터페이스
- 추상클래스
추상 클래스(Abstract Class)는 추상 메소드를 선언해 놓고 상속을 통해 자식 클래스에서 메소드를 완성하도록 유도하는 클래스이다. 이러한 특성 탓에 미완성 설계도라고 표현하기도 한다. 
	- 일반 메서드와 필드를 포함할 수 있다.
    - 일부가 추상메서드
> 공통요소가 있을 때 사용
- 인터페이스
추상 클래스보다 추상화 정도가 높아 추상 클래스와 다르게 구현부가 있는 일반 메서드, 일반 변수 멤버 등을 가질 수 없다. 즉, 인터페이스는 구현된 게 아무것도 없는 기본 설계도라고 할 수 있다.
추상 메서드와 상수만을 가지며 자바8부터는 디폴트메서드와 정적메서드를 가질 수 있다.
	- 모든 메서드가 추상메서드 혹은 디폴트/정적 메서드
> 기능을 추가할 때 사용



8) 내부 클래스
- 인스턴스 내부 클래스 (Instance Inner Class):
 	- 외부 클래스의 인스턴스 멤버처럼 동작하며, 외부 클래스의 인스턴스를 생성해야만 사용할 수 있습니다.
	- 외부 클래스의 멤버 변수 및 메서드에 자유롭게 접근할 수 있습니다. 
-  정적 내부 클래스 (Static Inner Class):
 	- 외부 클래스의 인스턴스에 종속되지 않고, 외부 클래스의 정적 멤버처럼 동작합니다.
  	- 정적 내부 클래스는 외부 클래스의 정적 변수와 메서드에만 직접 접근할 수 있습니다.
- 지역 내부 클래스 (Local Inner Class):
 	- 메서드 내부에서만 정의되고 사용됩니다.
 	- 외부 클래스의 인스턴스 변수 및 메서드, 그리고 메서드 내부의 final로 선언된 지역 변수에만 접근할 수 있습니다.
- 익명 내부 클래스 (Anonymous Inner Class)
이름이 없는 내부 클래스로, 주로 인터페이스나 추상 클래스의 인스턴스를 생성하는 데 사용됩니다.

<br>
<br>
<br>
<br>

___

## 📕 JDBCTemplate 이란?

_JdbcTemplate은 **스프링 프레임워크에서 제공하는 JDBC(Java Database Connectivity)** 기반의 데이터베이스 액세스를 단순화하고 편리하게 처리하기 위한 **클래스**이다. JDBC는 자바에서 데이터베이스와의 연결을 관리하고 SQL 쿼리를 실행하는 데 사용되는 표준 API이며, JdbcTemplate은 이러한 JDBC 기능을 더 편리하게 사용할 수 있도록 스프링에서 제공하는 도구 중 하나이다._

_JdbcTemplate을 사용하면 일반적인 JDBC 코드에서 발생할 수 있는 반복적이고 지루한 작업들을 줄일 수 있으며, 예외 처리 및 리소스 관리 등을 자동으로 처리해준다._

- 참고 : https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jdbc/core/JdbcTemplate.html

<br>
<br>

### 🔍 JDBCTemplate의 이점

- 간결한 코드
: JDBC 코드는 보통 많은 부분이 반복되고 번거로운데, JdbcTemplate을 사용하면 이러한 부분을 줄일 수 있습니다. 간결한 코드를 작성할 수 있도록 다양한 템플릿 메서드를 제공합니다.

- 예외 처리 자동화
: JdbcTemplate은 JDBC 연산 중 발생하는 일반적인 예외들을 처리해주는데, 이를 통해 명시적인 예외 처리를 줄일 수 있습니다.

- 콜백 패턴 활용
: JdbcTemplate은 JDBC 연산의 일부 또는 전체를 콜백 패턴을 통해 처리할 수 있도록 지원합니다. 이를 통해 사용자는 특정 작업을 수행하기 위해 필요한 로직을 제공할 수 있습니다(RowMapper와 PreparedStatementCallback).

- 편리한 ResultSet 처리
: JdbcTemplate은 RowMapper 인터페이스를 통해 ResultSet의 데이터를 자바 객체로 매핑할 수 있도록 지원합니다. 이는 반복적인 ResultSet 처리를 편리하게 해줍니다.

- 트랜잭션 관리
: JdbcTemplate은 스프링의 트랜잭션 매니저와 함께 사용될 수 있어서 데이터베이스 트랜잭션을 쉽게 관리할 수 있습니다.

<br>
<br>

### 📝 1. spring-jdbc
_spring-jdbc는 Spring Framework에서 제공하는 JDBC(Java Database Connectivity) 지원을 담당하는 모듈 중 하나로서 데이터베이스와의 연결을 관리하고 JDBC 작업을 수행하는 데 도움을 주는 여러 유틸리티 클래스와 API를 포함하고 있다._

> JDBC API를 개선하면서 커넥션 풀을 제공하는 확장된 API

- 의존성 추가 : `"org.springframework:spring-jdbc:$spring_version"`


<br>


_Spring Framework에서 spring-jdbc 모듈을 사용할 때, 여러 가지 방식으로 커넥션 풀을 사용할 수 있다. 일반적으로 Spring은 외부 커넥션 풀을 사용하도록 구성할 수 있으며 Tomcat의 DataSource가 많이 사용되는데, 이는 Apache Tomcat이 내장하고 있는 커넥션 풀 구현체 중 하나이다._

<br>

> 1. 스프링 jdbc는 커넥션 풀을 지원하는 API이다
2. API는 구현체가 반드시 필요하며, 이때 많이 사용하는 구현체는 tomcat-jdbc의 DataSource이다.

<br>
<br>


### 📝 2. tomcat-jdbc / HikariCP(많이 사용함)
> 즉, spring-jdbc는 커넥션 풀을 지원하는 API이고, tomcat-jdbc의 DataSource는 커넥션 풀의 구현체 이다.

- `DriverManger` -> 커넥션 풀 없음 : 일반적인 접속
- 의존성 추가 : `implementation 'org.apache.tomcat:tomcat-jdbc:10.1.16'`
<br>

_Tomcat의 DataSource는 커넥션을 풀에 반환하여 재사용하므로 개발자가 직접 커넥션을 닫을 필요가 없다._

_Tomcat의 DataSource를 사용하면 커넥션 관리에 대한 부담이 감소하고, 커넥션 풀링을 통해 성능이 향상된다. 개발자는 커넥션을 얻은 후에 필요한 작업을 수행하고, 커넥션을 닫아주는 대신 반환만 하면 된다._


___

✨ 이 때, 커넥션 풀은 미리 만들어 놓은 객체를 받아 사용하는 것이기 때문에 연결된 객체가 유휴상태인지 체크하는 것이 중요하다. 오랜시간 연결이 되어있지 않으면 DB와의 연결이 끊기고 연결이 끊기게 되면 오류가 생기기 때문에 실제 DB와 연결된 상태인지 주기적으로 체크해야 한다.✨
> tomcat-jdbc : 커넥션 풀을 지원하는 연결 객체 -> 자원을 소비함 -> 자원 해제해줘야함

___

<br>

#### 💾  DBConfig 설정 파일

```java
@Configuration
public class DBConfig {

    @Bean(destroyMethod = "close")
    public DataSource dataSource(){
        DataSource dataSource = new DataSource();
        dataSource.setDriverClassName("oracle.jdbc.OracleDriver");
        dataSource.setUrl("jdbc:oracle:thin:@localhost:1521:xe");
        dataSource.setUsername("spring6");
        dataSource.setPassword("aA123456");

        dataSource.setInitialSize(2); // 커넥션 풀을 초기화 할 때 생성할 갯수 많으면 시간이 오래 걸림
        dataSource.setTestWhileIdle(true); // db와의 연결이 끊어졌는 지 확인
        dataSource.setTimeBetweenEvictionRunsMillis(3000); // 유효상태를 유지할 최초 시간
        dataSource.setMinEvictableIdleTimeMillis(30*1000); // 유효 커넥션을 검사할 주기 시간
        return dataSource;
    }

    @Bean
    public JdbcTemplate jdbcTemplate(){
        return new JdbcTemplate(dataSource());
    }
}
```

<br>
<br>

### 📝 3. JdbcTemplate을 이용한 쿼리실행 
_자원해제가 필요하지 않고 컴파일예외가 아닌 런타임예외로 발생하기 때문에 SQLException등 try catch로 잡지 않아도 예외가 발생하지 않는다. 때때로 try catch가 필요하기도 함_
> 자동 매핑이 됨 특정 데이터 객체로 반환해주는 로직이 있다.

_각 연동 기술에 따라 발생하는 예외를 스프링이 제공하는 예외로 변환함으로써 다음과 같이 구현 기술에 상관없이 동일한 코드로 예외를 처리할 수 있게 된다._
- SQLException, HibernateException, PersistenceException -> DataAccessException(RuntimeException)



<br>

> ### 🔍 JDBC API
___
- 조회(SELECT)
ResultSet executeQuery(..)
- 변경(INSERT, UPDATE, DELETE)
int executeUpdate(..) : 반영된 레코드 개수 반환


<br>


#### 💾 query API : 목록 데이터 조회
```java
<T> List<T> query(String sql, RowMapper<T> rowMapper)
/* Execute a query given static SQL, mapping each row to a result object via a RowMapper. */
<T> List<T> query(String sql, RowMapper<T> rowMapper, Object... args)
/* Query given SQL to create a prepared statement from SQL and a list of arguments to bind to the query, mapping each row to a result object via a RowMapper. */
```

- `RowMapper<T>` : 변환, 검색 db에서 가져온 데이터를 가지고 원하는 데이터 객체로 변환해줌
- `...` : 가변적

<br>

```java
new RowMapper<Member>() {
	@Override
    public Member mapRow(ResultSet rs, int rowNum) throws SQLException {
    	return null;
    }
});
```
> RowMapper는 JDBC 결과셋에서 각 행(row)의 데이터를 어떻게 추출할지 정의한 인터페이스로서 구현을 통해 ResultSet에서 읽은 데이터를 자바 객체의 setter메서드를 통해 매핑할 수 있다.


<br>

#### 🔴 update - selectTest
```java
	@Test
    @DisplayName("조회테스트")
    void selectTest(){
        String sql = "select * from member";
        List<Member> memberList = jdbcTemplate.query(sql, this::mapper);
        memberList.stream().forEach(System.out::println);
    }
    
    private Member mapper(ResultSet rs, int i) throws SQLException{
        return Member.builder()
                .userId(rs.getString("USER_ID"))
                .userPw(rs.getString("USER_PW"))
                .userName(rs.getString("USER_NAME"))
                .userNo(rs.getLong("USER_NO"))
                .email(rs.getString("EMAIL"))
                .build();
    }

```

<br>



#### 💾 update API : 추가, 수정, 삭제
```java
int update(String sql)
/* Issue a single SQL update operation (such as an insert, update or delete statement). */
int update(String sql, Object... args)
/* Issue a single SQL update operation (such as an insert, update or delete statement) via a prepared statement, binding the given arguments. */
```

<br>

#### 🔴 update - insertTest
```java
@ExtendWith(SpringExtension.class)
// 테스트환경에서의 스프링 컨테이너로 사용할 클래스
@ContextConfiguration(classes = AppConfig.class)
class DBConfigTest {

    @Autowired
    private DataSource dataSource;

    @Autowired
    private JdbcTemplate jdbcTemplate;
    
    @Test
    void insertTest(){
        // DataAccessException -> RuntimeException = 예외처리 x
        String sql = "insert into member (user_no, user_id, user_name, user_pw, email)" +
                "values (seq_member.nextval, ?, ?, ?, ?)";
        int update = jdbcTemplate.update(sql, "user01", "hong01", "123456", "e@e");
        System.out.println(update); // 1
    }
 }
```

<br>

#### 🔍 SQL Log 확인하기
- API : slf4j-api
- 구현체 : logback-classic 


> - 정보의 양에 따라 로그 레벨이 있음 / 아래로 갈수록 양이 많아짐
		- FATAL
		- ERROR
		- WARN : 기능에 문제는 없지만, 향후 문제 가능성이 있음
		(정보성 로그)
		- INFO
		- DEBUG
		- TRACE
        
<br>

> xml properties로 로그레벨을 설정할 수 있음 -> 패키지는 resource : 정적 자원

#### 💾 logback.xml

```xml
<?xml version="1.0" encoding="UTF-8" ?>

<configuration>
    <appender name="stdout" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d %5p %c{2} - %m%n</pattern>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="stdout" />
    </root>

    <logger name="org.springframework.jdbc" level="TRACE" />
</configuration>
```

- `ConsoleAppender` : 콘솔화면에 로그 출력 / html등 파일로 출력하는 경우도 있음
- `%d %5p %c{2} - %m%n` : `%d`(날짜, 시간) / `%5p`(5자 내에서 로그 레벨 출력) / `%c{2}`(패키지를 한글자로 요약 + 클래스명) / `%m`(출력 메세지)
- `INFO` : 기본 레벨을 인포로 설정하여 인포 이상 모든 레벨 출력
- `<logger name="org.springframework.jdbc" level="TRACE" />`  : 특정 패키지는 디버그레벨


<br>
<br>

### 📝 4. PreparedStatementCreator를 이용한 쿼리 실행

#### 🔴 PreparedStatementCreator - KeyHolder(자동생성 키값) 사용
```java
@ExtendWith(SpringExtension.class)
// 테스트환경에서의 스프링 컨테이너로 사용할 클래스
@ContextConfiguration(classes = AppConfig.class)
class DBConfigTest {

    @Autowired
    private DataSource dataSource;

    @Autowired
    private JdbcTemplate jdbcTemplate;
    
    @Test
    @DisplayName("insert후 시퀀스 번호 추출하기")
    void insertTest2() {
            KeyHolder keyHolder = new GeneratedKeyHolder();
            int affectedRows = jdbcTemplate.update(con -> {
                        String sql = "INSERT INTO MEMBER (USER_NO, USER_ID, USER_PW, USER_NAME, EMAIL) \n" +
                                "VALUES (SEQ_MEMBER.nextval, ?, ?, ?, ?)";
                        PreparedStatement preparedStatement = con.prepareStatement(sql, new String[]{"USER_NO"});
                        preparedStatement.setString(1, "USER201");
                        preparedStatement.setString(2, "123456");
                        preparedStatement.setString(3, "사용자201");
                        preparedStatement.setString(4, "USER199@test.org");
                        return preparedStatement;
                    }
                    , keyHolder);
//        keyHolder.getKey();  반환 타입이 NUMBER임
            Long key = keyHolder.getKey().longValue();
            System.out.println(key);
      }
    
 }
```

<br>

<br>

### 📝 5. queryForObject() : 단일 데이터 조회, 통계형 데이터
#### 🔴 queryForObject() : 예외에 민감 (DataAccessException 예외)
```java
@ExtendWith(SpringExtension.class)
// 테스트환경에서의 스프링 컨테이너로 사용할 클래스
@ContextConfiguration(classes = AppConfig.class)
class DBConfigTest {

    @Autowired
    private DataSource dataSource;

    @Autowired
    private JdbcTemplate jdbcTemplate;
    
	@Test
    @DisplayName("1건 조회")
    void selectTest2(){
        String user_id = "USER201";
        String sql = "select * from member where user_id = ?";
        try {
            Member member = jdbcTemplate.queryForObject(sql, this::mapper, user_id); // 예외에 민감하다.
            System.out.println(member);
        }catch (DataAccessException e){
            System.out.println("조회된 데이터 없음");
        }
    }
    
    @Test
    @DisplayName("멤버수 조회")
    void selectTest3(){
        String sql="select count(*) from member";
        Long l = jdbcTemplate.queryForObject(sql, long.class);
        System.out.println(l);
    }
 }
```

<br>

<br>

### 📝 6. @Transactional
_SQL의 실행 단위로 commit(DB영구반영)전 까지가 하나의 트랜잭션이다._
_트랜잭션을 수동으로 관리해줘야 할 때(연속된 커리는 수동으로 관리해야함) 사용_

- 기본값 : autocommit(true) : 1개 SQL 실행시 자동 COMMIT


#### 💾 `@Transactional` 애너테이션(트랜잭션 AOP)
```
conn.setAutocommit(false); // 공통 기능 

// 핵심 기능
SQL1 
SQL2
SQL3
...

conn.commit(); // 공통 기능
```



