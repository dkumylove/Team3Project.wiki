# team study 3rd
🗓️ 스터디 기간 : 12/23~12/29


1. 열거형(Enum), 애너테이션
    - 열거형(Enum) : 상수들의 집합을 나타내는 자료형. 주로 관련 있는 상수들을 그룹화하고 정의할 때 사용
    - 애너테이션(Annotation) : 자바 코드에 메타데이터를 추가하는 방법
2. 제네릭**(generic) : 데이터의 타입을 일반화한다(generalize)**
    - 제네릭스<T> : 컬렉션 클래스나 메서드에서 사용되는 타입을 컴파일 시점에 지정할 수 있다. 이는 코드의 의도를 명확하게 하고, 컴파일러가 타입 관련 오류를 잡을 수 있도록 한다.
    
    T : Type
    K : Key
    V : Value
    E : Element

- 제네릭 클래스
    
    ```java
    /* 제네릭 클래스 선언 */
    class MyArray<T> {
        T element;
    
        void setElement(T element) { this.element = element; }
    
        T getElement() { return element; }
    }
    ```
    
    ```java
    /* 제네릭 클래스 생성시 <Type> 명시해야함 */
    MyArray<Integer> myArr = new MyArray<>();
    ```
    
    ---
    
    ```java
    /* 타입 변수에 특정 타입만을 사용하도록 제한 
    		-인터페이스를 구현할 경우에도 extends 키워드 사용 */
    class AnimalList<T extends LandAnimal> { ... }
    
    /* 클래스와 인터페이스를 동시에 상속받고 구현해야 한다면 엠퍼센트(&) 기호를 사용 */
    class AnimalList<T extends LandAnimal & WarmBlood> { ... }
    ```
    
- 제네릭 메소드 : 메소드의 선언부에 타입 변수를 사용한 메소드
    
    *타입 변수 선언 위치 : 메소드 선언부 반환 타입 바로 앞
    `public static **<T>** void sort( ... ) { ... }`
    
    ```java
    class AnimalList<T> { //클래스의 <T>와 
        ...
      public static <T> void sort(List<T> list, Comparator<? super T> comp) {
    	//메서드의 <T>는 별개임
            ...
        }
        ...
    }
    ```
    
- 와일드카드(wild card) : 이름에 제한을 두지 않음을 표현하는 기호 =?
    
    ```java
    <?>           // 타입 변수에 모든 타입을 사용할 수 있음.
    <? extends T> // T 타입과 T 타입을 상속받는 자손 클래스 타입만을 사용할 수 있음.
    <? super T>   // T 타입과 T 타입이 상속받은 조상 클래스 타입만을 사용할 수 있음.
    ```
    
3. 컬렉션 프레임워크
- 다수의 데이터를 쉽고 효과적으로 처리할 수 있는 표준화된 방법을 제공하는 클래스의 집합
- 데이터를 저장하는 자료 구조와 데이터를 처리하는 알고리즘을 구조화하여 클래스로 구현해 놓은 것
1. List 인터페이스 (Collection 인터페이스를 상속받음)
2. Set 인터페이스 (Collection 인터페이스를 상속받음)
3. Map 인터페이스

