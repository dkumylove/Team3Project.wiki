# team study 3rd
🗓️ 스터디 기간 : 12/23~12/29

---
## 자바
### 1) 열거형, 애너테이션
#### 열거형(enums)
- 상수만을 위한 클래스 
- 값뿐만 아니라 타입까지 체크하여 타입에 안전
- 상수의 값이 바뀌면 해당 상수를 참조하는 모든 소스를 다시 컴파일 해야 한다. 그러나 열거형 상수를 사용하면, 기존의 소스를 다시 컴파일하지 않아도 된다.
- JDK5
<br>

- 열거형 정의와 사용
   - 정적 상수(public static final)
   - 클래스의 static 변수를 참조하는 것과 동일
   - 열거형 상수간의 비교에는 '=='를 사용할 수 있다.(상수의 주소를 비교하므로)
   - '<', '>'와 같은 비교연산자는 사용할 수 없고 compareTo()는 사용가능
   - switch문 조건식에도 열거형을 사용할 수 있다.
   - 주의할 점은 case문에 열거형의 이름은 적지 않고 상수의 이름만 적어야 한다.

```java
enum 클래스명 {
   상수, 상수, ....
}
```

- 모든 열거형의 상위 클래스 - java.lang.Enum
   - values()는 열거형의 모든 상수를 배열에 담아서 반환한다.
   - 이 메서드는 모든 열거형이 가지고 있는 것으로 컴파일러가 자동으로 추가해 준다.
   - ordinal()은 모든 열거형의 상위 클래스인 java.lang.Enum 클래스에 정의된 것으로 열거형 상수가 정의된 순서(0부터 시작)를 정수로 반환한다

```java
public abstract Transportation extends java.lang.Enum {
   public static final Transportation BUS ....
   public static final Transportation SUBWAY ...
   public static final Transportation TAXI

   private Transportation() {}
}
```

- Enum 클래스에 정의된 메서드
   - int ordinal() : 상수가 정의된 위치 번호(0부터 시작)
   - String name() : 상수명을 문자열로 변경 / toString()
   - static valueOf : 변환 메서드 (문자열 -> Enum 상수)
   - 컴파일러가 자동으로 추가해주는 메서드 
      - valueOf : 변환 메서드 (문자열 -> Enum 상수 )

메서드 | 설명
-- | --
Class<E> getDeclaringClass() | 열거형의 Class 객체를 반환한다.
String name() | 열거형 상수의 이름을 문자열로 반환한다.
int ordinal() | 열거형 상수가 정의된 순서를 반환한다.(0부터 시작)
T valueOf(Class<T> enumType, String name) | 지정된 열거형에서 name값과 일치하는 열거형 상수를 반환한다.

<br>

- 열거형에 멤버 추가하기
   - Enum클래스에 정의된 ordinal()이 열거형 상수가 정의된 순서를 반환
   - 이 값을 열거형 상수의 값으로 사용하지 않는 것이 좋다. 
   - 이 값은 내부적인 용도로만 사용되기 위한 것
   - 지정된 값을 값을 저장할 수 있는 인스턴스 변수와 생성자를 새로 추가해 주어야 한다.
   - 주의할 점
   - 열거형 상수를 모두 정의한 다음에 다른 멤버들을 추가해야 한다.
   - 열거형 상수의 마지막에 ';'를 추가해야 한다.
   - 열거형 생성자는 외부에서 호출이 불가
   - 열거형의 생성자는 제어자가 묵시적으로 private
   - 열거형 상수에 여러값을 지정할 수 있다. 다만 그에 맞게 인스턴스 변수와 생성자 등을 추가해야 한다.​
<br>

- 열거형에 추상메서드 추가하기
   - 열거형에 추상 메서드를 선언하면 각 열거형 상수가 이 추상 메서드를 반드시 구현해야 한다.
   - 추상클래스나 인터페이스를 가지고 추상 메서드를 구현함으로써 익명 클래스를 작성하는 것과 유사하다
<br>

