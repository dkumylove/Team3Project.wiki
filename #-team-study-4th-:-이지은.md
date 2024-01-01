# team study 4th
🗓️ 스터디 기간 : 12/30~1/5

---
## 자바
### 1) 날짜&시간

---

## 스프링 복습
### 1) 스프링 Data JPA
#### 1. JPA 동작 방식
#### 0) ORM : 객체 <- 번역(ORM) -> DB
<img src="https://blogfiles.pstatic.net/MjAyMzEyMjJfMjA4/MDAxNzAzMjIzNDIyMTI5.1Yu2v6g39kmt7tRDaWEzcLxp_7cnBD_F1TFv6dWMWncg.TxzkNjAaNcf8hhMFjnBQgcTNklUQQLzIi6-LYOEw8s0g.PNG.dkumylove/image.png?type=w1" />

#### 1) JPA란?
- **JPA (Java Persistence API)** : ORM 표준 (Object Relational Mapping) : 설계 틀만 제공 : 구연체 없음
- Hibernate Entity Manager : 제일 많이 사용하는 구연체
​
- **자바 영속성 API** 
- 영속성 : 상태 변화 감지 메모리 (Persistence Context) :  엔테티가 감지되는 메모리 : 변화에 따라서 쿼리가 실행됨
   - : 데이터 값이 변경 : UPDATE 쿼리 
   - : 없는 데이터를 추가한 엔티티 : INSERT 쿼리 
   - : 데이터 제거 : DELETE 쿼리 
​
- 동일한 코드 -> 드라이버 변경 -> 플랫폼에 맞는 쿼리 실행 
​
- EntityManagerFactory 
   - -> EntityManager : 엔티티 영속성 관리 

- **JPA 장점**
   - **특정 데이터베이스에 종속되지 않음**
      - 애플리케이션 개발을 위해 데이터베이스로 오라클oracle을 사용하여 개발을 진행했다고 가정해보자. 만약 오라클을 오픈소스인 MariaDB로 변경한다면 데이터베이스마다 쿼리문이 다르기 때문에 전체를 수정해야 한다. 따라서 처음 선택한 데이터베이스를 변경하기 어렵다. 하지만 JPA는 추상화한 데이터 접근 계층을 제공한다. 설정 파일에 어떤 데이터베이스를 사용하는지 알려주면 얼마든지 데이터베이스를 변경할 수 있다.
   - **객체지향적 프로그래밍**
      - JPA를 사용하면 데이터베이스 설계 중심의 패러다임에서 객체지향적으로 설계가 가능하다. 이를 통해 좀 더 직관적이고 비즈니스 로직에 집중할 수 있도록 도와준다.
   - **생산성 향상**
      - 데이터베이스 테이블에 새로운 컬럼이 추가되었을 경우, 해당 테이블의 컬럼을 사용하는 DTO 클래스의 필드도 모두 변경해야 하다. JPA에서는 테이블과 매핑된 클래스에 필드만 추가한다면 쉽게 관리가 가능하다. 또한 SQL문을 직접 작성하지 않고 객체를 사용하여 동작하기 때문에 유지보수 측 .면에서 좋고 재사용성도 증가한다.
- **JPA 단점**
   - **복잡한 쿼리 처리**
      - 통계 처리 같은 복잡한 쿼리를 사용할 경우는 SQL문을 사용하는 게 나을 수도 있다. JPA에서는 Native SQL을 통해 기존의 SQL문을 사용할 수 있지만 그러면 특정 데이터베이스에 종속된다는 단점이 생긴다. 이를 보완하기 위해서 SQL과 유사한 기술인 JPQL을 지원한다.
   - **성능저하 위험**
      - 객체 간의 매핑 설계를 잘못했을 때 성능 저하가 발생할 수 있으며, 자동으로 생성되는 쿼리가 들때문에 개발자가 의도하지 않는 쿼리로 인해 성능이 저하되기도 한다.
   - **학습 시간**
      - JPA를 제대로 사용하려면 알아야 할 것이 많아서 학습하는 데 시간이 오래 걸린다.
관계형 데이터베이스를 충분히 알아야 JPA를 잘 사용할 수 있기 때문에 관계형 데이터베이스를 학습한 후 JPA를 사용하기를 권한다.


