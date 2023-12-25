# team study 3rd
🗓️ 스터디 기간 : 12/23~12/29
## 자바 
### 1) 열거형, 에너테이션
<html>
<body>
## 열거형
<ul>
<li>
<p>여러 상수를 선언해야 할 때, 편리하게 선언할 수 있는 방법</p>
</li>
<li>
<p>일반적으로 상수를 선언할 때 다음과 같이 하는데,</p>
<p>상수가 많을때는 불필요하게 코드가 길어짐</p>
</li>
</ul>
<pre><code class="language-java">class card{
	static final int CLOVER = 0;
	static final int HEART= 1;
	static final int DIAMOND = 2;
	static final int SPADE = 3;

	static final int TWO= 0;
	static final int THREE = 1;
	static final int FOUR = 2;
	
	final int kind;
	final int num;
}
</code></pre>
<p>열거형을 사용하면 간단히 상수를 선언할 수 있음</p>
<pre><code class="language-java">class card {
	enum kind {CLOVER ,HEART, DIAMOND ,SPADE} // 열거형 kind를 정의
	enum value {TWO, THREE, FOUR} // 열거형 value를 정의

}
</code></pre>
<p><strong>열거형 정의</strong></p>
<ul>
<li>괄호{} 안에 이름을 나열하면 됨</li>
</ul>
<pre><code class="language-java">enum 열거형이름 {상수명1, 상수명2, ...}

ex)
enum Direction {EAST, SOUTH, WEST, MONTH}
</code></pre>
<p><strong>열거형 장점</strong></p>
<ul>
<li>열거체를 비교할 때 실제 값뿐만 아니라 타입까지도 체크함</li>
<li>열거체의 상숫값이 재정의되더라도 다시 컴파일할 필요가 없음</li>
</ul>
<p><strong>열거형의 조상 - java.lang.Enum</strong></p>

메서드 | 설명
-- | --
Class<E> getDeclaringClass() | 열거형의 Class 객체를 반환한다
String name() | 열거형 상수의 이름을 문자열로 반환한다
int ordinal() | 열거형 상수가 정의된 순서를 반환한다
T valueOf(Class<T> enumType, String name) | 지정된 열거형에서 name과 일치하는 순서를 반환한다


<p><strong>열거형에 멤버 추가</strong></p>
<ul>
<li>
<p>Enum클래스에 정의된 ordinal()이 열거형 상수가 정의된 순서를 반환하지만,</p>
<p>이 값을 열거형 상수의 값으로 사용하지 않는 것이 좋음</p>
<p>이유는 내부적인 용도로만 사용되기 위함</p>
</li>
<li>
<p>열거형 상수의 값이 불규칙적인 경우에는</p>
<p>다음과 같이 열거형 상수의 이름 옆에 원하는 값을 괄호와 적어주면 됨</p>
</li>
</ul>
<pre><code class="language-java">enum Direction {EAST(1), SOUTH(5), WEST(-1), NORTH(10) }
</code></pre>
<p>지정된 값을 저장할 수 있는 인스턴스 변수와 생성자를 새로 추가 해주어야 함</p>
<p><strong>열거형 상수를 모두 정의한 다음에 다른 멤버들을 추가!</strong></p>
<pre><code class="language-java">enum Direction {
	EAST(1), SOUTH(5), WEST(-1), NORTH(10);
	
	private final int value; // 끝에 ';' 추가 해야 함

	Direction(int value) { // 생성자 추가
		this.value = value; 
	}

	public int getValue() {
		return value;
	}
}
</code></pre>
<!-- notionvc: cbd81072-ba8c-4c90-b924-137ad0d4374c --><!--EndFragment-->
</body>
</html>

<html>
<body>
## 에너테이션
<ul>
<li>
<p>주석, 주해(본문의 뜻을 주를 달아 알기 쉽게 풀이하는 것), 메모 라는 뜻을 가짐</p>
</li>
<li>
<p>주석처럼 프로그래밍 언어에 영향을 미치지 않으면서도 다른 프로그램에게 유용한 정보를 제공 할 수 있다는 장점이 있음</p>
</li>
<li>
<p>자바를 개발한 사람들은 소스코드에 대한 문서를 따로 만들기보다 소스코드와 문서를 하나의 파일로 관리하는 것이 낫다고 생각</p>
</li>
<li>
<p>그래서 소스코드의 주석에 소스코드에 대한 정보를 저장하고,</p>
<p>소스코드의 주석으로부터 HTML문서를 생성해내는 프로그램을 만들어서 사용함</p>
</li>
</ul>
<p>ex)</p>
<p>작성한 소스드 중에서 특정 메서드만 테스트 하기를 원한다면</p>
<pre><code class="language-java">@Test // 이 메서드가 테스트 대상임을 테스트 프로그램에게 알림
public void method() {
	...
}
</code></pre>
<p>@Test 는 ‘메서드를 테스트 해야한다’ 라는 것을 테스트 프로그램에게 알리는 역할을 할 뿐,</p>
<p>메서드가 포함된 프로그램 자체에는 아무런 영향을 끼치지 않음</p>
<p>주석처럼 존재하지 않는 것과 다름 없다</p>
<p><strong>표준 애너테이션</strong></p>
<ul>
<li>소스 코드에 메타데이터를 추가하는 데 사용되는 특별한 형식의 주석</li>
<li>이러한 애너테이션들은 주로 컴파일러, 개발 도구, 프레임워크 등에게 특정 작업을 수행하도록 지시하기 위해 사용</li>
<li>Java 5부터 도입되었으며, 자바 언어와 관련된 여러 영역에서 사용되고 있음</li>
</ul>