#### 애너테이션(annotation)
- 주석, 주해, 설명, 메모
- 정보 전달
- 프로그램의 소스코드 안에 다른 프로그램을 위한 정보를 미리 약속된 형식으로 포함시킨 것
- 애너테이션은 주석(comment)처럼 프로그래밍 언어에 영향을 미치지 않으면서도 다른 프로그램에게 유용한 정보를 제공할 수 있다는 장점이 있다.

```java
@interface 애노테이션명 {
}
```

- 표준 애너테이션 
   - JDK에 정의되어 있는 기본 애너테이션
   - 컴파일러에게 유용한 정보를 제공
   - 메서드 앞에만 붙일 수 있는 에너테이션
   - 상위클래스의 메서드를 재정의 하는 것이라는 걸 컴파일러에게 알려주는 역할을 한다.
   - 재정의할 떄 메서드 앞에 '@Override'라고 애너테이션을 붙이면, 컴파일러가 같은 이름의 메서드가 상위 클래스에 있는지 확인하고 없으면 에러메세지를 출력한다.
   - 재정의할 때 메서드 앞에 '@Override'를 붙이는 것이 필수는 아니지만 알아내기 어려운 실수를 미연에 방지해 주므로 붙이는 것이 좋다.


애너테이션 | 설명
-- | --
@Override | 컴파일러에게 재정의 하는 메서드라는 것을 알린다.
@Deprecated | 앞으로 사용되지 않을 것을 권장하는 대상에게 붙인다.
@SuppressWarnings | 컴파일러의 특정 경고메세지가 나타나지 않게 해준다.
@SuppressWarnings | 1) deprecation    : "@Deprecated"가 붙은 대상을 사용해서 발생하는 경고를 억제
@SuppressWarnings | 2) unchecked    : 지네릭스로 타입을 지정하지 않았을 때 발생하는 경고를 억제
@SuppressWarnings | 3) rawtypes     : 지네릭스를 사용하지 않아서 발생하는 경고를 억제
@SuppressWarnings | 4) varargs    : 가변인자의 타입이 제네릭 타입일 때 발생하는 경고를 억제
@SafeVarargs | 지네릭스 타입의 가변인자에 사용한다.(JDK1.7)
@FunctionalInterface | 함수형 인터페이스라는 것을 알린다.(JDK1.8)
@Native | native메서드에서 참조되는 상수 앞에 붙인다.(JDK1.8)
@Target* | 애너테이션이 적용 가능한 대상을 지정하는데 사용한다.
@Documented* | 애너테이션 정보가 @javadoc으로 작성된 문서에 포함되게 한다.
@Inherited* | 애너테이션이 하위 클래스에 상속되도록 한다.
@Retention* | 애너테이션이 유지되는 범위를 지정하는데 사용한다.
@Repeatable* | 애너테이션을 반복해서 적용할 수 있게 한다.(JDK1.8)
<br>

- 메타 애너테이션 
   - 애너테이션을 위한 애너테이션
   - 애너테이션을 붙이는 애너테이션으로 애너테이션을 정의할 때 애너테이션의 적용대상(target)이나 유지기간(retention)등을 지정하는데 사용
      - @Retention : 애너테이션 소스 유지 정책 (RetentionPolicy) 정보전달 시점
         - .SOURCE : 자바 코드에는 존재(java) → 컴파일 이후에 제거 → 컴파일 시에 정보가 전달(컴파일러에게 전달)
         - .CLASS : 자바 코드에도 존재(java), 클래스 파일에도 존재(class) → 기본값, 정보 전달 X
         - .RUNTIME : 자바 코드에도 존재(java), 클래스 파일에도 존재(class) → 실행 중에 정보가 전달
      - @Target
         - 애너테이션이 적용 가능한 대상을 지정하는데 사용
         - @target"으로 지정할 수 있는 애너테이션 적용대상의 종류
   - 메타 애너테이션은 "java.lang.annotation" 패키지에 포함되어 있다.
<br>

- 사용자 정의 애노테이션

```java
interface 애노테이션명 extends java.lang.annoation.Annotation {
}
```