#### 2) JPA 동작 방식
<img src="https://blogfiles.pstatic.net/MjAyMzEyMjJfODAg/MDAxNzAzMjIzNDU1Mzk0.rcQezzR-_RoEG0iRyfuZ9jX8erw2dWsDgkFTkmoRaO4g.-tXfamHb20M9ImRDf21pO1GTOtP-c87TCDLdMLYoC2og.PNG.dkumylove/image.png?type=w1" />

- 상태변환 감지가 핵샘 
​
   - 엔티티 : 엔티티 클래스의 정의 : 테이블의 정의 
      - : 각각의 엔티티는 데이터 하나 하나 
      - : 데이터베이스의 테이블에 대응하는 클래스
​
   - 엔티티 매니저 팩토리 EntityManagerFactory 
      - : 엔티티 매니저 인스턴스를 관리하는 주체
      - : 애플리케이션 실행 시 한 개만 만들어지며 사용자로부터 요청이 오면 엔티티 매니저 팩토리로부터 엔티티 매니저를 생성
   - 엔티티 매니저  EntityManager : 엔티티의 영속성 관리 
      - 영속성 컨텍스트에 접근하여 엔티티에 대한 데이터베이스 작업을 제공
      - 내부적으로 데이터베이스 커넥션을 사용해서 데이터베이스에 접근
         - 1) find() : 조회, 기본키로 조회, 이미 영속성에 엔티티가 있으면 DB에서 조회 X - 1차 캐시, 성능상 이점 
            - 기본키만 가지고 조회 : 조회시에는 한계
            - JPQL(Java Persistence Query Language)
               - 일반 SQL과는 차이점
                  - : 문법
                  - : 조회 결과시 엔티티 : 영속 상태 - 변화 감기 기능
                  - : 쿼리 : 테이블, 엔디디 기준의 쿼리
         - 2) persist() : 영속성 컨텍스트에 엔티티를 영속  : 상태 감지 시작
         - 3) remove() : 영속성 상태 -> 제거 상태 : DELETE
         - 4) flush() : DB 반영 
            - 참고)
               - find(..) 조회 메서드 호출시 flush()가 먼저 진행 되고 -> 조회 
         - 5) detach() : 영속성 분리 : 상태감지 X
         - 6) clear() : 영속성 전체 제거
         - 7) merge() : 분리된 영속성 -> 영속 상태  : 상태 감지 O

#### 3) 영속성 컨텍스트 사용 시 이점


#### 4) 영속성 컨텍스트 
- 엔티티를 영구 저장하는 환경으로 엔티티 매니저를 통해 영속성 컨텍스트에 접근


#### 5) 엔티티의 생명주기
<img src="https://blogfiles.pstatic.net/MjAyMzEyMjZfMjYx/MDAxNzAzNTQ5MDY5NTA2.HB_Uc0QOLZUh-nDJ2UWxMulx0dFBccJvttB47jM9vJkg.IJuVJVn0kSAR4XMwrXLw18PB11Qk0zkLNBg_dPdNAEwg.PNG.dkumylove/image.png?type=w1" />

생명주기 | 내용
-- | --
비영속(new) | new 키워드를 통해 생성된 상태로 영속성 컨텍스트와 관련이 없는 상태
영속(managed) | - 엔티티가 영속성 컨텍스트에 저장된 상태로 영속성 컨텍스트에 의해 관리되는 상태- 영속 상태에서 데이터베이스에 저장되지 않으며, 트랜잭션 커밋 시점에 데이터베이스에 반영
준영속 상태(detached) | 영속성 컨텍스트에 엔티티가 저장되었다가 분리된 상태
삭제 상태(removed) | 영속성 컨텍스트와 데이터베이스에 삭제된 상태

---

#### 2. Entity 설계하기

#### 1) 엔티티 매핑 관련 애노테이션

- @Entity : 
   - 엔티티명 : 기본값 : 클래스명
   - 참고) JPQL(Java Persistence Query Language)
   - name, value  - 엔티티 명을 직접 설정 
- @Table 
   - name : 테이블 명 
      -  : 엔티티 명 == 테이블명 
- @Temporal 
   - Date, Calendar 클래스 관련 : 날짜, 시간, 날짜 + 시간 
   - 지금은 거의 사용할일이 없음
   - java.time API  사용시 필요 X
      - LocalDate, LocalTime, LocalDateTime 
- @CreatedDate, @LastModifiedDate 
   - : 엔티티 변화 감지를 통해서 변경(DB와 상관 X)
   - : 변화 감지를 위한 이벤트 리스너