애너테이션 | 설명
-- | --
@Override | 컴파일러에게 재정의 하는 메서드라는 것을 알린다.
@Deprecated | 앞으로 사용되지 않을 것을 권장하는 대상에게 붙인다.
@SuppressWarnings | 컴파일러의 특정 경고메세지가 나타나지 않게 해준다.
@SafeVarargs | 지네릭스 타입의 가변인자에 사용한다.(JDK1.7)
@FunctionalInterface | 함수형 인터페이스라는 것을 알린다.(JDK1.8)
@Native | native메서드에서 참조되는 상수 앞에 붙인다.(JDK1.8)
@Target* | 애너테이션이 적용 가능한 대상을 지정하는데 사용한다.
@Documented* | 애너테이션 정보가 @javadoc으로 작성된 문서에 포함되게 한다.
@Inherited* | 애너테이션이 하위 클래스에 상속되도록 한다.
@Retention* | 애너테이션이 유지되는 범위를 지정하는데 사용한다.
@Repeatable* | 애너테이션을 반복해서 적용할 수 있게 한다.(JDK1.8)


<p><strong>애너테이션 타입 정의</strong></p>
<pre><code class="language-java">@Interface 애너테이션 이름 {
		타입 요소이름(); // 애너테이션의 요소를 선언
					…
}
</code></pre>
<p><strong>애너테이션 요소의 규칙</strong></p>
<ul>
<li>요소의 타입은 기본형, String, enum, 애너테이션, Class만 허용됨</li>
<li>() 안에 매개변수를 선언할 수 없다</li>
<li>예외를 선언할 수 없다</li>
<li>요소를 타입 매개변수로 정의할 수 없다</li>
</ul>
<!-- notionvc: 0ffcfabf-81e4-4d82-bac6-79c602d9caa2 --><!--EndFragment-->
</body>
</html>

***

### 2) 지네릭스
**지네릭스(Generics)**

- 다양한 타입의 객체들을 다루는 메서드나 컬렉션 클래스에 컴파일 시의 타입 체크를 해주는 기능
- 객체의 타입을 컴파일 시에 체크하기 때문에 객체의 타입 안정성을 높이고 형변환의 번거로움이 줄어듬

```java
// Tv 객체만 저장할 수 있는 ArrayList 생성
ArrayList<Tv> tvList = new ArrayList<Tv>();

tvList.add(new Tv()); // Ok
tvList.add(new Audio()); // 컴파일 에러. Tv 외에 다른 타입은 저장 불가
```

**장점**

1. **타입 안정성을 제공**
2. **타입체크와 형변환을 생략할 수 있으므로 코드가 간결해짐**

**타입 안정성을 높인다는 뜻** 

**⇒ 의도하지 않은 타입의 객체를 저장하는 것을 막고,**

**저장된 객체를 꺼내올 때 원래의 타입과 다른 타입으로 형변환하여** 

**발생할 수 있는 오류를 줄여준다는 뜻**

**지네릭스 용어**

```java
class Box<T> {}

Box<T> : 지네릭 클래스. 'T의 Box' 또는 'T Box'라고 읽음
T      : 타입 변수 또는 타입 매개변수 (T는 타입 문자)
Box    : 원시 타입(raw type)
```

**제한된 지네릭 클래스**

Fruit 클래스의 자손들만 담을 수 있다는 제한이 더 추가된 예제

```java
class FruitBox<T extends Fruit> { // Fruit의 자손만 타입으로 지정가능
	ArrayList<T> list = new ArrayList<T>();
	...
}
```

**지네릭스 제약**

지네릭 클래스 Box 객체를 생성할 때, 객체별로 다른 타입을 지정하는 것이 적절

이유는 지네릭스는 인스턴스별로 다르게 동작하도록 만든 기능

```java
ex) 
Box<Apple> appleBox = new Box<Apple>(); // Apple 객체만 저장가능
Box<Grape> grapeBox = new Box<Grape>(); // Grape객체만 저장가능
```

**? 와일드카드:**

- 모든 타입을 나타냅니다. 주로 제네릭 메서드에서 다양한 타입의 매개변수를 받을 때 사용됩니다

```java
public void printList(List<?> list) {
	for (Object o : list) {
		System.out.println(o);
	}
}
```

List<?>는 어떤 종류의 리스트든 받을 수 있음

**? extends T 와일드카드:**

- T 타입이나 T의 하위 타입을 나타냅니다. 주로 읽기 작업(read-only)에서 사용됩니다.

```java
public double sum(List<? extends Number> numbers) {
	double total = 0.0;
	for (Number number : numbers) {
		total += number.doubleValue();
	}
	return total;
}
```

List<? extends Number>는 Number 타입 또는 그 하위 타입의 리스트를 받을 수 있음

**? super T 와일드카드:**

- T 타입이나 T의 상위 타입을 나타냅니다. 주로 쓰기 작업(write-only)에서 사용됩니다.