- 애너테이션 타입 정의하기
   - 애너테이션 내에 선언된 메서드를 '애너테이션의 요소(element)'라고 한다.
   - 애너테이션에도 인터페이스처엄 상수를 정의할 수 있지만 디폴트 메서드는 정의할 수 없다.
   - 반환값이 있고 매개변수는 없는 추상 메서드의 형태를 가지며, 상속을 통해 구현하지 않아도 된다.
   - 애너테이션의 각 요소는 기본값을 가질 수 있으며, 기본값이 있는 요소는 애너테이션을 적용할 때 값을 지정하지 않으면 기본값이 사용된다.
<br>

- 애너테이션 요소의 규칙
   - 애너테이션 요소를 선언할때 반드시 지켜야 하는 규칙
   - 요소의 타입은 기본형, String, enum, 애너테이션, Class만 허용된다.
   - ()안에 매개변수를 선언할 수 없다.
   - 예외를 선언할 수 없다.
   - 요소를 타입 매개변수로 정의할 수 없다.

---

### 2) 지네릭스
#### 지네릭스
- 다양한 타입의 객체들을 다루는 메서드나 컬렉션 클래스에 컴파일시의 타입체크(compile-time type check)를 해주는 기능
- 객체의 타입을 컴파일 시에 체크하기 때문에 객체의 1)타입 안정성을 높이고 2)형변환의 번거로움이 줄어든다
- 다룰 객체의 타입을 미리 명시해줌으로써 번거로운 형변환을 줄여준다.

> ※참고※ <br>
> 다양한 자료형을 수용 → Object 클래스 사용 <br>
> 단점 1) 타입 안정성 X, 2) 형변환의 번거로움 <br>

- 지네릭 클래스의 선언
   - Box에서 T를 '타입 변수(type variable)'라 하며 Type의 첫 글자에서 따온 것
   - 타입 변수는 다른 것을 사용해도 되며, 의미 적으로 E(Element), K(Key), V(Value)등을 관례적으로 많이 사용
      - ex) ArrayList의 경우 타입 변수 E는 Element(요소)의 첫글자를 따서 사용
      - ex) Map<K,V>에서 K는 Key(키)를 의미하고, V는 Value(값)을 의미한다.
   - 기호의 종류만 다를 뿐 임의의 참조형 타입을 의미한다는 것은 모두 같다.
   - 지네릭스 클래스가 된 Box 클래스의 객체를 생성할 때는 다음과 같이 참조변수와 생성자에 T 대신에 사용될 실제 타입을 지정해주어야 한다.

```java
class Box {
	Object item;
	void setItem(Object item) { 
		this.item = item; 
	}
	
	Object getItem() { 
		return item;
	}
}

class Box<T> { // 지네릭 타입 T를 선언
	T item;
	
	void setItem(T item) { 
		this.item = item; 
	}
	
	T getItem() {
		return item;
	}
}
```
<br>

- 지네릭스의 용어
   - class Box<T> { .... }
      - Box<T> : 지네릭 클래스, 'T의 Box' 또는 'T Box'라고 읽는다.
      - T : 타입 변수 또는 타입 매개변수.(T는 타입문자)
      - Box : 원시 타입(raw type)
   - Box<String> b = new Box<String>();
      - 타입 매개변수에 타입을 지정하는 것을 지네릭타입 호출이라 함
      - 지정된 타입 'String'을 매개변수화된 타입(parameterized type) 또는 대입된 타입이라고 함
      - 컴파일 후에는 Box과 Box는 이들의 '원시타입'인 Box로 바뀐다.(즉, 지네릭 타입이 제거된다)​
   - 타입매개변수는 컴파일시제거 → Object → 객체가 생성될때 타입 매개변수의 자료형으로 형변환 (타입은 객체 생성시 결정)
<br>