- 엔티티 매핑 관련 애노테이션

애노테이션 | 설명
-- | --
@Entity | 클래스를 엔티티로 선언
@Table | 엔티티와 매핑할 테이블을 지정
@Id | 테이블의 기본키에 사용할 속성을 지정
@GeneratedValue | 키 값을 생성하는 전략 명시(자동증감)오라클 : 시퀀스MySQL : 테이블
@Lob | BLOB(Binary Large Object : 이진 데이터를 저장), CLOB(Character Large Object : 문자 기반의 대용량 데이터를 저장) 타입 매핑
@CreationTimestamp | insert 시 시간 자동 저장
@UpdateTimestamp | update 시 시간 자동 저장
@Enumerated | enum 타입 매핑
@Transient | 해당 필드 데이터베이스 매핑 무시
@Temporal | 날짜 타입 매핑(지금은 거의사용안함)
@CreatedDate | 엔티티가 생성되어 저장될 때 시간 자동 저장
@LastModifiedDate | 조회한 엔티티의 값을 변경할 때 시간 자동 저장


#### 2) 공통 속성화
- @MappedSuperclass : 공통 속성화를 위한 상위 클래스 
- @Column 속성
   - 테이블을 생성할 때 컬럼에는 다양한 조건들이 들어갑니다. 예를 들면 문자열을 저장하는 VARCHAR 타입은 길이를 설정할 수 있고, 테이블에 데이터를 넣을 때 데이터가 항상 존재해야 하는 Not Null 조건 등이 있습니다.
   - @Column 어노테이션의 속성을 이용하면 테이블에 매핑되는 컬럼의 이름, 문자열의 최대 저장 길이 등 다양한 제약 조건들을 추가할 수 있습니다.


속성 | 설명 | 기본값
-- | -- | --
name | 필드와 매핑할 컬럼의 이름 설정 | 객체의 필드 이름
unique(DDL) | 유니크 제약 조건 설정 | -
insertable | insert 가능 여부 | true
updatable | update 가능 여부 | true
length | String 타입의 문자 길이 제약조건 설정 | 255
@nullable(DDL) | null 값의 허용 여부 설정, false로 설정하면 DDL 생성시에 not null 제약조건 추가 | -
@columnDefinition | 데이터베이스 컬럼 정보 직접 기술@Column(columnDefinition = "varchar(5) default '10' not null")직접정의, 권장하지 않음 | -
precision, scale(DDL) | BigDecimal 타입에서 사용(BigInteger 가능) precision은 소수점을 포함한 전체 자리수이고, scale은 소수점 자시수 Double과 float 타입에는 적용되지 않음. | -

#### 3) @IdClass
- : 기본키를 여러 컬럼을 조합해서 생성
- : 게시글 조회수 - UV
   - 브라우저 정보(User-Agent) + IP + 회원번호(0) : UID + 게시글 번호(ID)
- 동등성비교 꼭 필요함 @EqualsAndHashCode

--- 

#### Repository 설계하기

- CrudRepository 인터페이스
- JpaRepositoy 인터페이스
   - flush()

- DAO 클래스 대체 
   - 프롭시 형태이기때문에 인테페이스 정의

1. JpaRepository 인터페이스  : 상속 
​2. JpaRepository에서 지원하는 메서드 
```java
- S save(S entity) : persist(...) : 영속성 상태로 추가 
- S saveAndFlush(S entity) : persist() + flush()
- List<S> saveAll(Collection<S> ...) 
- List<S> saveAllAndFlush(....)
- void flush()
- void delete(T entity) : remove(...)
- count()
- Iterable findAll() 
- S findOne(..)
- S findById(기본키)
```

- 참고) find로 시작하는 메서드 : 영속 상태 
     -  get로 시작하는 메서드 : 비영속 상태 - 상태변화 감지 X
  
- flush() : 상태 변화 감지 -> DB 에 반영
​
- ☆Pageable 인터페이스 : 페이징 관련 기능, 설정
   - PageRequest
   - 반환값 Page<T>

---

#### 쿼리 메서드

- @Query 애노테이션
   - JPQL
   - 복잡한 쿼리는 쿼리에노테이션 사용