4. 람다식(함수형 프로그래밍, 익명 함수)
`(매개변수1, 매개변수2, ...) -> { 메서드 재정의 내용 }`
: 함수(데이터를 어떻게 처리할지)를 정의하고, 이 함수를 데이터 처리부(대부분 메서드)로 보내 데이터를 처리하는 기법. 다양한 실행 결과를 얻을수 있다.
- 다형성과 비슷
- 람다식 : 익명 구현 객체를 단순하게 사용할수 있게 해준다.
    
    ```java
    /* 예시1 */
    public void print() {
       String s = "test";
       System.out.println(s);
    }
    
    //위의 식을 람다식으로 표현
    /* 접근제어자 생략
    	 반환값은 알수 있으므로 생략
    	 메소드 명 생략 */
    () -> {
       String s = "test";
       System.out.println(s);
    }
    
    /* 예시2 */
    public void print(String s) {
       System.out.println(s);
    }
    
    //람다식
    /* 매개변수의 타입을 추론할 수 있는 경우 : 매개변수 타입 생략 
    	 (매개변수)가 하나인 경우 : 괄호()를 생략
    	 {함수의 몸체}가 명령문이 하나인 경우: 중괄호{}를 생략가능. (이때 (;)은 생략)
    	 */
    s -> System.out.println(s)
    
    /* 예시3 */
    public int add(int x, int y) {
        return x + y;
    }
    
    //람다식
    /* {함수몸체}가 return문 하나로만 이루어진 경우 : 중괄호{}를 생략할 수 없다.
    	  return문 대신 표현식을 사용 가능. 이때 반환값=표현식의 결괏값. (;)은 생략 */
    (x, y) -> x + y
    ```
    
    - 함수형 인터페이스 : 구현해야 할 추상 메소드가 하나만 정의된 인터페이스
    → 하나의 추상메서드만 있어야지 람다식에서 정의할수 있다. 람다식은 함수형 인터페이스에 사용되는 코드이다.
        - `@FunctionalInterface` : 추상 메서드가 1개만 정의되어 있는지를 체크. 함수형 인터페이스임을 명시
            - **java.util.function 패키지** : https://docs.oracle.com/javase/8/docs/api/java/util/function/package-summary.html
            → 자바에서 제공하는 패키지. 
            → 여러 상황에서 사용할 수 있는 다양한 함수형 인터페이스를 미리 정의해 제공
            → 자주 사용하는 유형의 함수형 인터페이스들을 미리 정의해둔 패키지
                <유형들>
                    1) 매개변수가 없고, 반환값이 있는 형태 : Type supplier 인터페이스
                        Return get()
                    2) 매개변수가 1개, 반환값은 없음 : Comsumer 인터페이스
                        void accept(Type t)
                    3) 매개변수가 1개, 반환값 있음 : Function 인터페이스
                        Return apply(Type t)
                    4) 매개변수가 1개, 반환값 boolean : Predicate 인터페이스
                        boolean test(Type t)
                    5) 매개변수가 1개, 반환값 있음, 매개변수 자료형과 반환값 자료형이 같다 : UnaryOperator<Type> : Function<Type,Type> 인터페이스
                        Type apply(Type t)
            
                       *매개변수가 2개 - Bi 접두어
                            1) 매개변수가 2개, 반환값 없음 : BiConsummer<T,U> 인터페이스
                                void accept(T t, U u);
                            2) 매개변수가 2개, 반환값 있음 : BiFunction<T,U,R> 인터페이스
                                Return apply(T t, U u);
                            3) 매개변수가 2개, 반환값 blooean : BiPredicate<T,U> 인터페이스
                                boolean test(T t, U u)
                            4) 매개변수가 2개, 반환값 있음, 자료형이 모두 같다 : BinaryOperator<T>
                                T apply(T t1, T t2)
            * Function의 합성과 Predicate의 결합
                Function
                    f.andThen(g) -> f -> g 결합
                    g.compose(f) -> f -> g 결합
                Predicate : 조건식(판별식)
                    and
                    or
    - 메소드 참조(method reference) : 람다 표현식이 단 하나의 메소드만을 호출하는 경우에 해당 람다 표현식에서 불필요한 매개변수를 제거하고 사용할 수 있도록 해준다.
    `클래스이름**::**메소드이름`
    `참조변수이름**::**메소드이름`
        
        ```java
        /* 예시1 */
        MyClass obj = new MyClass;
        Function<String, Boolean> func = (a) -> obj.equals(a); // 람다 표현식
        Function<String, Boolean> func = obj::equals(a);       // 메소드 참조
        
        /* 예시2 */
        DoubleUnaryOperator oper;
        oper = (n) -> Math.abs(n); // 람다 표현식
        System.out.println(oper.applyAsDouble(-5)); //실행결과 : 5.0
        
        oper = Math::abs; // 메소드 참조
        System.out.println(oper.applyAsDouble(-5)); //실행결과 : 5.0
        ```
        
    - 생성자 참조
    → 객체를 생성하고 반환하는 람다 표현식은 생성자 참조로 변환할 수 있다
        
        ```java
        /* 예시1 */
        (a) -> { return new Object(a); } //람다 표현식
        // ->단순히 Object 클래스의 인스턴스를 생성하고 반환함 -> 생성자 참조로 변환 가능
        Object::new; //생성자 참조
        
        /* 예시2 */
        Function<Integer, double[]> func1 = a -> new double[a]; // 람다 표현식
        Function<Integer, double[]> func2 = double[]::new;      // 생성자 참조
        ```