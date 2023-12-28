team study 3rd
🗓️ 스터디 기간 : 12/23~12/29


파일 업로드
1.메이븐 또는 그랜들 설정을 해야합니다.
  그랜댈로 메인으로해서 이걸로 설정 드리면 
  그랜댈 파일안에 build.grandle가서
  implementation 'org.springframework.boot:spring-boot-starter-web'

2. 파일 업로드 폼 생성

   HTML폼에서 <input type="file">사용해서 파일 선택할 수 있게 만들고

3. Controller 작성
   파일을 업로드를 처리할 spring mvc controller를 작성해야되고 그리고
   multipartfile 객체러를 사용한다.

4. 설정 파일에 멀티파트리솔버 추가를하고
    그 이후에 /upload 경로로 전송되면  FileUploadController 의 handleFileUpload메서드가 호출되서
파일을 처리해서 뜹니다.





프로필 
Spring Framework에서 "프로파일(Profile)"은 애플리케이션의 실행 환경에 따라 설정이나
 빈(bean)을 동적으로 선택할 수 있는 방법을 제공하는 기능입니다. 간단하게 말하면, 
여러 환경에서 애플리케이션을 실행할 때 필요한 설정을 각각 다르게 적용할 수 있게 해주는 메커니즘입니다.

Spring 프로파일을 사용하면 개발 환경, 테스트 환경, 운영 환경 등과 같이 각각의 환경에 맞게 설정을 다르게 할 수 있습니다.

XmL : 하는 설정 

<beans profile= "prod">  -- 운영환경

<beans profile= "dev">  -- 개발환경

자바를 이용한 프로파일 

@Configuration
@Profile("dev")
public class DevConfig {
}

@Configuration
@Profile("prod")
public class ProdConfig {
    // 운영 환경에서만 적용되는 빈 설정
}

프로파일을 사용하면 환경에 따라 필요한 설정을 동적으로 선택할 수 있어 유연성이 높아지며, 
코드의 재사용성과 유지보수성을 향상시킬 수 있습니다.



properity파일

애플리케이션의 동작을 조정하고 구성하는 데 사용됩니다. 
프로퍼티 파일을 통해 데이터베이스 연결 정보, 서버 포트, 외부 서비스 키, 로깅 레벨 등을 지정할 수 있습니다.
@Component
public class myComponent {

@Value
private String key


@Value 어노테이션을 사용하여 프로퍼티 값을 필드에 주입할 수 있습니다. 

프로퍼티 파일을 사용하면 애플리케이션의 동작을 외부에서 조절할 수 있어, 
환경에 따라 설정을 쉽게 변경하고 유지보수할 수 있습니다.






json응답과 요청처리  ★(잘모름)★

Jackson은 자바 객체와 JSON형식 문자열 간 변환을 처리하는 클래스로 다음과 같이 pom.xml에 의존을 추가합니다.

Spring MVC에서 JSON형식으로 데이터를 응답하는 방법은 @Controller를 대신하여 @RestController사용합니다.

@RestController어노테이션을 찾는 경우 Spring MVC는 매핑을 요청하는 것을 반환하는 것으로
알맞은 형식변환하여 응답 데이터로 전송합니다.

요즘 클래스 //패스에 Jackson이 존재하면// JSON형식의 문자열로 변환해서 응답합니다


@JsonIgnore를 이벤트 처리 처리
현재 형태의 응답 기능 JSON에는 미끄럼 방지 기능이 특징입니다 


날짜 형식 변환 처리: @JsonFormat
