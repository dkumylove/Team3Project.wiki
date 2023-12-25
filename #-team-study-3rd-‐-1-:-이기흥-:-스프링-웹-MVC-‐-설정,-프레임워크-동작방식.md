## 3) 스프링 웹 MVC - 설정, 프레임워크 동작방식

**설정** <br>
> spring webmvc <br>
> servlet - api <br>
> servlet.jsp-api <br>
> spring - jdbc <br>
> tomcat -jdbc <br>
> mybatis <br>
> mybatis - spring <br>
> slf4j - api <br>
> logback - classsic <br>
> lombok <br>


![image](https://github.com/dkumylove/Team3Project/assets/148045978/bba5b49e-aad5-424a-8bfb-367a72819f3d)



**DispatcherServlet :** <br>
모든 연결을 담당 <br>
웹 브라우저로부터 요청이 들어오면 (1번) <br>
DispatcherServlet은 요청을 처리하기 위한 컨트롤러 객체를 검색 <br>
이때 DispatcherServlet은 직접 컨트롤러를 검색하지 않고 <br>
HandlerMapping이라는 빈 객체에 컨트롤러 검색을 요청 (2번) <br>

**HandlerMapping :** <br>
HandlerMapping은 클라이언트의 요청 경로를 이용해서 <br>
이를 처리할 컨트롤러 빈 객체를 DispatcherServlet에 전달 <br>

컨트롤러 객체를 DispatcherServlet이 전달받았다고 해서 <br>
바로 컨트롤러 객체의 메서드를 실행할 수 있는 것은 아님 <br>
@Controller 애노테이션을 이용해서 구현한 컨트롤러, <br>
스프링 2.5까지 주로 사용됐던 Controller 인터페이스를 구현한 컨트롤러, <br>
 HttpRequestHandler 인터페이스를 <br>
구현한 클래스를 동일한 방식으로 실행할 수 있도록 만들어짐 <br>

@Controller, Controller 인터페이스, <br>
HttpRequestHandler 인터페이스를 <br>
동일한 방식으로 처리하기 위해 중간에 사용되는 것이 바로 HandlerAdapter 빈 <br>

DispatcherServlet은 <br>
HandlerMapping이 찾아준 컨트롤러 객체를 처리할 수 있는 <br>
HandlerAdapter 빈에게 요청 처리를 위임 (3번) <br>

HandlerAdaptor는 <br>
컨트롤러에 알맞은 메서드를 호출해서 요청을 처리하고 (4~5번) <br>
그 결과를 DispatcherServlet에 리턴 (6번) <br>
이때 HandlerAdapter는 컨트롤러의 처리 결과를 ModelAndView라는 객체로 변환해서 DispatcherServlet에 리턴 <br>

HandlerAdapter로부터 컨트롤러의 요청 처리 결과를 ModelAndView로 받으면 <br>
DispatcherServlet은 결과를 보여줄 뷰를 찾기 위해 ViewResolver 빈 객체를 사용 (7번) <br>

ModelAndView는 컨트롤러가 리턴한 뷰 이름을 담고 있는데 ViewResolver는 이 뷰 이름에 해당하는 View 객체를 찾거나 생성해서 리턴 <br>
응답을 생성하기 위해 JSP를 사용하는 ViewResolver는 매번 새로운 View 객체를 생성해서 DispatcherServlet에 리턴 <br>

DispatcherServlet은 ViewResolver가 리턴한 View 객체에게 응답 결과 생성을 요청 (8번) <br>
JSP를 사용하는 경우 View 객체는 JSP를 실행함으로써 웹 브라우저에 전송할 응답 결과를 생성하고 이로써 모든 과정이 끝남 <br>

**프레임워크 동작 방식:** <br>
> 클라이언트의 요청은 DispatcherServlet에 도착 <br>
>  이 서블릿은 클라이언트의 요청을 핸들링하기 위해 적절한 컨트롤러로 전달 <br>
> HandlerMapping은 클라이언트의 요청 URL을 어떤 컨트롤러가 처리할지 결정 <br>
> 컨트롤러는 비즈니스 로직을 처리하고, 결과를 담은 모델을 생성 <br>
>  모델은 뷰에 전달되어 사용자에게 보여질 내용을 담고 있음 <br>
> 뷰 리졸버는 뷰 이름을 실제 뷰로 변환 <br>
>  뷰는 주로 JSP, Thymeleaf 등의 템플릿 엔진을 사용하여 <br>
> 클라이언트에게 보여질 결과를 생성 <br>
> 생성된 결과는 클라이언트에게 HTTP 응답으로 전송되어 화면에 표시됨 <br>