- 지네릭스의 제한
   - 1) 타입 매개변수와 동일한 자료형
   - 2) static멤버에 타입 변수 T를 사용할 수 없다.
      - static 멤버 변수에는 타입 매개변수 사용 불가 
      - 처음부터 자료형이 명시 되어야 공간을 할당 
   - 3) 지네릭 타입의 배열을 생성하는 것도 허용하지 않는다.
      - new 연산자 : 배열 공간 생성 : 명확한 자료형을 알아야 공간을 계산 
<br>

- 지네릭스 클래스의 객체 생성과 사용
   - 참조변수와 생성자에 대입된 타입(매개변수화된 타입)이 일치해야 한다. 일치하지 않으면 에러가 발생
   - 두 지네릭 클래스의 타입이 상속관계에 있고, 대입된 타입이 같을 때는 가능
   - 추정이 가능한 경우 타입을 생략할 수 있다.
   - 타입 매개변수가 상위 클래스인 배열 또는 컬렉션 프레임워크에서는 하위 클래스를 추가할 수 있다(다형성)​
<br>

- 제한된 지네릭 클래스
   - 타입 문자로 사용할 타입을 명시하면 한 종류의 타입만 저장할 수 있도록 제한할 수 있지만, 여전히 모든 종류의 타입을 지정할 수 있는 것에는 변함이 없다. 
   - 타입 매개변수 T에 지정할 수 있는 타입의 종류를 제한할 수 있는 방법이 있다.
      - extends 를 사용하면, 특정 타입의 하위클래스만 대입할 수 있게 제한 할 수 있다
      - 만약 클래스가 아니라 인터페이스를 구현해야 한다는 제약이 필요하다면, 이때에도 extends를 사용한다.
      - 클래스 Fruit의 하위 클래스이면서 Eatable 인터페이스도 구현해야 한다면 아래와 같이 **&**기호로 연결한다.
      - <T extends 타입> -> T 는 타입의 하위 클래스 
      - <T extends 타입1 & 타입2> -> T는 타입1의 하위 클래스 이고 타입2 인터페이스의 구현 클래스 ​
<br>

- 와일드 카드
   - 기호 **?**로 표현하는데, 와일드 카드는 어떠한 타입도 될 수 있다.
   - **?**만으로는 Object타입과 다를 게 없으므로, 다음과 같이 'extends'와 'super'로 상한(upper bound)와 하한(lower bound)를 제한할 수 있다.
      - <?> : <? extends Object>
      - <? extends 타입> -> T는 타입의 하위 클래스 : 타입으로 상한 제한 
      - <? super 타입> -> T는 타입의 상위 클래스 : 타입으로 하한 제한

​
- 지네릭스 메서드
   - 메서드의 선언부에 지네릭 타입이 선언된 메서드를 지네릭 메서드
   - 선언 위치는 반환 타입 바로 앞이다.
   - 지네릭 클래스에 정의된 타입 매개변수와 지네릭 메서드에 정의된 타입 매개변수는 전혀 별개의 것이다. 같은 타입 문자 T를 사용해도 같은 것이 아니다.
   - static 멤버에는 타입 매개변수를 사용할 수 없지만, 메서드에 지네릭 타입을 선언하고 사용하는 것은 가능하다.
   - 지네릭 메서드는 지네릭 클래스가 아닌 클래스에도 정의될 수 있다.
   - 메서드에 선언된 지네릭 타입은 지역변수를 선언한 것과 같다고 생각하면 된다.(지네릭 클래스의 타입이 인스턴스가 만들어질때 결정되지만, 지네릭 메서드는 메서드가 호출될때 타입이 결정된다.)
<br>

- 지네릭 타입의 제거
   - 컴파일러는 지네릭 타입을 이용해서 소스파일을 체크하고 필요한 곳에 형변환을 넣어준다. 그리고 지네릭 타입을 제거한다. 즉, 컴파일된 파일(*.class)에는 지네릭에 대한 정보가 없는것이다.
   - 이렇게 하는 주된 이유는 지네릭이 도입되기 이전의 소스코드와의 호환성을 유지하기 위해서이다.
   - JDK1.5부터 지네릭스가 도입되었지만, 아직도 원시 타입을 사용해서 코드를 작성하는 것을 허용하고는 있다.