```java
public void addNumbers(List<? super Integer> list) {
	list.add(42);
	list.add(100);
}
```

List<? super Integer>는 Integer 타입 또는 Integer의 상위 타입의 리스트를 받을 수 있음

**와일드카드는 다형성을 증진시키고 유연성을 높이는 데 사용됨** 

**와일드카드를 사용할 때 주의해야 할 점은, 특정 타입을 알 수 없으므로 실제로는 읽거나 쓸 수 있는 메서드가 제한적**

***

3) 컬렉션 프레임워크 <br>
[컬렉션 프레임워크 정리.pdf](https://github.com/dkumylove/Team3Project/files/13765044/default.pdf)


***
 
**4)람다식**

- 메서드를 하나의 식으로 표현
- 메서드를 람다식으로 표현하면 메서드의 이름과 반환값이 없어지므로, ‘익명함수(anonymous function)’ 라고 부름
- 람다 표현식은 주로 함수형 프로그래밍을 지원하며,
코드를 더 간결하게 작성할 수 있도록 도와줌
- java8 부터 도입

**람다식 문법**

```java
//기존
반환타입 메서드이름 (매개변수 선언)  {
  ...
}

//람다식
(매개변수 선언) ->  {
  ...
}
```

- 반환값이 있는 메서드는 return 대신 식(expression)으로 대신할 수 있다.(연산 결과가 자동으로 반환값이 되고 ; 생략)
- 매개변수의 타입은 추론가능하면 생략 가능 (대부분 생략 가능)
- 두 매개변수 중 하나의 타입만 생략하는 것은 불가능
- 매개변수가 하나뿐이면 괄호() 생략 가능
- 중괄호{} 안의 문장이 하나일 때는 중괄호{} 생략 가능 (문장 끝에 ; 생략)
- 중괄호{} 안의 문장이 return문일경우 중괄호{} 생략 불가능

```java
메서드에서 이름과 반환타입을 제거하고 매개변수 선언부와 몸통{} 사이에 '->' 추가
//기존
int max(int a,int b) {
return a > b ? a : b;
}

//람다식
(int a,int b) -> {
return a > b ? a : b;
}

//return문 대신 expression 사용
(int a,int b) -> a > b ? a: b

//매개변수 타입 생략
(a, b) -> a > b ? a : b

//매개변수 1개일 경우 괄호 생략
a -> a*a     //OK
int a -> a*a //에러

//본문 문장 1개일 경우 중괄호 생략
(String name,int i) -> System.out.println(name+"="+i)
```

**함수형 인터페이스(Functional Interface)**

- 람다식을 다루기 위한 인터페이스를 함수형 인터페이스라고 함
- 함수형 인터페이스에는 오직 하나의 추상 메서드만 정의되어 있어야 함. 이유는 람다식과 인터페이스의 메서드가 1:1로 연결될 수 있도록 하기 때문
- 다만 구현체가 있는 static메서드와 default 메서드는 정의 할 수 있음

```java
@FunctionalInterface
interface MyFunction{
    void myMethod(); // 추상메서드
}

메서드의 매개변수가 MyFunction 타입이면, 이 메서드를 호출할 때 람다식을 참조하는 참조변수를 매개변수로 지정해야한다는 뜻

void aMethod(MyFunction f){ // 매개변수의 타입이 함수형 인터페이스
    f.myMethod(); // MyFunction에 정의된 메서드
}

MyFunction f = () -> System.out.println("myMethod()");
aMethod(f);

aMethod( () -> System.out.println("myMethod()" );

MyFunction myMethod() {
    MyFunction f = ()->{};
    return f;
}
```

java.util.function 패키지

- 대부분의 메서드는 타입이 비슷함
- 매개변수가 없거나 한 개, 두 개, 반환값이 없거나 한 개
- 제네릭 메서드로 정의하면 매개변수나 반환 타입이 달라도 문제가 되지 않음
- java.util.function 패키지에 일반적으로 자주 쓰는 형식의 메서드를 함수형 인터페이스로 미리 정의해둠
- 매번 함수형 인터페이스를 정의하기 보다는 가능하면 이 패키지의 인터페이스를 활용하는 것이 좋음

### java.util.function 패키지의 주효 함수형 인터페이스

| 함수형 인터페이스 | 메서드 | 설명 |
| --- | --- | --- |
| java.lang.Runnable | void() run() | 매개변수도 없고 반환값도 없음 |
| Supplier | T get() | 매개변수는 없고 반환값만 있음 |
| Consumer | void accept(T t) | Supplier와 반대로 매개변수만 있고, 반환값이 없음 |
| Function<T,R> | R apply(T t) | 일반적인 함수. 하나의 매개변수를 받아서 결과를 반환 |
| Predicate | boolean test(T t) | 조건식을 표현하는데 사용됨. 매개변수는 하나. 반환값은 boolean |

***

**5)스트림(Stream)**

- 데이터 소스를 추상화하고, 데이터를 다루는데 자주 사용되는 메서드를 정의해 놓음
    
    데이터를 추상화 하였다는 것은, 데이터 소스가 무엇이던 간에 같은 방식으로 다룰 수 있게 되었다는 것과 코드의 재사용성이 높아진다는 것을 의미
    
- 배열이나 컬렉션뿐만 아니라 파일에 저장된 데이터도 모두 같은 방식으로 다룰 수 있음

