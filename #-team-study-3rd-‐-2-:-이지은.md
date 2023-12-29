team study 3rd
🗓️ 스터디 기간 : 12/23~12/29

## 스프링 복습
### 1) 스프링 웹 MVC - 세션, 인터셉터, 쿠키

#### 스프링 MVC 
#### 1. 세션
- 개인 서비스 데이터를 직접 서버에 저장 
- 개인 데이터를 찾으려면?
   - 브라우저 마다 JSESSIONID 저장 : 개개인의 브라우저를 구분할 수 있는 값
   - 요청시 마다 요청 헤더 Cookie: JSESSIONID=..... 를 통해서 서버에 전송 
   - 요청 처리 중에 JSESSIONID -> 서버쪽에 저장된 개인 데이터를 추출 -> session 객체 생성 
   - HttpServletRequest
      - HttpSession getSession() //각각 개개인에 대한 데이터가 담겨있는 객체
- HttpSession session 
   - setAttribute(String name, Object value)
   - Object getAttribute(String name)
   - void removeAttribute(String name)
   - invalidate() : 세션 비우기 

#### 2.인터셉터
#### 1) HandlerInterceptor 인터페이스 
- boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception;
   - : 컨트롤러 빈 실행 전 호출
   - : 컨트롤러 빈 실행 전 공통 적인 처리
   - : true -> 컨트롤러 빈을 호출 실행 
   - : false -> X
   - : + 인가(페이지 접근 제한)
      - 인터셉터 : 가로체다. 흐름을 가로체는 기능
      - 이후에 스프링 시큐리티 사용 - 인가부분을 프레임워크로 사용하게 됨
- void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, ModelAndView modelAndView) throws Exception;
   - : 컨트롤러 빈 실 행 후, 응답 전 호출 
   - : 컨틀로러 빈 실 행 후 공통적인 처리 
- void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception;
   - : 응답 완료 후 호출
   - : 응답 완료 후 공통적인 정리 작업..

#### ​2) WebMvcConfigurer 인터페이스 : addInterceptors(InterceptorRegistry registry)
   - → 적용할 URL 패턴 + 인터셉터 객체 

#### 3) Ant 경로 패턴
   - * : 0개 또는 그 이상의 글자
   - ** 0개 또는 그 이상의 폴더 경로
   - ? : 1개 글자
```java
/mypage/**
/mypage
/mypage/sub
/mypage/sub/sub2
```


#### 3.쿠키
왜 사용하는가? - 상태를 유지하고 사용자 경험을 향상시키기 위함
- 개인 서비스 구현 기술 
- 개개인을 어떻게 구분?
   - 1) 브라우저별로 데이터를 저장함으로써 개개인의 데이터를 유지

> 사용자 추적 및 개인화: 쿠키를 사용하여 사용자의 행동을 추적하고, 사용자에 맞는 맞춤화된 콘텐츠를 제공할 수 있습니다. 이를 통해 사용자 경험을 향상시키고 관심사나 활동에 기반한 개인화된 서비스를 제공할 수 있습니다.

- 쿠키 데이터(개개인 구분 데이터)는 서버가 필요한 데이터
   - 매 요청시마다 요청 헤더(cookie)에 실려서 함께 전송 

> 서블릿<br>
> 쿠키 등록 <br>
> 응답 헤더 : Set-Cookie: 키=값; 키=값;<br>
> <br>
> HttpServletResponse::addCookie(Cookie cookie)<br>
> <br>
> 쿠키 조회 <br>
> 요청 헤더 : Cookie 항목으로 전송 <br>
> HttpServletRequest<br>
> Cookie[] getCookies()<br>

@CookieValue 쿠키명과 동일한 변수명 
   - 쿠키 개별 조회
   - 특정 변수에 주입, 형변환도 자동

문제?
1) 요청시 마다 헤더에 실려서 서버에 전송 : 노출 - 보안에 취약
   - 개인정보는 절대 사용 불가
   - 쿠키는 암호화가 필수
2) 요청시 마다 헤더에 실혀서 서버에 전송 : 전송 데이터가 많아진다. 네트워크에 부담 

​- 이러한 문제점을 해결하기 위한 기술 - 세션 