---

### 3) 컬렉션 프레임워크
#### 컬렉션 프레임워크(Collection Framework)
- 데이터를 저장, 관리 및 처리하기 위한 다양한 자료 구조와 알고리즘을 제공하는 라이브러리
- 데이터 구조와 관련된 작업을 더 쉽게 처리할 수 있도록 하며, 개발자들이 효율적으로 프로그램을 작성할 수 있도록 도와준다.
- 주요 컬렉션 인터페이스와 구현 클래스, 알고리즘 등으로 구성되어있다.

1. 컬렉션 인터페이스(Interfaces):
   - Collection: 모든 컬렉션 클래스의 최상위 인터페이스로, 기본적인 컬렉션 동작을 정의합니다.
   - Set: 중복을 허용하지 않는 요소들의 집합을 나타내며, 주로 순서를 유지하지 않습니다.
   - List: 순서가 있는 요소들의 리스트를 나타냅니다. 요소의 중복을 허용합니다.
   - Queue: 요소의 삽입과 삭제가 특별한 순서에 따라 이루어지는 컬렉션입니다.
2. 컬렉션 클래스(Classes):
   - ArrayList: 동적으로 크기가 조절되는 배열 기반의 리스트를 제공합니다.
   - LinkedList: 더블 링크드 리스트 구조를 사용하는 리스트로, 요소의 추가 및 삭제가 빠르게 이루어집니다.
   - HashSet: 해시 테이블을 사용하여 중복을 허용하지 않는 집합을 구현합니다.
   - TreeSet: 이진 검색 트리를 사용하여 정렬된 순서로 요소를 유지하는 집합을 구현합니다.
3. 맵 인터페이스와 구현 클래스:
   - Map: 키-값 쌍의 데이터를 저장하며, 키는 중복될 수 없습니다.
   - HashMap: 해시 테이블을 사용하여 맵을 구현합니다.
   - TreeMap: 이진 검색 트리를 사용하여 정렬된 순서로 키를 유지하는 맵을 구현합니다.
4. 기타 유틸리티 클래스:
   - Collections: 컬렉션에 대한 다양한 유틸리티 메서드를 제공합니다.
   - Arrays: 배열에 대한 다양한 유틸리티 메서드를 제공합니다.
<br>

- 제네릭스(Generics)를 활용하여 타입 안정성을 제공
- 다양한 알고리즘 및 메서드를 통해 편리하게 데이터를 다룰 수 있도록 도와 준다.
- 프로그램 개발 시 필요에 따라 적절한 컬렉션 클래스를 선택하여 사용

[JAVA) 컬렉션 프레임워크(Collections Framework)](https://blog.naver.com/dkumylove/223289967896)

---

### 4) 람다식
1. 람다식이란?
- 메서드를 하나의 '식(expression)'으로 표현한 것
- 람다식은 메서드를 간략하면서도 명확한 식으로 표현할 수 있게 해준다.
- 메서드를 람다식으로 표현하면 메서드의 이름과 반환값이 없어지므로, 람다식을 '익명 함수(anonymous function)' 이라고도 한다.

- 함수형 프로그래밍
   - 함수란?
      - 하나의 기능(단일기능)
         - 인터페이스에 하나의 추상 메서드만 정의 가능
         - @FunctionalInterface 에노테이션
            - 추상메서드가 1개만 정의 되어 있는지를 체
   - ☆함수는 값으로 사용
      - 매개변수
      - 반환값으로 사용가

- 다중페러다임 언어 : ex) 자바스크립트
- 자바는 함수는 값으로 사용 불가
   - 인터페이스의 객체가 되는 조건을 이용
   - 형식을 단순화
<br>

2. 람다식 문법 살펴보기
   1) 접근 제어자, 반환값 타입, 함수명을 생략
   2) 매개변수 정의 부분과 함수 구현 부분({ }) 사이에 -> 추가
   3) 매개변수의 자료형 생략 가능
   4) 구현코드가 한줄일때는 { ... } 생략 가능, return 예약어도 생략 해야 된다.
   5) 최대한 짧게 쓰는 방향(변수명도 한 글자로 하는 것이 권장)