```java
// 기존
String[] strArr = {"aaa", "bbb", "ccc"};
List<String> strList = Arrays.asList(strArr);

// 스트림 생성
Stream<String> strStream1 = strList.stream(); // 스트림 생성
Stream<String> strStream2 = Arrays.stream(strArr); // 스트림 생성

// 스트림 출력
foreach=> 하나씩 꺼내서 출력
strStream1.sorted().forEach(System.out::println);
strStream2.sorted().forEach(System.out::println);
```

**스트림의 특징**

**스트림은 데이터 소스를 변경하지 않음**

- 스트림은 데이터 소스로부터 데이터를 읽기만 할 뿐, 데이터 소스를 변경하지 않음
- 필요하다면 정렬된 결과를 컬렉션이나 배열에 담아서 반환 가능

**스트림은 일회용**

- 한 번 사용하면 닫혀서 다시 사용할 수 없음
- 필요하다면 스트림을 다시 생성 해야함

**스트림은 작업을 내부 반복으로 처리함**

- 작업이 간결할 수 있는 이유가 ‘내부 반복’이다.
    
    내부반복은 반복문의 메서드를 내부에 숨겼다는 것을 의미
    
- foreach()는 스트림에 정의된 메서드 중의 하나로 매개변수에 대입된 람다식을 데이터 소스의 모든 요소에 적용

**지연된 연산**

- 스트림 연산에서 중요한 것은 최종 연산이 수행되기 전까지는 중간 연산이 수행되지 않는다는 것
- distinct()나 sort() 같은 중간연산을 호출해도 즉각적인 연산이 수행되지 않음
- 최종 연산이 수행되어야 비로소 스트림의 요소들이 중간연산을 거쳐 최종연산에서 소모됨

**병렬 스트림**

- 스트림으로 데이터 다룰 때의 장점 중 하나가 병렬 처리가 쉬움
- parallel() 메서드를 호출해서 병렬로 연산을 수행하도록 지시하면 됨

**1) 스트림 만들기**

- 스트림의 소스가 될 수 있는 대상은 배열, 컬렉션, 임의의 수 등 다양함

컬렉션

 배열

 특정 범위의 정수 

임의의 수 

람다식 - iterate(), generate()

빈 스트림

두 스트림의 연결

**2) 중간연산**

- 연산 결과가 스트림인 연산, 반복적으로 적용가능

| 중간 연산 | 설명 |
| --- | --- |
| Stream<T> distinct() | 중복을 제거 |
| Stream<T> filter(Predicate<T> predicate) | 조건에 안 맞는 요소 제외 |
| Stream<T> limit(long maxSize) | 스트림의 일부를 잘라낸다 |
| Stream<T> skip(long n) | 스트림의 일부를 건너뛴다 |
| Stream<T> peek(Consumer<T> action) | 스트림의 요소에 작업 수행 |
| Stream<T> sorted()Stream<T> sorted(Comparator<T> comparator) | 스트림의 요소를 정렬한다. |
| Stream<R> map(Function<T,R> mapper)DoubleStream mapToDouble(ToDoubleFunction<T> mapper)IntStream mapToInt(ToIntFunction<T> mapper)Stream<R> flatMap(Function<T, Stream<R>> mapper)DoubleStream flatMapToDouble(Function<T, DoubleStream> m)IntStream flatMapToInt(Function<T, IntStream> m)LongStream flatMapToLong(Function<T, LongStream> m) | 스트림의 요소를 변환한다 |

**3) 최종연산**

- 연산결과가 스트림이 아닌 연산, 한 번만 적용 가능(스트림의 요소를 소모)

| 최종 연산 | 설명 |
| --- | --- |
| void forEach(Consumer<? super T> action) | void forEachOrdered(Consumer<? super T> action) |
| long count()) | 스트림의 요소의 개수 반환 |
| Optional<T> max(Comparator<? super T> comparator)Optional<T> min(Comparator<? super T> comparator) | 스트림의 최대값/최소값을 반환 |
| Optional<T> findAny() // 아무거나 하나Optional<T> findFirst() // 첫 번째 요소 | 스트림의 요소를 하나 반환 |
| boolean allMatch(Predicate<T> p) // 모두 만족하는지boolean anyMatch(Predicate<T> p) // 하나라도 만족하는지boolean noneMatch(Predicate<T> p) // 모두 만족하지 않는지 | 주어진 조건을 모든 요소가 만족시키는지, 만족시키지 않는지 확인 |
| Object[] toArray()A[] toArray(IntFunction<A[]> generator) | 스트림의 모든 요소를 배열로 변환 |
| Optional<T> reduce(BinaryOperator<T> accumulator)T reduce(T identity, BinaryOperator<T> accumulator) | 스트림 요소를 하나씩 줄여가면서(리듀싱) 계산한다. |
| R collect(Collector<T,A,B> collector) | 스트림의 요소를 수집한다.주로 요소를 그룹화하거나 분할한 결과를 컬렉션에 담아 반환하는데 사용한다. |

**Optional<T>**

- Optional은 지네릭 클래스로 ‘T타입의 객체’를 감싸는 래퍼 클래스.

      그래서 Optional타입의 객체에는 모든 타입의 참조변수를 담을 수 있음