​> 쿠키를 사용하는 이유
> 세션 관리(Session Management): 쿠키는 사용자의 세션을 유지하는 데 사용됩니다. 세션은 사용자가 웹 사이트에 접속한 동안의 상태를 나타내며, 로그인 상태를 유지하거나 장바구니와 같은 임시 데이터를 저장하는 데 활용됩니다.<br>
> <br>
> 사용자 추적 및 개인화: 쿠키를 사용하여 사용자의 행동을 추적하고, 사용자에 맞는 맞춤화된 콘텐츠를 제공할 수 있습니다. 이를 통해 사용자 경험을 향상시키고 관심사나 활동에 기반한 개인화된 서비스를 제공할 수 있습니다.<br>
> <br>
> 로그인 정보 저장: 쿠키를 활용하여 사용자의 로그인 정보를 저장하고, 사용자가 다시 방문했을 때 자동으로 로그인되도록 할 수 있습니다.<br>
> <br>
> 트래픽 분석: 웹 사이트의 트래픽을 분석하기 위해 쿠키를 사용할 수 있습니다. 특정 페이지의 방문자 수, 이용 패턴 등을 파악하여 웹 사이트를 개선하는 데 활용할 수 있습니다.<br>
> <br>
> 언어 및 지역 설정: 사용자가 웹 사이트를 방문할 때 언어 및 지역 설정을 기억하고, 해당 설정에 맞는 콘텐츠를 제공하기 위해 쿠키를 사용할 수 있습니다.<br>

----

### 2) 스프링 웹 MVC - 날짜 값 변환, @PathVariable, 컨트롤러 예외 처리
#### 1. 날짜 값 변환
- @DateTimeFormat
- LocalDate, LocalTime, LocalDateTime .. - JSR310 표준안 - Date&TimeAPI
- 형식이 일치 하지 않으면 예외 발생
   - 메세지 코드 typeMismatch
   - 2023-12-19 (스프링 6 에러발생 x, 스프링 5 에러발생)
   - 2023.12.19
   - 2023/12/19
<br>

   - 메세지코드
   - 메세지코드.필드명
   - 메세지코드.커맨드 객체명.필드명
<br>

   - 메시지코드. 자료형타입
   - 메시지코드.커맨드 객체명.자료형타입
<br>

   - typeMismatch.java.time.LocalDate
<br>

#### 2. @PathVariable : 경로 변수
   - URI의 일부를 변수로 받아 컨트롤러 메서드에서 사용할 수 있게 해줌
   - RESTful 웹 서비스에서 경로에 포함된 변수 값을 추출하는 데 사용
```java
@Controller
public class BookController {

    @GetMapping("/books/{bookId}")
    public String getBook(@PathVariable Long bookId, Model model) {
        // bookId를 사용하여 책 정보를 조회하고 모델에 추가
        // ...

        return "bookDetails"; // 뷰 이름 리턴
    }
}
```

   - @GetMapping("/books/{bookId}")은 "/books/" 다음에 오는 경로의 일부를 bookId 변수로 매핑
   - 이 변수는 메서드의 매개변수로 선언되고, 스프링이 경로 변수 값을 해당 매개변수에 할당
      - ex) "/books/123" 요청 -> bookId 변수에는 123이 할당, getBook()가 호출
   - 여러 경로 변수를 사용시 : @PathVariable 어노테이션 사용
```java
@GetMapping("/books/{bookId}/chapters/{chapterId}")
public String getChapter(@PathVariable Long bookId, @PathVariable Long chapterId, Model model) {
    // bookId와 chapterId를 사용하여 챕터 정보를 조회하고 모델에 추가
    // ...

    return "chapterDetails"; // 뷰 이름 리턴
}
```
- "/books/{bookId}/chapters/{chapterId}" 패턴의 URI에서 bookId와 chapterId를 추출할 수 있다
<br>

#### 3. 컨트롤러 익셉션 처리하기
#### 1) @ExceptionHandler
   - 특정 예외를 처리
   - 발생 예외를 정의
   - 예외발생시 특정 페이지를 노출
   - 메서드에 자동 주입
      - 발생한 예외 객체
      - Model
      - HttpServletRequest
      - HttpServletResponse
      - HttpSession