3. 람다식 사용하기
4. 함수형 인터페이스(Functional Interface)
5. 함수형 인터페이스 타입의 매개변수와 반환 타입

6. **java.util.function패키지**
- 함수형 인터페이스의 많이 사용하는 유형을 미리 정의
- 유형정리하고 **암기가 어느정도 필요함**
   - 1) 매개변수가 없고, 반환값이 있는 형태
      - R supplier()
         - : R get()
   - 2) 매개변수 1개, 반환값 없음
      - void Consumer (T t)
         - : void acceot(T t)
   - 3) 매개변수가 1개, 반환값이 있음
      - Function
         - R apply(T t)
   - 4) 매개변수가 1개, 반환값이 boolean
      - Predicate
         - boolean test (T t)
   - 5) 매개변수가 1개, 반환값 있음, 매개변수 자료형과 반환값 자료형이 같다.
      - UnaryOperator<T> : Function<T, T>
         - T apply(T t)
   - R = 리턴 반환값음, T = Type
   - 매개 변수가 2개 - Bi 접두어
      - 1) 매개변수 2개, 반환값 x
         - BiConsumer <T, U>
            - : void acceot(T t, U u)
      - 2) 매개변수 2개, 반환값 o
         - BiFunction<T, U, R>
            - R apply(T t, U u)
      - 3) 매개변수 2개, 반환값이 boolean
         - BiPredicate<T, U>
            - boolean test (T t, U u)
      - 4) 매개변수 2개 반환값 o, 모두 자료형이 동일
         - BinaryOperator<T>
            - T apply(T t1, T t2)

7. Function의 합성과 Predicate의 결합
- Function : 함수 두개를 결합해서 새롭게 만드는 것
- Predicate : 논리조건(||,&& 등)이 정의 되어있음
   - Function
      - f.andThen(g) -> f -> g 결합
      - g.compose(f) -> f -> g 결합
   - Predicate : 조건식(판별식)
      - and(..)
      - or(..)
      - negate(....) : 부정 (not) -> 참 -> 거짓, 거짓 -> 참

- 람다를 쓰는이유 : 함수형프로그래밍
   - 단일기능만 정의하기 때문에 추상메서드를 하나만 정의함. 헛갈리게 됨.
<br>

- 람다식(Lambda Expression) 의 특징
   - 람다식 내에서 사용되는 지역변수는 final이 붙지 않아도 상수로 간주된다.
   - 람다식으로 선언된 변수명은 다른 변수명과 중복될 수 없다.
- 람다식(Lambda Expression) 의 장점
   - 코드를 간결하게 만들 수 있다.
   - 식에 개발자의 의도가 명확히 드러나 가독성이 높아진다.
   - 함수를 만드는 과정없이 한번에 처리할 수 있어 생산성이 높아진다.
   - 병렬프로그래밍이 용이하다.
- 람다식(Lambda Expression) 의 단점
   - 람다를 사용하면서 만든 무명함수는 재사용이 불가능하다.
   - 디버깅이 어렵다.
   - 람다를 남발하면 비슷한 함수가 중복 생성되어 코드가 지저분해질 수 있다.
   - 재귀로 만들경우에 부적합하다.

- 순수함수 : 부작용이 없음 다른 값을 바꾸지 않고 동일한 메개변수에 동일한 값이 출력되는 것

- 함수형 인터페이스
   - 개발자가 인테페이스를 정의하는 경우는 거의 없다

--- 

### 5) 스트림
#### 스트림(Stream)
1. 스트림이란?
- java.util.stream
- 데이터 소스가 무엇이든 간에 같은 방식으로 다룰 수 있게 데이터를 추상화 하고 데이터를 다루는데 자주 사용되는 메서드들을 정의해 놓음
   - 배열이든, 컬렉션이든
   - Stream 객체로 변환하면 동일한 방식으로 처리 가능
   - + 편의 기능