- **null 체크를 위한 if문이 없이도 NullPointerException이 발생하지 않기 때문에 간결하고 안전한 코드를 작성하는 것이 가능**

**Optional 객체 생성하기**

- of() 또는 ofNullable() 사용

```java
//참조변수의 값이 null일 가능성이 있으면 of()대신 ofNullable() 사용
Optional<String> optVal = Optional.of(null); //NullPointerException 발생
Optional<String> optVal = Optional.ofNullable(null);  // OK

//Optional<T> 타입의 참조변수를 기본값으로 초기화할 때 empty() 사용
//null로 초기화할 수 있지만 empty()로 초기화하는 것이 바람직
Optional<String> optVal =null;
Optional<String> optVal = Optional.empty();  // 빈 객체로 초기화
```

**Optional 객체 값 가져오기**

- get(), orElse() 사용

```java
Optional<String> optVal = Optional.of("abc");
String str1 = optVal.get();   // optVal에 저장된 값을 반환. null이면 예외발생
String str2 = optVal.orElse("");  // optVal에 저장된 값이 null이면 ""를 반환
String str3 = optVal.orElseGet(String::new);  // null을 대체할 값을 반환하는 람다식 지정
String str4 = optVal.orElseThrow(NullPointerException::new);  // null일 때 지정된 예외를 발생
```

***


6) ## 입출력(IO)
- 컴퓨터 내부 또는 외부의 장치와 프로그램간의 데이터를 주고 받는 것
- 기본적으로 Java I/O는 스트림을 기반으로 작동하며,
입력 스트림과 출력 스트림이라는 두 가지 주요 추상 클래스를 사용

**스트림(Stream)**

- 데이터를 운반하는데 사용되는 연결 통로
- 어느 한쪽에서 다른 쪽으로 데이터를 전달하려면, 두 대상을 연결하고 데이터를 전송할 수 있는 무언가가 필요한데 이것을 스트림이라고 함

**바이트 기반 스트림 - InputStream, OutputStream**

**입력 스트림(InputStream):**

- InputStream 클래스를 기반으로 하는 서브클래스들은
바이트 단위로 데이터를 읽어오는 데 사용됨
- FileInputStream, ByteArrayInputStream이 있음

**출력 스트림(OutputStream):**

- OutputStream 클래스를 기반으로 하는 서브클래스들은
바이트 단위로 데이터를 쓰는 데 사용됩니다.
- FileOutputStream, ByteArrayOutputStream 등이 있음

| 입력스트림 | 출력스트림 | 입출력 대상의 종류 |
| --- | --- | --- |
| FileInputStream | FileOutputStream | 파일 |
| ByteArrayInputStream | ByteArrayOutputStream | 메모리(byte배열) |
| PipedInputStream | PipedOutputStream | 프로세스(프로세스간의 통신) |
| AudioInputStream | AudioOutputStream | 오디오장치 |

### InputStream과 OutputStream에 정의된 읽기와 쓰기를 수행하는 메서드

| InputStream | OutputStream |
| --- | --- |
| abstract int read() | abstract void write(int b) |
| int read(byte[] b) | void write(byte[] b) |
| int read(byte[] b, int off, int len) | void write(byte[] b, int off, int len) |

**보조스트림**

- 스트림의 기능을 보안하기 위한 보조 스트림이 제공 됨
- 실제 데이터를 주고받는 스트림이 아니기 때문에 데이터를 입출력할 수 있는 기능은 없지만, 스트림의 기능을 향상 시키거나 새로운 기능을 추가할 수 있음
- 스트림을 먼저 생성한 다음에 보조 스트림을 생성할 수 있음
- 스트림을 이용해 작업을 한 후에는 close()를 호출해 반드시 닫아줘야 함

**보조스트림의 종류**

| 입력 | 출력 | 설명 |
| --- | --- | --- |
| FilterInputStream | FilterOutputStream | 필터를 이용한 입출력 처리 |
| BufferedInputStream | BufferedOutputStream | 버퍼를 이용한 입출력 성능향상 |
| DataInputStream | DataOutputStream | int, float와 같은 기본형 단위(primitive type)로 데이터를 처리하는 기능 |
| SequenceInputStream | 없음 | 두 개의 스트림을 하나로 연결 |
| LineNumberInputStream | 없음 | 읽어 온 데이터의 라인 번호를 카운트(JDK1.1부터 LineNumberReader로 대체) |
| ObjectInputStream | ObjectOutputStream | 데이터를 객체단위로 읽고 쓰는데 사용주로 파일을 이용하여 객체 직렬화와 관련있음 |
| 없음 | PrintStream | 버퍼를 이용하여 추가적인 print관련 기능(print, printf, println메서드) 제공 |
| PushbackInputStream | 없음 | 버퍼를 이용해서 읽어 온 데이터를 다시 되돌리는 기능 |

**문자 기반 스트림 - Reader, Writer**

- 바이트 기반은 입출력의 단위가 1byte라는 뜻이며, 2byte인 문자를 처리하는데 어려움이 있다. 이 점을 보완하기 위해 문자기반의 스트림이 제공됨
- 문자데이터를 입출력할 때는 바이트기반 스트림대신 문자기반 스트림을 사용
- inputStream → Reader
- OutputStream -> Writer

### 바이트기반 스트림과 문자기반 스트림의 비교

