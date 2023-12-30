# team study 4th
🗓️ 스터디 기간 : 12/30~1/5

---
## 자바
### 1) 날짜&시간

**java.util.Date**

- Date 클래스는 특정 시점의 날짜와 시간을 표현
- 가변적이고 getTime() 메서드를 통해 long 형식의 밀리초 단위로 표현된 시간값을 얻을 수 있음
- 타임존 정보를 가지고 있지 않아서 다양한 시간대의 작업을 할 때 유의해야 함

```java
Date currentDate = new Date();
long currentTimeMillis = currentDate.getTime();
```

**java.util.Calendar**

- 날짜와 시간을 처리하기 위한 추상 클래스
- getInstance() 메서드를 통해 현재의 날짜와 시간을 나타내는 객체를 얻을 수 있음
- 날짜 및 시간 조작에 유용하지만, 코드가 복잡하고 가독성이 떨어져서 Java 8 이후에는 새로운 java.time 패키지를 권장

```java
Calendar calendar = Calendar.getInstance();
int year = calendar.get(Calendar.YEAR);
int month = calendar.get(Calendar.MONTH);
int day = calendar.get(Calendar.DAY_OF_MONTH);
```

**java.time 패키지**

- LocalDate, LocalTime, LocalDateTime, ZonedDateTime 등을 사용하여 날짜와 시간을 표현함
- 불변성을 갖추어 안정성이 높고 사용하기 편리한 API를 제공
- 코드가 더 간결하고 가독성이 좋아지며, 타임존과 관련된 처리도 더 편리해짐

**java.time 패키지의 핵심 클래스**

- LocalTime 클래스 : 시간을 표현
- LocalDate 클래스 : 날짜를 표현
- LocalDateTime 클래스 : 날짜와 시간을 모두 표현

---

ZonedDateTime 클래스 : 특정 타임존 정보까지 고려한 날짜와 시간을 표현하는 클래스

Duration : 두 시간 사이의 지속 시간을 나타내는 클래스로, 초와 나노초로 표현됨

Period : 두 날짜 사이의 지속 기간을 나타내는 클래스로, 연, 월, 일로 표현됨

DateTimeFormatter : 날짜와 시간을 특정 형식으로 출력하거나 파싱하기 위한 클래스

```java
import java.time.*;

public class DateTimeExample {
    public static void main(String[] args) {
        // 현재 날짜와 시간 얻기
        LocalDateTime now = LocalDateTime.now();
        System.out.println("현재 날짜와 시간: " + now);

        // 특정 날짜와 시간 생성
        LocalDate date = LocalDate.of(2023, Month.JANUARY, 1);
        LocalTime time = LocalTime.of(12, 0);
        LocalDateTime dateTime = LocalDateTime.of(date, time);
        System.out.println("특정 날짜와 시간: " + dateTime);

        // 날짜와 시간 간의 차이 계산
        LocalDateTime futureDateTime = now.plus(Duration.ofDays(7));
        Duration duration = Duration.between(now, futureDateTime);
        System.out.println("7일 후까지의 지속 시간: " + duration);

        // 날짜 간의 차이 계산
        LocalDate futureDate = date.plus(Period.ofMonths(1));
        Period period = Period.between(date, futureDate);
        System.out.println("한 달 후까지의 기간: " + period);

        // 날짜와 시간을 지정된 형식으로 출력
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
        String formattedDateTime = now.format(formatter);
        System.out.println("형식화된 날짜와 시간: " + formattedDateTime);
    }
}
```
---
## 스프링 복습
### 1) 스프링 Data JPA