- 스트림은 데이터 소스를 변경하지 않는다.
- 스트림은 일회용이다.
- 스트림은 작업을 내부 반복으로 처리한다. : for문을 사용하는 일이 줄어든다.

- 기능이 다르기 떄문에 각자 정해진 다른방식으로 처리했어야 했다. 비효율적
- 스트림을 통해 통일된 방식으로 처리가능

2. 스트림만들기
- 1) 컬렉션
   - Collection
      - Stream stream()
      - List, Set 구현 객체에 적용 가능
- 2) 배열
   - Arrays
      - static stream(....)
- 3)
   - Stream
      - .of(T... )
- 참고)
   - JDK8 부터
      - of(...) : 객체 생성 메서드
<br>

2. 스트림의 연산
- 1) 중간연산
   - 스트림 중간 부분에 정의된 메서드
   - 반환값이 Stream인 형태
   - 1) skip(), limit()
      - limit() : 갯수 제한
      - skip() : 건너 뛰기
   - 2) filter(), distinct()
      - filter(Predicate<T> ...) : 스트림을 걸러주는 기능
      - distinct() : 중복 제거
      - 중복 제거 기준 : equals() and hashCode()​
   - 3) sorted()
      - 정렬 : 기본 정렬 기준 java.lang.Comparable int compareTo(...)
      - sorted(Comparator ....)
      - 대안적인 기준 : java.util.Comparator :: int compare(....)​
   - 4) map()
      - map(Function<T,R> ...) : 변환 메서드 ​
   - 5) peek()
      - forEach와 매개변수가 동일
      - Stream peek(Consumer<T> ... ) : 중간 연산 : 중간에 값을 확인할 경우 많이 사용
      - void forEach(Consumer<T> ...) : 최종 연산 : 최종적으로 출력할때 사용​
   - 6) mapToInt(), mapToLong(), mapToDouble()
- 2) 최종연산
   - 가장 끝에 추가된 메서드
   - 최종 연산이 호출되어야 중간 연산도 수행, 스트림을 소비
   - 반환값이 Stream이 아닌 형태
   - 1) forEach()
   - 2) allMatch(), anyMatch(), noneMatch(), findFirst(), findAny()
      - boolean allMatch(Predicate ... ) : 전부 참인 경우 참
      - boolean anyMatch(Predicate ...) : 어떤 것이든 하나라도 참이면 참
      - boolean noneMatch(Predicate ...) : 전부 거짓일때 참
      - T findFirst() : 가장 첫번째 스트림의 요소를 반환
   - 3) count(), sum(), average(),
      - max() : 정렬후 가장 아래값/ 최대값
      - min() : 정렬후 가장 위에값/ 최소값
   - 4) reduce()
   - 5) collect()
      - Collector
      - java.util.stream.Collectors
   - 6) toList(), toSet(), toMap(), toCollection(), toArray()
      - toMap() :
      - toCollection() : List, Set의 하위 클래스 객체
   - 7) joining()
   - 8) groupingBy(), partitioningBy()
- 3) 지연된연산
   - 중간 연산은 최종 연산이 호출되어야 스트림을 소비하면서 연산이 진행 된다.
<br>

3. 기본자료형을 다루는 스트림
- IntStream
- LongStream
- DoubleStream
   - -> 오토박싱, 언박싱이 발생 X -> 성능상 이점
   - -> 숫자 관련 편의 기능 추가(예 - 통계 관련 기능)

- 일반 스트림 -> 기본 자료형 스트림으로 변환 메서드
   - mapToInt : IntStream
   - mapToLong : LongStream
   - mapToDouble : DoubleStream

- 기본 자료형 스트림 -> 일반 스트림 변환 메서드
   - boxed()

- IntStream -> Stream<Integer>
   - 예) sorted() : 일반 스트림에만 존재

- 참고)
   - IntStream
      - static IntStream range(시작번호, 종료 번호(미만))
         - rangeClosed(시작번호, 종료 번호(이하))
      - IntSummaryStatistics summaryStatistics()

---

### 6) 입출력(IO)
입출력(I/O)
java.io