- StringBufferInputStream, StringBufferOutputStream은 StringReader, StringWriter로 대체되어 더 이상 사용되지 않음

| 바이트기반 스트림 | 문자기반 스트림 |
| --- | --- |
| FileInputStreamFileOutputStream | FileReaderFileWriter |
| ByteArrayInputStreamByteArrayOutputStream | CharArrayReaderCharArrayWriter |
| PipedInputStreamPipedOutputStream | PipedReaderPipedWriter |
| StringBufferInputStream(deprecated)StringBufferOutputStream(deprecated) | StringReaderStringWriter |

### 바이트 기반 스트림과 문자기반 스트림의 읽고 쓰는 메서드

| InputStream | Reader |
| --- | --- |
| abstract int read()int read(byte[] b)int read(byte[] b, int off, int len | int read()int read(char[] cbuf)abstract int read(char[] cbuf, int off, int len) |

| OutputStream | Writer |
| --- | --- |
| abstract void write(int b)void write(byte[] b)void write(byte[] b, int off, int len | void write(int c)void write(char[] cbuf)abstract void write(char[] cbuf, int off, int len)void write(String str)void write(String str, int off, int len) |

**바이트 기반 스트림**

**InputStream과 OutputStream**

### InputStream 메서드

| 메서드명 | 설명 |
| --- | --- |
| int available() | 스트림으로 부터 읽어 올 수 있는 데이터의 크기를 반환한다. |
| void close() | 스트림을 닫음으로써 사용하고 있던 자원을 반환한다. |
| void mark(int readlimit) | 현재위치를 표시해 놓는다. 후에 reset()에 의해서 표시해 놓은 위치로 다시 돌아갈 수 있다. readlimit은 되돌아갈 수 있는 byte의 수이다. |
| boolean markSupported() | mark()와 resest()을 지원하는지를 알려준다.mark()와 reset()기능을 지원하는 것은 선택적이므로 mark()와 reset()을 사용하기 전에 markSupported()를 호출해서 지원여부를 확인해야 한다. |
| abstract int read() | 1 byte를 읽어 온다(0~255사이의 값). 더 이상 읽어올 데이터가 없으면 -1을 반환한다. abstract메서드라서 InputStream의 하위클래스들은 자신의 상황에 알맞게 구현해야 한다. |
| int read(byte[] b) | 배열 b의 크기만큼 읽어서 배열을 채우고 읽어 온 데이터의 수를 반환한다. 반환하는 값은 항상 배열의 크기보다 작거나 같다. |
| int read(byte[] b, int off, int len) | 최대 len개의 byte를 읽어서, 배열 b의 지정된 위치(off)부터 저장한다. 실제로 읽어 올 수 있는 데이터가 len개보다 적을 수 있다. |
| void reset() | 스트림에서의 위치를 마지막으로 mark()이 호출되었던 위치로 되돌린다. |
| long skip(long n) | 스트림에서 주어진 길이(n)만큼을 건너뛴다. |

### OutputStream 메서드

| 메서드명 | 설명 |
| --- | --- |
| void close() | 입력소스를 닫음으로써 사용하고 있던 자원을 반환한다. |
| void flush() | 스트림의 버퍼에 있는 모든 내용을 출력소스에 쓴다. |
| abstract void write(int b) | 주어진 값을 출력소스에 쓴다. |
| void write(byte[] b) | 주어진 배열 b에 저장된 모든 내용을 출력소스에 쓴다 |
| void write(byte[] b, int off, int len) | 주어진 배열 b에 저장된 내용 중에서 off번째 부터 len개 만큼을 읽어서 출력소스에 쓴다. |

### FileInputStream과 FileOutputStream

- FileInputStream/FileOutputStream은 파일에 입출력을 하기 위한 스트림
- 실제 프로그래밍에서 많이 사용되는 스트림

### FileInputStream과 FileOutputStream의 생성자

| 생성자 | 설명 |
| --- | --- |
| FileInputStream(String name) | 지정한 파일이름(name)을 가진 실제 파일과 연결된 FileInputStream을 생성한다. |
| FileInputStream(File file) | 파일의 이름이 String이 아닌 File인스턴스로 지정해주어야 한다는 점을 제외하고 FileInputStream(String name)과 같다. |
| FileInputStream(FileDescriptor fdObj) | 파일 디스크립터(fdObj)로 FileInputStream을 생성한다. |
| FileOutputStream(String name) | 지정된 파일이름(name)을 가진 실제 파일과의 연결된 FileOutputStream을 생성한다. |
| FileOutputStream(String name, boolean append) | 지정된 파일이름(name)을 가진 실제 파일과 연결된 FileOutputStream을 생성한다. 두번째 인자인 append를 true로 하면 출력 시 기존의 파일내용의 마지막에 덧붙인다.false면 기존의 파일내용을 덮어쓰게 된다. |
| FileOutputStream(File file) | 파일의 이름을 String이 아닌 File인스턴스로 지정해주어야 하는 점을 제외하고 FileOutputStream(String name)과 같다. |
| FileOutputStream(File file, boolean append) | 파일의 이름을 String이 아닌 File인스턴스로 지정해주어야 하는 점을 제외하고 FileOutputStream(String name, boolean append)과 같다. |
| FileOutputStream(FileDescriptor fdObj) | 파일 디스크립터(fdObj)로 FileOutputStream을 생성한다. |

### BufferedInputStream과 BufferedOutputStream

- BufferedInputStream/BufferedOutputStream은 스트림의 입출력 효율을 높이기 위해 버퍼를 사용하는 보조스트림이다.
- 한 바이트씩 입출력하는 것 보다는 버퍼(바이트배열)를 이용해서 한 번에 여러 바이트를 입출력하는 것이 빠르기 때문에 대부분의 입출력 작업에 사용된다.

### BufferedInputStream의 생성자

| 생성자 | 설명 |
| --- | --- |
| BufferedInputStream(InputStream in, int size) | 주어진 InputStream인스턴스를 입력소스(input source)로 하여 지정된 크게(byte단위)의 버퍼를 갖는 BufferedInputStream인스턴스를 생성한다. |
| BufferedInputStream(InputStream in) | 주어진 InputStream인스턴스를 입력소스(input source)로 하여 버퍼의 크기를 지정해주지 않으므로 기본적으로 8192byte 크기의 버퍼를 갖게 된다. |

### BufferedOutputStream의 생성자와 메서드

| 메서드/생성자 | 설명 |
| --- | --- |
| BufferedOutputStream(OutputStream out, int size) | 주어진 OutputStream인스턴스를 출력소스(output source)로 하여 지정된 크기(단위byte)의 버퍼를 갖는 BufferedOutputStream인스턴스를 생성한다. |
| BufferedOutputStream(OutputStream out) | 주어진 OutputStream인스턴스를 출력소스(output source)로 하여 버퍼의 크기를 지정해주지 않으므로 기본적으로 8192byte크기와 버퍼를 갖게된다. |
| flush() | 버퍼의 모든 내용을 출력소스에 출력한 다음, 버퍼를 비운다. |
| close() | flush()를 호출해서 버퍼의 모든 내용을 출력소스에 출력하고, BufferedOutputStream인스턴스가 사용하던 모든 자원을 반환한다. |
- 버퍼가 가득 찼을 때만 출력소스에 출력을 하기 때문에, 마지막 출력부분이 출력소스에 쓰이지 못하고 BufferedOutputStream의 버퍼에 남아있는 채로 프로그램이 종료될 수 있다는 점을 주의해야 함
- 그래서 프로그램에서 모든 출력작업을 마친 후 BufferedOutputStream에 close()나 flush()를 호출해서 마지막에 버퍼에 있는 모든 내용이 출력소스에 출력되도록 해함

**문자기반 스트림**

- 문자 데이터를 다루는데 사용된 다는 것을 제외하고는 바이트기반 스트림과 문자기반 스트림의 사용방법은 거의 같다
- Reader/Writer 메서드에서 byte 배열 대신 char배열을 사용하는 것 외에는 InputStream, OutputStream의 메서드와 다르지 않음

### Reader의 메서드

| 메서드 | 설명 |
| --- | --- |
| abstract void close() | 입력스트림을 닫음으로써 사용하고 있던 자원을 반환한다. |
| void mark(int readlimit) | 현재위치를 표시해놓는다. 후에 reset()에 의해서 표시해 놓은 위치로 다시 돌아갈 수 있다. |
| boolean markSupported() | mark()와 reset()을 지원하는 지를 알려 준다. |
| int read() | 입력소스로부터 하나의 문자를 읽어 온다. char의 범위인 0~65535범위의 정수를 반환하며, 입력스트림의 마지막 데이터에 도달하면 -1을 반환한다. |
| int read(char[] c) | 입력소스로부터 매개변수로 주어진 배열 C의 크기만큼 읽어서 배열 c에 저장한다. 읽어온 데이터의 개수 또는 -1을 반환한다. |
| abstract int read(char[] c, int off, int len) | 입력소스로부터 최대 len개의 문자를 읽어서, 배열 c의 지정된 위치(off)부터 읽은 만큼 저장한다. 읽어 온 데이터의 개수 또는 -1을 반환한다. |
| int read(CharBuffer target) | 입력소스로 부터 읽어서 문자버퍼(target)에 저장한다. |
| boolean ready() | 입력소스로 부터 데이터를 읽을 준비가 되어있는지 알려 준다. |
| void reset() | 입력소스에서 위치를 마지막으로 mark()가 호출되었던 위치로 되돌린다. |
| long skip(long n) | 현재 위치에서 주어진 문자 수(n)만큼 건너뛴다. |

### Writer의 메서드

| 메서드 | 설명 |
| --- | --- |
| Writer append(char c) | 지정된 문자를 출력소스에 출력한다. |
| Writer append(CharSequence c) | 지정된 문자열(CharSequence)를 출력소스에 출력한다. |
| Writer append(CharSequence c, int start, int end) | 지정된 문자열(CharSequence)의 일부를 출력소스에 출력(CharBuffer, String, StringBuffer가 CharSequence를 구현) |
| abstract void close() | 출력스트림을 닫음으로써 사용하고 있던 자원을 반환한다. |
| abstract void flush() | 스트림의 버퍼에 있는 모든 내용을 출력소스에 쓴다(버퍼에 있는 스트림에만 해당 됨) |
| void write(int b) | 주어진 값을 출력소스에 쓴다. |
| void write(char[] c) | 주어진 배열 c에 저장된 모든 내용을 출력소스에 쓴다. |
| abstract void write(char[] c, int off, int len) | 주어진 배열 c에 저장된 내용 중에서 off번째부터 len길이만큼만 출력소스에 쓴다. |
| void write(String str) | 주어진 문자열(str)을 출력소스에 쓴다. |
| void write(String str, int off, int len) | 주어진 문자열(str)의 일부를 출력소스에 쓴다.(off번째 문자부터 len개 만큼의 문자열) |

### File

자바에서는 File클래스를 통해서 파일과 디렉토리를 다룰 수 있도록 하고 있다.(File인스턴스는 파일 일 수도 있고 디렉토리일 수도 있다.)

### File의 생성자와 경로와 관련된 메서드

| 생성자/메서드 | 설명 |
| --- | --- |
| File(String fileName) | 주어진 문자열(fileName)을 이름으로 갖는 파일을 위한 File인스턴스를 생성한다. 파일 뿐만 아니라 디렉토리도 같은 방법으로 다룬다.여기서 fileName은 주로 경로(path)를 포함해서 지정해주지만, 파일 이름만 사용해도 되는 데 이 경우 프로그램이 실행되는 위치가 경로(path)로 간주된다. |
| File(String pathName, String fileName)File(File pathName, String fileName) | 파일의 경로와 이름을 따로 분리해서 지정할 수 있도록 한 생성자. 이 중 두 번째 것은 경로를 문자열이 아닌 File인스턴스인 경우를 위해서 제공된 것이다. |
| File(URI uri) | 지정된 uri로 파일을 생성 |
| String getName() | 파일이름을 String으로 반환 |
| String getPath() | 파일의 경로(path)를 String으로 반환 |
| String getAbsolutePath()File getAbsoluteFile() | 파일의 상위 디렉토리를 String으로 반환파일의 상위 디렉토리를 File로 반환 |
| String getCanonicalPath()File getCanonicalFile() | 파일의 정규경로를 String으로 반환파일의 정규경로를 File로 반환 |
|  |  |

## 직렬화(Serialization)

객체를 컴퓨터에 저장했다가 다음에 다시 꺼내 쓸 수는 없을지, 네트웍을 통해 컴퓨터간에 서로 객체를 주고받을 수는 없는지 고민해 본적이 있을 것이다. 이러한 일을 가능하게 해주는 것이 직렬화(Serialization)이다.

### 직렬화란?

- 직렬화란 객체를 데이터 스트림으로 만드는 것을 뜻한다.
- 객체에 저장된 데이터를 스트림에 쓰기(write)위해 연속적인(serial) 데이터로 변환하는 것을 말한다.
- 반대로 스트림으로부터 데이터를 읽어서 객체를 만드는 것을 역직렬화(deserialization)라고 한다.

![https://raw.githubusercontent.com/yonggyo1125/curriculum300H/main/1.JAVA(84%EC%8B%9C%EA%B0%84)/20~21%EC%9D%BC%EC%B0%A8(6h)%20-%20%EC%9E%85%EC%B6%9C%EB%A0%A5(IO)/images/%EA%B0%9D%EC%B2%B4%EC%9D%98_%EC%A7%81%EB%A0%AC%ED%99%94_%EC%97%AD%EC%A7%81%EB%A0%AC%ED%99%94.png](https://raw.githubusercontent.com/yonggyo1125/curriculum300H/main/1.JAVA(84%EC%8B%9C%EA%B0%84)/20~21%EC%9D%BC%EC%B0%A8(6h)%20-%20%EC%9E%85%EC%B6%9C%EB%A0%A5(IO)/images/%EA%B0%9D%EC%B2%B4%EC%9D%98_%EC%A7%81%EB%A0%AC%ED%99%94_%EC%97%AD%EC%A7%81%EB%A0%AC%ED%99%94.png)

- 객체는 클래스에 정의된 인스턴스변수의 집합이다. 객체에는 클래스변수나 메서드가 포함되지 않는다. 객체는 오직 인스턴스변수들로만 구성되어 있다.
- 그래서 객체를 저장한다는 것은 객체의 모든 인스턴스변수의 값을 저장한다는 것과 같은 의미이다.
- 어떤 객체를 저장하고자 한다면, 현재 객체의 모든 인스턴스변수의 값을 저장하기만 하면 된다.
- 저장했던 객체를 다시 생성하려면 , 객체를 생성한 후에 저장했던 값을 읽어서 생성한 객체의 인스턴스변수에 저장하면 되는 것이다.

![https://raw.githubusercontent.com/yonggyo1125/curriculum300H/main/1.JAVA(84%EC%8B%9C%EA%B0%84)/20~21%EC%9D%BC%EC%B0%A8(6h)%20-%20%EC%9E%85%EC%B6%9C%EB%A0%A5(IO)/images/%ED%81%B4%EB%9E%98%EC%8A%A4%EC%9D%98_%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4.png](https://raw.githubusercontent.com/yonggyo1125/curriculum300H/main/1.JAVA(84%EC%8B%9C%EA%B0%84)/20~21%EC%9D%BC%EC%B0%A8(6h)%20-%20%EC%9E%85%EC%B6%9C%EB%A0%A5(IO)/images/%ED%81%B4%EB%9E%98%EC%8A%A4%EC%9D%98_%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4.png)