​
- JPQL(Java Persistence Query Language)
- 엔티티 기준의  SQL, 조회 결과 영속성 상태
​
- Querydsl
​   - 애플리케이션을 개발하려면 데이터를 조회하는 기능은 필수
   - 쿼리 메서드는 스프링 데이터 JPA에서 제공하는 핵심 기능 중 하나로 Repository 인터페이스에 간단한 네이밍 룰을 이용하여 메서드를 작성하면 원하는 쿼리를 실행
   - 쿼리메서드를 이용할 때 가장 많이 사용하는 문법으로 find를 사용합니다. 엔티티의 이름은 생략이 가능하며, By 뒤에는 검색할 때 사용할 변수의 이름을 적어준다.

```java
find + (엔티티 이름) + By + 변수이름
```

- 쿼리 메서드 Sample 및 JPQL snippet

Keyword | Sample | JPQL snippet
-- | -- | --
And | findByLastnameAndFirstname | ... where x.lastname = ?1 and x.firstname = ?2
Or | findByLastnameOrFirstname | ... where x.lastname = ?1 or x.firstname = ?2
Is, Equal | findByFirstnamefindByFirstnameIsfindByFirstnameEquals | ... where x.firstname = ?1
Between | findByStartDateBetween | ... where x.startDate between ?1 and ?2
LessThan | findByAgeLessThan | ... where x.age < ?1
LessThanEqual | findByAgeLessThanEqual | ... where x.age <= ?1
GreaterThan | findByAgeGreaterThan | ... where x.age > ?1
GreaterThanEqual | findByAgeGreaterThanEqual | ... where x.age >= ?1
After | findByStartDateAfter | ... where x.startDate > ?1
Before | findByStartDateBefore | ... where x.startDate < ?1
isNull, NullisNonNull | findByAge(is)Null | ... where x.age is null
NotNull | findByAge(Is)NonNull | ... where x.age not null
Like | findByFirstnameLike | ... where x.firstname like ?1
NotLike | findByFirstnameNotLike | ... where x.fistname not like ?1
StartingWith | findByFirstnameStartingWith | ... where x.firstname like ?1 (parameter bound with appended %)
EndingWith | findByFirstnameEndingWith | ... where x.firstname like ?1 (parameter bound prepended %)
Containing | findByFirstnameContaining | ... where x.firstname like ?1 (parameter bound wrapped in %)
OrderBy | findByAgeOrderByLastnameDesc | ... where x.age = ?1 order by x.lastname desc
Not | findByLastnameNot | ... where x.lastname <> ?1
In | findByAgeIn(Collection<Age> ages) | ... where x.age in ?1
NotIn | findByAgeNotIn(Collection<Age> ages) | ... where x.age not in ?1
True | findByActiveTrue() | ... where x.active = true
False | findByActiveFalse() | ... where x.active = false
IgnoreCase | findByFirstnameIgnoreCase | ... where UPPER(x.firstname) = UPPER(?1)

---

#### 연관 관계 매핑 
#### 1. 일대일(1:1) : @OneToOne  : 이너조인과 비슷

- 회원 - 주소
- 외래키가 만들어질때 유니크 제약조건이 걸리게 됨

#### 2. 일대다(1:N) : @OneToMany : 회원 : 주문관계
- 일 : 회원
- 다 : 게시글
- @ManyToOne 없으면 실행 불가
- 연관관계 주인을 명시 : 필수 : 관계를 통제할수 있는 쪽이 주인 : 외래키가 있는 쪽이 주인임
   - 1) Many 쪽이 주인
   - 2) 외래키가 있는 쪽
- 연관관계주인
   - 1) 데이터 수정, 삭제 가능
   - 연관관계의 주인은 외래키가 있는 곳으로 설정
   - 연관 관계의 주인이 외래키를 관리(등록, 수정, 삭제)
   - 주인이 아닌 쪽은 연관 관계 매핑 시 mappedBy 속성의 값으로 연관 관계 주인을 설정
   - 주인이 아닌 쪽은 읽기만 가능
- mappedBy : 연관관계 주인 명시
​
- StackOverFlowError : 메모리 부족 발생
- Lombok : tostring()
   - : getter를 통해서 출력
   - 무한반복 : 순환참조 발생
   - ex) 
   - 참조변수를 출력 -> toString() ...
- member -> getItems() -> toString() -> getMember() -> toString() -> getItems() ->  toString() -> getMember() -> getItems() -> toString() -> getMember()
- 해결방법 2가지
   - 1) 설정파일로 설정
   - 2) 롬복에서  toString() 상세 설정
      - @ToString
         - .Exclude
            - @ToString.Exclude
         - .Include

