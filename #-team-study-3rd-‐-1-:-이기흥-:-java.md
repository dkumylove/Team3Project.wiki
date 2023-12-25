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


4) 람다식 