#### 2) @ControllerAdvice
   - 컨트롤러 실행 전후 공통 기능
   - 전역 예외 처리를 정의
   - 여러 컨트롤러에서 발생하는 예외를 한 곳에서 처리

-----

### 3) 파일업로드, 프로필, 프로퍼티파일
#### 스프링 파일 업로드(MultipartFile)
#### 1. multipart란?
- <form> 속성 : enctype="multipart/form-data"
​- multipart  : 요청 헤더
   - 기본형식 : 일반 양식 데이터의 파트 (키와 값으로 되어있는, 문서가 깨지지 않게하기위한 인코딩방식등이 들어있 문서양식)
   - 파일 데이터(바이너리 데이터) 파드 
   - 이두가지는 데이터의 종류가 다르기 때문에 나눠서 받기 위해 멀티파트가 필요
   - multipart/form-data; boundary=----WebKitFormBoundary9T6Um46NtWRlxAEI

- 기본 양식 content-type 
   - application/x-www-form-urlencoded



#### 2. web.xml 설정 
```java
<multipart-config>
    <max-file-size>20971520</max-file-size> <!-- 1MB * 20 하나의 파일 용량 제한--> 
    <max-request-size>41943040</max-request-size> <!-- 40MB 전체 파일용량 제한--> 
</multipart-config>
```
​

#### 3. MultipartFile 인터페이스
- 스프링 5버전 
- 스프링 6.1버전부터는 꼭 리퀘스트파람으로 입력해야함

​
#### 4. addResourceHandlers 설정
- 정적경로 설정 
- 파일 업로드 경로 -> 서버 접근 URL로 연결 
- MvcConfig 파일
```java
 @Override
public void addResourceHandlers(ResourceHandlerRegistry registry) {
    registry.addResourceHandler("/**")  // 모든경로
           .addResourceLocations("classpath:/static/");
    // 정적자원을 핸들러 할때 사용
    // "/**" Ant 경로 패턴 : 기본경로의 하위 폴더를 포함한 모든 하위 폴더
    // 파일 업로드 경로
    registry.addResourceHandler("/upload/**")
        .addResourceLocations("file:///C:/app/spring/uploads/");
}
```

#### @Profile
- Profile에 따라서 생성되는 빈의 종류를 달리 할 수 있는 방식
- Spring MVC에서 프로필(Profile)을 사용하는 주요 이유
   - 환경에 따라 다른 설정을 적용할 수 있도록 하는 것
   - 동일한 애플리케이션 코드를 여러 환경에서 실행할 때 각 환경에 맞는 설정을 유연하게 관리할 수 있게 해줌 

​
#### spring.profiles.active
1) web.xml 
2) 배포 파일 실행시 
- java -jar -Dspring.profiles.active=프로필이름 

​
- 빈을 불리할때 문제
   - 유동적으로 입력한대로 가능하도로 설정 불
   - 바뀔수 있는데 코드에 고정하는 것은 좋지 않음

​
- 프로퍼티 파일을 이용한 프로퍼티 설정
   - 설정내용/ 설정방식(위치를 치환하는방식)
- PropertySourcesPlaceholderConfigurer

​

- @Configuration
```java
public static PropertySourcesPlaceholderConfigurer properties() {
   PropertySourcesPlaceholderConfigurer configurer = new PropertySourcesPlaceholderConfigurer();
      configurer.setLocations(
            new ClassPathResource("db.properties"),
            new ClassPathResource("info.properties"));
   return configurer;
}
```
​

- @Value("${프로퍼티 키값}") : 문자열만 주입가능
   - 의존주입 필요

---


### 4) JSON 응답과 요청처리
#### 1. JSON 개요
- 데이터 형식으로 데이터 표현방식을 가지고 응답하기 때문에 한글깨짐같은 일이 발생하지 않는다.

- REST API (Application Programming Interface(애플리케이션 프로그램 인터페이스)) : 명세
- REST(Representation State Transfer)의 약자
   - 자원을 이름으로 구분하여 해당 자원의 상태를 주고 받는 모든것을 의미한다. ( 상태를 표현한 방법으로 전송 요청하는 방식)
   - HTTP URI(Uniform Resource Identifier)를 통해 자원(Resource)을 명시하고,
   - HTTP Method(POST, GET, PUT, DELETE, PATCH 등)를 통해
   - 해당 자원(URI)에 대한 CRUD Operation을 적용하는 것을 의미
   - 데이터 공유를 위한 통일 형식 중 하나
   - JSON(JavaScript Object Notation) : 자바스크립트 객체 표기법(문자열)