#### 3. 다대일(N:1) : @ManyToOne : 주문: 회원관계  ☆☆ 가장 많이 사용★★
- 다 : 게시글
- 일 : 회원
​
- 참고)
   - @JoinColum : 외래키로 설정되는 필드명을 직접 설정
   - 외래키 : Many쪽 생성

#### 4. 다대다(N:M) : @ManyToMany : 
- 게시글 - 해시태그
   - 게시글1 - 태그1, 태그2
   - 게시글2 - 태그1, 태그3
   - 게시글3 - 태그2, 태그3
   - 태그1 - 게시글1, 게시글2
- 외래키가 생성되지 않는다.
- 다대다 관계는 관계를 연결하기 위한 중간 테이블이 생성된다.

--- 

#### 지연로딩

- 1) FetchType.EAGER : 즉시로딩 - 처음부터 join 형태로 SQL 수행
   - 너무 많은 테이블을 처음부터 조인 : 성능 저하
   - 모든테이블이 모든 로직에서 필요한것 아니무로
- 2) FetchType.LAZY : 지연로딩 - 메인 엔티티 쿼리만 수행, 필요할 때만 2차 쿼리 형태 실
   - 글로벌 전략 : 지연로딩 기본
      - 필요할 땐 부분적으로 즉시로딩 전략 사용 - Fetch 조인 ( n + 1 문제) : ex) exam02 : Ex06Test : test3
         - n + 1 문제 해결방법 : ☆☆☆☆면접 단골문제
            - JPQL - FETCH
            - @EntityGraph : 즉시 로딩할 엔티티 명시
            - QueryDsl 쿼리 빌딩(fetchJoin())
         - JPQL에서 성능 최적화를 위해 제공하는 기능(SQL에서의 페치 조인과 다른 개념)
         - 연관된 엔티티나 컬렉션을 한 번에 같이 조회
         - 명령어 : JOIN FETCH
         - 문법 : [LEFT [OUTER] | INNER ] JOIN FETCH 조인경로
   - 엔티티하나만 가동 나머지는 필요할때만 가져오는 방법
- 여러개의 테이블이 연결되며 많은 조인을 실행시 많은 연결로 성능의 저하 발생하기 때

---

#### 영속성 전이

- @OneToMany
   - cascade
   - ON DELETE CASCADE

- 영속성 전이란?
   - 영속성 전이 즉, 'cascade'의 사전적 정의는 '작은 폭포', '폭포처럼 흐르다'라는 뜻이 있습니다.
   - 영속성 전이란 엔티티의 상태를 변경할 때 해당 엔티티와 연관된 엔티티의 상태 변화를 전파시키는 옵션입니다.
   - 이때 부모는 One에 해당하고 자식은 Many에 해당합니다. 예를 들어 BoardData 엔티티가 삭제되었을 때 해당 엔티티와 연관되어 있는 FileInfo 엔티티가 함께 삭제되거나, BoardData 엔티티를 저장할 때 BoardData 엔티티에 담겨있던 FileInfo 엔티티를 한꺼번에 저장할 수 있습니다.
   - 상태가 전파되는 모습을 폭포가 흐르는 모습으로 상상하면 떠올리기 쉽습니다.

CASCADE 종류 | 설명
-- | --
PERSIST | 부모 엔티티가 영속화될 때 자식 엔티티도 영속화
MERGE | 부모 엔티티가 병합될 때 자식 엔티티도 병합
REMOVE (그나마 사용) | 부모 엔티티가 삭제될 때 연된된 자식 엔티티도 삭제
REFRESH | 부모 엔티티가 refresh되면 연관된 자식 엔티티도 refresh
DETACH | 부모 엔티티가 detach 되면 연관된 자식 엔티티도 detach 상태로 변경
ALL | 부모 엔티티의 영속성 상태 변화를 자식 엔티티에 모두 전이

- 영속성 전이 옵션을 무분별하게 사용할 경우 삭제되지 말아야 할 데이터가 삭제될 수 있으므로 조심해서 사용해야 합니다.
- 영속성 전이 옵션은 단일 엔티티에 완전히 종속적이고 부모 엔티티와 자식 엔티티의 라이프사이클이 유사할 때 cascade 옵션을 활용하기를 추천합니다.