<img src="https://blogfiles.pstatic.net/MjAyMzEwMTNfMjk1/MDAxNjk3MTYzMzI5NTk0.yS26Okm4CmRdirP5cX0G6nSt7nvtbh1XxwKgeyaWn30g.4CefEHaX_p_b3Gs4Q19LscOicVI1MbKO9d1qW1-Vxesg.PNG.dkumylove/image.png?type=w1" />

- 스트림(stream) = 통로
   - 자바에서 입출력을 입출력을 수행하려면, 즉 어느 한쪽에서 다른 쪽으로 데이터를 전달하려면, 두 대상을 연결하고 데이터를 전송할 수 있는 무언가가 필요한데, 이것을 스트림(stream)이라고 정의
   - 스트림이란 데이터를 운반하는데 사용되는 연결통로이다.
      - 스트림은 단방향 통신만 가능하기 때문에 하나의 스트림으로 입력과 출력을 동시에 처리할 수 없다.
      - 입력과 출력을 동시에 수행하려면 입력을 위한 입력스트림(input stream)과 출력을 위한 출력스트림(output stream), 모두 2개의 스트림이 필요하다.

1. 입출력이란?
   - Input/Output   입력 / 출력 
   - 컴퓨터 내부 또는 외부와 프로그램간의 데이터를 주고받는 것

​2. 스트림(stream)
   - 데이터가 이동하는 통로 
   - 입력 통로(입력 스트림)
   - 출력 통로(출력 스트림)

- ​바이트기반 스트림 : 데이터 크기가 바이트 단위 / 1바이트씩 읽어오는 스트림
   - ​java.io 패키지 : 여러 종류의 스트림(Stream)클래스를 제공
      - ​바이트(byte) 기반 스트림 : 그램, 멀티미디어 등의 바이너리 데이터를 읽고 출력할 때 사용
      - ​문자(character) 기반 스트림 : 문자 데이터를 읽고 출력할 때 사용
<img alt="image" src="https://github.com/dkumylove/Team3Project/assets/146877364/250fcfca-a4d7-4877-8c85-2bee2692e112">

1. 입력 스트림 - InputStream
   - 기반스트림 : 직접 데이터에 접근하는 스트림
      - FileInputStream
      - ByteArraInputStream
      - int read()  // 1바이트(0~255), -1 → 바이트보다 더 큰 자료형 필요
      - 반환값을 바이트가 아닌 인트로 설정한이유
         - 문자열을 다 읽었음을 표기하는 -1을 담기 위해
   - 보조스트림 : 직접 데이터에 접근X, 다른 스트림에 추가적인 기능부여/ 데코레이터 패턴
      - FilterInputStream의 하위 클래스
         - BufferedInputStream : 버퍼기능 추가
         - DataInputSteeam : 기본자료형으로 데이터 읽기 기능 부여
      - ObjectInputStream : 객체를 읽을 수 있도록 변환 기능 추가
2. 출력 스트림 - OutputStream
   - 기반 스트림 : 직접 데이터에 접근하는 스트림
      - FileOutputStream : 파일에 출력
      - ByteArrayOutputStream : 메모리에 출력
   - 보조 스트림 : 직접 데이터에 접근 X, 다른 스트림에 추가적인 기능부여 / 데코레이터 패턴
      - FilterOutputStreamdml 하위 클래스
         - BufferedOutputStream : 버퍼기능 추가(8kb - 기본값)
         - DataOutputSteeam : 기본자료형으로 데이터 쓰기 기능 부여
      - ObjectOutputStream : 객체를 쓸 수 있도록 변환 기능 추가

​문자기반 스트림 : 데이터 크기가 문자 단위(유니코드 - 2, 3 바이트)
1. 입력 스트림 - Reader 
2. 출력 스트림 - Writer

​표준입출력 : 콘솔에 입력, 출력
1. System.in : InputStream 
2. System.out : PrintStream
3. System.err : PrintStream 

​[입출력 스트림](https://blog.naver.com/dkumylove/223235488650)
