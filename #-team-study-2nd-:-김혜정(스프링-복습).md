- 스프링 웹 MVC 프레임워크
    - 스프링 웹 MVC 프레임워크 : 웹 모듈. Model, View, Controller 세가지 구성요서를 사용해 사용자의 다양한 HTTP Request를 처리하고 단순한 텍스트 형식의 응답부터 REST 형식의 응답은 물론 View를 표시하는 html을 return하는 응답까지 다양한 응답을 할 수 있도록 도와주는 프레임워크이다. 
    Spring MVC를 사용하면 Model, View, Controller 모두를 인터페이스를 사용해 구격화해놓아 유연하고 확장성 있게 웹 어플리케이션을 설계할수 있다.
    - Spring MVC의 구조 (**DispatcherServlet, Handler, ModelAndView, ViewResolver**)
        
        ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/d3ed57aa-e8b3-4f6c-a76f-92fd0dcc2cca/5f68aebd-84d6-4d64-b97f-20315bc1d6ac/Untitled.png)
        
        - **DispatcherServlet** (Front Controller) : 제일 앞단에서 HTTP Request를 처리하는 Controller
        - Spring MVC에서는 HTTP Request가 오면 : DispatcherServlet이 HTTP Request를 처리할 Controller를 지정한다(= Super Controller 역할)
        -DispacherServlet을 사용하면 서블릿으로 등록하면서 모든 경로에 (urlPatterns=”/”)에 대해 매핑한다.
        - **Handler** (**Controller**) : HTTP Request를 처리하고 Model을 만들고 View를 지정
        - DispatcherServlet에 의해 Controller가 배정되면 : Controller는 HTTP Request를 처리하고 필요한 데이터를 뽑아 Model에 저장한다.
        +) HTTP Request에 따라서 HTTP가 보여줄 View Name을 지정한다. 이곳에서 View Name 뿐만 아니라 직접 View를 반환할수도 있지만, View에 Model의 데이터를 세팅하지는 않는다
        - **ModelAndView** : Controller에 의해 반환된 Model과 View가 Wrapping된 객체
            
            ** **Model** : Map<String, Value>형태의 데이터 저장소
                    → HTTP Request 속의 데이터를 파싱해 Key-Value 쌍으로 만들어 저장
                    → 데이터를 처리해 정제된 데이터를 저장하는곳
                    → View를 그리기 위해 사용된다
            
            ```java
            public ModelAndView(String viewName, @Nullable Map<String, ?> model){
            	this.view = viewName;
            	if (modle != null) {
            		getModelMap().addAllAttributes(model);
            	}
            }
            ```
            
            ** **View, ViewName** : ViewResolver에서 그릴 View지정
                    → ModelAndView 내부에는 View 혹은 ViewName이 있는데, View가 지정되더라도 데이터가 세팅된 View가 지정되지 않는다.
                    → 정제된 데이터로 뷰 생성
            
        - **ViewResolver** : ModelAndView 를 처리하여 View 그리기
        - 모델에 저장된 데이터를 사용해 뷰를 그려준다. 뷰는 그대로 유저에게 반환된다.
    - ****Spring MVC의 동작 방식****
        
        ![**동작 순서
        1.** 핸들러 조회 : 핸들러 매핑을 통해 URL에 매핑된 핸들러(컨트롤러)를 조회한다.
        2. 핸들러 어댑터 조회 : 핸들러를 실행할 수 있는 핸들러 어댑터를 조회한다.
        3. 핸들러 어댑터 실행 : 핸들러 어댑터를 실행한다.
        4. 핸들러 실행 : 핸들러 어댑터가 실제 핸들러를 실행한다.
        5. ModelAndView 반환 : 핸들러 어댑터는 핸들러가 반환하는 정보를 ModelAndView로 변환하여 반환한다.
        6. viewResolver 호출 : 뷰 리졸버를 찾고 실행한다.
        7. View 반환 : 뷰 리졸버는 뷰의 논리 이름을 물리 이름으로 바꾸고, 렌더링 역할을 담당하는 뷰 객체를 반환한다.
        8. 뷰 렌더링 : 뷰를 통해 뷰를 렌더링한다](https://prod-files-secure.s3.us-west-2.amazonaws.com/d3ed57aa-e8b3-4f6c-a76f-92fd0dcc2cca/257bb584-82b7-4f1a-9231-00aa7ccbb2d3/Untitled.png)
        
        **동작 순서
        1.** 핸들러 조회 : 핸들러 매핑을 통해 URL에 매핑된 핸들러(컨트롤러)를 조회한다.
        2. 핸들러 어댑터 조회 : 핸들러를 실행할 수 있는 핸들러 어댑터를 조회한다.
        3. 핸들러 어댑터 실행 : 핸들러 어댑터를 실행한다.
        4. 핸들러 실행 : 핸들러 어댑터가 실제 핸들러를 실행한다.
        5. ModelAndView 반환 : 핸들러 어댑터는 핸들러가 반환하는 정보를 ModelAndView로 변환하여 반환한다.
        6. viewResolver 호출 : 뷰 리졸버를 찾고 실행한다.
        7. View 반환 : 뷰 리졸버는 뷰의 논리 이름을 물리 이름으로 바꾸고, 렌더링 역할을 담당하는 뷰 객체를 반환한다.
        8. 뷰 렌더링 : 뷰를 통해 뷰를 렌더링한다