```java
{
"이름" : "값",
"이름" : "값"
...
}

```

#### 2. Jackson 의존 설정
- 스프링 부트에는 이미 설치되어있음
- 일반적으로 사용하려면 아래 두 API를 등록해야함
1) jackson-databind
- ObjectMapper
   - 자바객체 -> JSON문자열로 변환
   - (writeValueAsString(...))
   - JSON문자열 -> 자바 객체 변환
   - (readVlue(...))

   - readValue(String content, Class<?> cls) : 단일 클래스
   - readValue(String content, Type ) : 복잡한
2) jackson-data-type-jsr-310 : Java Date & Time API,
   - 크롬의 확장 기능 : JSON을 보기 좋게 바꿔주는


#### 3. @RestController로 JSON 형식 응답
   - Rest
   - 응답 : JSON 문자열 : 객체 반환 : getter를 통해서 자동 완성
   - 문자열
   - 응답 Body 없는 형태(void)

1) @RestController
   - 반환값 객체 : JSON 으로 변환

   - 요청
      - 기본 요청 body데이터 형식
         - content-type: application/x-www-form-urlencoded
         - 이름=값&이름&값

      - 데이터 형식이 JSON : content-type: application/json
      - 커맨드 객체 앞에 @RequestBody를 추가 : Body 데이터 형식 JSON으로 인식 → 변환

      - ARC(Advanced Rest Client)

   - 스프링5에서 추가된 기능

2) @ResponseBody
   - 특정 요청 메서드를 Rest 요청으로 사용
   - 스프링 5 이전 방식

3) @Jsonlgnore
   - : JSON 문자열 변환 배제
   - 비번같은 민감한 정보를 배제하고 변환함

4) @JsonFormat
   - : 날짜 형식화

- 참고)
   - @Log
   - @Log4J
   - @Slf4j
      - log 변수 생성
         - trace
         - debug
         - info
         - warn
         - error

#### 4. @RequestBody JSON 요청 처리
- application/json 형식의 요청 데이터 변환
```java
{
   "키": "값", 
   "키": "값
}
```
- 참고)
   - 기본형식
      - application/x-www-form-urlencoded 키=값&키=값
```java 
@PostMapping
public void join(@Valid @RequestBody RequestJoin form, Errors errors) {
        
    if(errors.hasErrors()){
        List<String> messages = errors.getFieldErrors().
                      stream().map(FieldError::getDefaultMessage).toList();
        log.info("에러 : {}", messages.toString());
    }
    log.info(form.toString());
}
```

#### 5. JSON 데이터의 날짜 형식 다루기
1) @JsonFormat

2) 요청 객체 검증하기
- 정상 응답도 JSON, 오류 응답 JSON


#### 6. ResponseEntity를 이용한 응답 데이터 처리
- 응답 코드(헤더), 응답 바디(body) 상세하게 설정

1) status(int status) : 응답 코드
2) body(T t) : 응답 BODY 데이터
3) build() : 응답 BODY 데이터가 없는 경우
4) noContent() : 204
5) badRequest() : 400
6) notFound() : 404
7) ok(), ok(T body) 200
8) created(Uri location) / 201 + 응답 헤더 Location: 주소


- 에러메세지
   - 어떤 페이지 : message : 에러메세지
   - 다른 페이지 : memo : 에로메세지

- 참고)
   - 201 : CREATED
   - 200
   - 400
   - 401
   - 404
   - 500

- 통일성 있는 형식

#### 7. @ExceptionHandler
- 특정 예외가 발생하면 유입되는 메서드
- 예외 클래스
- Model
- HttpServletRequest
- HttpServletResponse
- HttpSession

- 응답 방식 JSON, 문자열, void

- @RestControllerAdvice


- 스프링 부트 : 에러페이지
- 템플릿 경로
   - /error/
      - 400.html
      - 401.html
      - 403.html
      - 404.html
      - 500.html

      - 오류페이지의 내장 변수
      - message
      - path
      - timestamp
      - status : 상태 코드
      - error